# LLM.C: TREINAR UM GPT EM C/CUDA PURO

O `llm.c` (Karpathy, 2024) reimplementa o treino do GPT-2 em **C e CUDA puros**, sem PyTorch (que ele resume como "245 MB") nem CPython (107 MB). É o exercício inverso do [nanoGPT](transformer-gpt-nanogpt.md): em vez de deixar o framework fazer o *autograd*, **cada camada tem seu forward e seu backward escritos à mão**, a memória é alocada **de uma vez** e o laço de treino cabe em um arquivo. O foco atual é o pré-treino, reproduzindo a série GPT-2 e GPT-3, com uma implementação paralela em PyTorch (`train_gpt2.py`, que é um nanoGPT levemente ajustado) para conferência. O código principal, em CUDA, é cerca de **7% mais rápido** que o PyTorch Nightly, segundo o README.

Quem quer entender o que é um Transformer "por dentro", depois de ler o [micrograd](micrograd-autograd.md) (backprop em escalares) e o [makemore, etapa 4](makemore.md) (backprop manual em tensores), encontra aqui o passo seguinte: o mesmo exercício, em um modelo de verdade, com todo o custo de memória e de computação à vista.

## Estrutura do repositório

| Arquivo | O que é |
|---|---|
| `train_gpt2.c` (~1.200 linhas) | **implementação de referência em CPU, fp32, em um só arquivo**, bem limpa; a melhor porta de entrada |
| `train_gpt2.cu` (~1.900 linhas) + `llmc/*.cuh` | o código principal em **CUDA**: precisão mista (bf16), várias GPUs, vários nós, Flash Attention via cuDNN, etc. |
| `train_gpt2_fp32.cu` | versão CUDA fp32 de GPU única, "congelada" no tempo: mais simples e portátil, boa para aprender CUDA |
| `train_gpt2.py` | referência em PyTorch; é ela que **gera** os pesos, os dados e o "estado de depuração" |
| `test_gpt2.c`, `test_gpt2.cu` | testes unitários: carregam o `gpt2_124M_debug_state.bin`, comparam logits e perda com o PyTorch e fazem 10 passos de Adam conferindo as perdas |
| `dev/cuda/` | **biblioteca de kernels** didáticos, com várias versões de cada um (ver abaixo) |
| `dev/data/` | scripts que baixam e tokenizam os conjuntos de dados (tinyshakespeare, TinyStories, FineWeb...) |
| `doc/layernorm/` | tutorial passo a passo de **uma** camada |
| `scripts/` | receitas de treino (GPT-2, GPT-3, vários nós) |

Os arquivos de dados `.bin` têm um **cabeçalho de 1.024 bytes** e depois um fluxo de tokens em `uint16` (ids do tokenizador do GPT-2). Um `download_starter_pack.sh` baixa o GPT-2 124M em fp32 e bf16, o estado de depuração, o tokenizador e o tinyshakespeare já tokenizado.

## A anatomia de um tensor em C (o tutorial do LayerNorm)

O tutorial `doc/layernorm/layernorm.md` percorre o ciclo completo de **uma** camada:

1. **PyTorch**: o `LayerNorm` não é fácil de achar no código fonte do PyTorch (fica "enterrado a 30 camadas de profundidade", atrás de um despachante dinâmico e de CUDA possivelmente gerado). Por isso o tutorial escreve a conta explícita:

$$\text{LayerNorm}(x) = w \odot \frac{x - \mu}{\sqrt{\sigma^2 + \varepsilon}} + b$$

2. **Forward em Python puro**: calcula a média, a variância (sem correção de viés), o inverso do desvio-padrão `rstd = (var + eps) ** -0.5`, normaliza, aplica ganho e viés e devolve um **`cache`** `(x, w, mean, rstd)` com o que o backward vai precisar.
3. **Backward à mão**: com as fórmulas fechadas (o mesmo tipo de simplificação que o vídeo "Becoming a Backprop Ninja" faz para o BatchNorm):
   - `db = dout.sum((0, 1))`
   - `dw = (dout * norm).sum((0, 1))`
   - `dnorm = dout * w`
   - `dx = (dnorm - dnorm.mean(-1) - norm * (dnorm * norm).mean(-1)) * rstd`
   
   O resultado é conferido contra o autograd do PyTorch (os erros ficam na ordem do ruído de ponto flutuante).
4. **Memória versus computação**: no backward, `norm` é **recalculado** em vez de guardado. O que entra no `cache` é uma escolha livre. `mean` e `rstd` são pequenos (forma $(B, T)$), enquanto `norm` tem a forma $(B, T, C)$, bem maior. Recalcular economiza memória ao custo de computação. Esse princípio (às vezes chamado de *checkpointing* de ativações) reaparece no `train_gpt2.cu` como a opção `recompute`: nível 1 recalcula o GELU, nível 2 também os LayerNorms.
5. **Tensor = armazenamento + visão**: um tensor é um bloco 1D de memória (*storage*) mais uma *view* com a forma. Para o tensor $(B, T, C)$, o elemento `[b, t, c]` está no deslocamento `b*T*C + t*C + c`. O canal é a dimensão mais interna: avançar 1 no deslocamento percorre os canais. É a mesma ideia do `view` visto no [makemore](makemore.md) e no [Let's build GPT](transformer-gpt-nanogpt.md).
6. **Em C**: sem a abstração de tensor. O forward faz, para cada $(b, t)$, um ponteiro `x = inp + b*T*C + t*C`, calcula a média `m`, a variância `v` e `s = 1/sqrtf(v + eps)`, escreve a saída `n * weight[i] + bias[i]` e guarda `mean[b*T+t]` e `rstd[b*T+t]`. O backward faz **duas reduções** por posição (as médias de `dnorm` e de `dnorm * norm`) e depois acumula nos gradientes de entrada, peso e viés.
7. O tutorial termina conferindo a versão em C contra os dados de referência gravados pelo PyTorch, e diz que "o mesmo processo vale para as outras camadas, e a maioria é mais fácil que o LayerNorm".

## O modelo em C: alocar tudo de uma vez

Em `train_gpt2.c`, os **parâmetros** e as **ativações** são estruturas com muitos ponteiros, mas toda a memória vem de **um único `malloc`** para parâmetros, outro para gradientes, outro para os estados do otimizador (`m` e `v` do AdamW) e outro para as ativações; funções `fill_in_parameter_sizes` e `fill_in_activation_sizes` calculam os tamanhos e as estruturas apontam para trechos desse bloco. Isso evita alocar e liberar no meio do treino e deixa a **conta de memória explícita**. Para o GPT-2 pequeno (124M), o programa imprime `num_parameters: 124439808` (cerca de 124,4 milhões, incluindo os vieses) e `num_activations: 73323776` para o lote de teste.

O laço, simplificado: `gpt2_forward` (embedding de tokens e de posição, depois, por camada, LayerNorm, projeção QKV, atenção, projeção, residual, LayerNorm, MLP, residual; ao fim, LayerNorm final, `matmul` com o embedding transposto e softmax com perda), `gpt2_zero_grad`, `gpt2_backward`, `gpt2_update` (AdamW). A versão em CPU **finetuna** o GPT-2 124M no tinyshakespeare por 40 passos (lote 4, contexto 64) em poucos minutos num Mac, saindo de uma perda de validação de ~5,25 para ~4,11, o que basta para ver o código treinando. O comando é `OMP_NUM_THREADS=8 ./train_gpt2`.

## A versão CUDA: o que muda

O `train_gpt2.cu` e a pasta `llmc/` trazem as otimizações que fazem o código ser realmente rápido:

- **Precisão mista** (`floatX` = bf16 ou fp32 conforme o *build*); com **pesos mestres em fp32** (`use_master_weights`, ligado por padrão) e **arredondamento estocástico** ao converter para bf16.
- **Chamadas ao cuBLAS/cuBLASLt** para as multiplicações de matrizes, com a opção de **fundir o GELU** (`gelu_fusion`). Usar o cuBLAS no laço principal é, nas palavras do autor, uma decisão óbvia: deixa o código muito mais rápido com uma única linha e uma dependência comum.
- **Flash Attention do cuDNN** (`make train_gpt2cu USE_CUDNN=1`), desligado por padrão porque o cuDNN eleva o tempo de compilação de segundos para cerca de um minuto.
- **Recomputação** (`-r`): 0 não recalcula nada; 1 recalcula o GELU (padrão); 2 recalcula também os LayerNorms.
- **Kernels fundidos**, como o classificador (`fused_classifier.cuh`: softmax, perda e gradiente em um só *kernel*) e o resíduo fundido com o LayerNorm.
- **Várias GPUs e vários nós** com MPI e NCCL (`mpirun -np <GPUs> ./train_gpt2cu`), e a opção `zero_stage` (ZeRO, que divide o estado do otimizador entre as GPUs). Há três formas de inicializar o NCCL em vários nós: MPI, um sistema de arquivos compartilhado ou *sockets* TCP.
- **Experimentos e varreduras**: o README mostra um *script* que roda quatro taxas de aprendizado em quatro GPUs, cada uma numa sessão `screen`, escrevendo um log por taxa, e um caderno `dev/vislog.ipynb` para plotar.

A **reprodução do GPT-2 (124M)** em um nó, passo a passo, está documentada na *discussion* nº 481 do repositório; é considerada a melhor introdução prática ao projeto.

## A biblioteca de kernels (`dev/cuda`)

Cada arquivo `.cu` desenvolve **um kernel em várias versões**, em ordem aproximada de complexidade crescente e tempo decrescente, com instruções de compilação e execução no topo (`./layernorm_forward 4`). O programa roda primeiro a referência em CPU, depois o kernel na GPU, **confere a corretura** e então **mede vários tamanhos de bloco**. O fluxo é: escolher o kernel mais rápido, ajustar à mão (por exemplo, fixar o melhor tamanho de bloco) e colá-lo no `train_gpt2.cu`. Alguns exemplos de progressão:

- **`layernorm_forward`**: (1) porte ingênuo da CPU, que paraleliza sobre $B, T$ e itera sobre $C$; (2) paraleliza sobre $B, T, C$; (3) usa *cooperative groups*; (4) um jeito mais esperto de estimar a variância, $\text{var}(x) = \text{mean}(x^2) - \text{mean}(x)^2$, o que permite **uma única passagem** sobre $x$; (5) um bloco por linha em vez de um *warp* por linha.
- **`softmax_forward`**: porte ingênuo; kernel fundido; reduções dentro do *warp*; reduções no *warp* mais memória compartilhada entre *warps*; e as versões do **softmax online** (que calcula o máximo e a soma em uma só passagem).
- **`matmul_forward`**: versão ingênua, depois cuBLAS e cuBLASLt (que "deveria ser ainda mais rápida").
- **`attention_forward`**: porte ingênuo; uma implementação ingênua de **Flash Attention** (que, notavelmente, era cerca de **3× mais lenta** que a ingênua); uma versão cuBLAS + softmax parecida com a do PyTorch; e a do cuDNN.
- Há ainda kernels para o `encoder`, o `adamw`, a `global_norm` (norma global dos gradientes), a entropia cruzada, o GELU, o resíduo, `permute`, `trimat_forward` e `nccl_all_reduce`.
- Sem GPU, é possível rodar os testes de desempenho na plataforma Modal (`benchmark_on_modal.py`).

## Filosofia do repositório

1. **Educação**: a pasta `dev/cuda` é uma biblioteca de kernels bem documentados, do mais simples ao mais rápido.
2. **Velocidade prática**: o objetivo é reproduzir até o GPT-2 de 1,6 bilhão de parâmetros, usando o que há de mais rápido (cuBLAS, cuBLASLt, CUTLASS, cuDNN). Isso também serve de **limite superior de especialista** e de unidade de medida ("meus kernels manuais têm 80% da velocidade do cuBLAS").
3. **Restrição**: o código da raiz precisa continuar **simples e legível**. Uma PR que ganhe 2% à custa de 500 linhas de C complexo e uma dependência exótica **pode ser recusada**. Já o `dev/` é um espaço de rascunho onde certa complexidade é aceitável.

Há muitos *forks* e portes (AMD, C#, C++/CUDA, WebGPU, Go, Java, Rust, Mojo e outros).

## Como se encaixa no resto

- O **que cada kernel calcula** é o que foi visto no [Transformer e GPT](transformer-gpt-nanogpt.md); aqui o foco é **como e a que custo**.
- O princípio da [recomputação](#a-anatomia-de-um-tensor-em-c-o-tutorial-do-layernorm) (trocar memória por computação) é o mesmo ao qual o [nanochat](nanochat.md) recorre para caber modelos maiores.
- Para a **conta teórica** de FLOPs, memória e MFU, veja as tabelas na página do [nanoGPT](transformer-gpt-nanogpt.md).

## Fontes

- Repositório `karpathy/llm.c`: `README.md`, `doc/layernorm/layernorm.md`, `dev/cuda/README.md`, `train_gpt2.c`, `train_gpt2.cu`, `llmc/`.
- Discussão nº 481 do `llm.c` (reprodução do GPT-2 124M).
