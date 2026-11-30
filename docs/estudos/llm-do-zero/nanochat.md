# NANOCHAT: DO TOKENIZADOR AO CHAT EM UM SÓ REPOSITÓRIO

O nanochat é o "ChatGPT mínimo de ponta a ponta" do Karpathy: um repositório pequeno e legível que cobre **tokenização, pré-treino, ajuste fino, avaliação, inferência e uma interface de conversa**, pensado para rodar em **um único nó de GPUs**. É o sucessor do [nanoGPT](transformer-gpt-nanogpt.md) (que cobria só o pré-treino) e a base sobre a qual o [autoresearch](autoresearch.md) experimenta. A promessa central: treinar um modelo com a capacidade do GPT-2 (que custou cerca de US$ 43 mil em 2019) por algo como **US$ 50 a 100**, em cerca de **1,5 a 3 horas num nó 8×H100**, e depois conversar com ele.

A filosofia é a oposta de um *framework*: nada de grandes objetos de configuração, fábricas de modelos ou cadeias de `if/else`; o código é uma "linha de base forte", coesa, mínima e fácil de bifurcar. A política de contribuição pede que se declare qualquer parte substancialmente escrita por um LLM.

## O "dial" único: a profundidade

O repositório é configurado em torno de **um único número, `--depth`** (o número de camadas do Transformer). Dele saem automaticamente todos os outros hiperparâmetros, para que o modelo resultante seja **ótimo em computação**:

| O que | Como depende da profundidade |
|---|---|
| Largura do modelo | `depth × 64` (razão de aspecto 64), arredondada para múltiplo da dimensão da cabeça |
| Cabeças | largura / 128 (dimensão da cabeça padrão: 128) |
| Horizonte de treino | `tokens = razão × parâmetros` (ver "Leis de escala" abaixo) |
| Tamanho do lote total | calculado a partir do horizonte (ver abaixo) |
| Taxas de aprendizado e *weight decay* | ajustados pelo tamanho do lote e pelo horizonte |

Assim, quem quer um modelo maior ou menor só pede `--depth=12`, `--depth=20`, `--depth=26`, e "tudo funciona". Variando a profundidade se obtém uma **série de modelos** (a "miniseries") que serve para estudar leis de escala. Para experimentar rápido (pré-treinos de ~5 minutos), o autor prefere o **d12** (do tamanho do GPT-1): muda-se uma coisa, treina-se de novo e observa-se o efeito, em um laço de iteração curto.

Métricas observadas em cada experimento: `val_bpb` (perda de validação em **bits por byte**, invariante ao tamanho do vocabulário; ver abaixo) em função de passos, tempo e FLOPs; o **CORE** (a métrica do artigo DCLM); uso de VRAM; **MFU** (utilização de FLOPs do modelo) e tokens/s.

## O pipeline (o `speedrun.sh`)

O arquivo `runs/speedrun.sh` é a receita completa para um nó 8×H100:

1. Baixar fragmentos do conjunto de dados de pré-treino (em paralelo, com o treino do tokenizador).
2. **Treinar o tokenizador** (`scripts/tok_train.py`, um BPE em Rust, no estilo do GPT-4, vocabulário de **32.768** tokens, padrão de divisão parecido com o do `cl100k`, mas casando **números de até 2 dígitos**) e avaliá-lo (`tok_eval.py`: taxa de compressão).
3. **Pré-treino** do modelo base: `base_train --depth=24 --target-param-data-ratio=8 --device-batch-size=16 --fp8`.
4. **Avaliar o modelo base** (`base_eval`: CORE, bits por byte, amostras).
5. **Ajuste fino supervisionado** (`chat_sft`) sobre mistura de tarefas (SmolTalk e outras) e **avaliação do modelo de chat** (`chat_eval`: ARC, GSM8K, HumanEval, MMLU).
6. Opcionalmente, **aprendizado por reforço** (`chat_rl`) e conversa por linha de comando (`chat_cli`). Há um *engine* de inferência com **cache KV** e uma ferramenta de execução de Python em ambiente restrito (o modelo pode usar uma calculadora ou rodar código).

Notas práticas: o código roda em uma única GPU omitindo `torchrun` (ele troca automaticamente por **acumulação de gradiente**, com resultados quase idênticos, mas 8× mais lento); com menos de 80 GB de VRAM, reduz-se `--device-batch-size`; há um roteiro para CPU/MPS (`runcpu.sh`) com um modelo bem pequeno.

**Placar "tempo até o GPT-2"** (um *leaderboard*, inspirado no modded-nanogpt): mede-se o **tempo de relógio** necessário para superar o CORE do GPT-2 de 1,6 bilhão de parâmetros (0,2565) em um nó 8×H100. O GPT-2 original levou 168 horas. A evolução, pelo registro do repositório: 3,04 h (linha de base d24, janeiro de 2026), 2,91 h (d26 com FP8), 2,76 h (lote de 1M tokens), **2,02 h** (troca do conjunto de dados para o NVIDIA ClimbMix), **1,80 h** e **1,65 h** (duas rodadas do [autoresearch](autoresearch.md)). Os custos citados variam conforme a fonte e a data: o README fala em cerca de US$ 48 e ~2 h; uma discussão de janeiro registra ~US$ 73 e ~3 h (com a US$ 3 por GPU-hora).

## A arquitetura (`nanochat/gpt.py`)

Um GPT moderno e enxuto, que difere do GPT-2 clássico de várias formas. Cada item abaixo vem do cabeçalho e do corpo do módulo:

- **RoPE** (embeddings rotacionais) no lugar dos embeddings de posição aprendidos: a posição entra por rotação de pares de dimensões de $q$ e $k$.
- **RMSNorm sem parâmetros** (`F.rms_norm`, sem ganho/viés aprendidos), aplicada também logo após o embedding de tokens.
- **QK-norm**: normaliza queries e keys antes do produto escalar (estabiliza a atenção).
- **GQA** (atenção por grupos de queries): menos cabeças de key/value do que de query, para economizar memória no cache KV.
- **MLP com ativação ReLU²** (a ReLU elevada ao quadrado), sem viés em nenhuma camada linear.
- **Embedding e `lm_head` separados** (sem amarração de pesos).
- **Atenção com janela deslizante**, padrão `SSSL` repetido entre camadas: `S` = janela curta, `L` = contexto completo (a última camada é sempre longa), para economizar computação.
- **Flash Attention 3** quando compatível, com fallback automático para o `scaled_dot_product_attention` do PyTorch.
- **Teto suave dos logits** (*softcap*): `logits = 15 · tanh(logits / 15)`, calculado em fp32.
- **Escalares residuais aprendidos**: `resid_lambdas` (escala da via residual a cada camada, iniciado perto de 1,15 e descendo a ~1,05) e `x0_lambdas` (mistura de volta o embedding inicial a cada camada, iniciado em 0,2 e descendo a 0,05), além de um **"smear"** (mistura o embedding do token anterior com um portão pequeno, dando informação de bigrama quase de graça) e um **"backout"** (subtrai uma fração da via residual do meio da rede antes de projetar para os logits).
- **Value embeddings**: em camadas alternadas, um embedding de token extra é somado ao *value* da atenção, uma "ajuda" por token que entra diretamente nos values.
- **Precisão explícita**: não usa `torch.amp.autocast`. Há um único `COMPUTE_DTYPE` global (`bfloat16` em GPUs Ampere ou mais novas, `float32` nas antigas e na CPU; `float16` com `GradScaler` sob pedido). Os pesos são guardados em fp32 (para o otimizador) e uma camada `Linear` própria os converte para o tipo de computação na ida; os embeddings ficam direto no tipo de computação para economizar memória. É uma forma de ter o benefício do precisão mista com controle total.
- **FP8** opcional (`--fp8`, requer H100): treina as camadas lineares em FP8 via `torchao`, com a receita *tensorwise* (mais rápida) ou *rowwise* (mais precisa).

## Otimizador: Muon para as matrizes, AdamW para o resto

As matrizes das camadas (os pesos 2D dos blocos) são treinadas com o **Muon** (que ortogonaliza a atualização de cada matriz, com variantes como NorMuon, o método "Polar Express" para a ortogonalização, e *weight decay* "cauteloso"); o restante é treinado com **AdamW** em grupos diferentes, cada um com sua taxa: embeddings (≈ 0,3), `lm_head` (≈ 0,008), os value embeddings, os escalares (≈ 0,5; o "smear" e "backout" com ≈ 0,2) e as matrizes com Muon (≈ 0,02, com *weight decay* ≈ 0,28). As taxas das matrizes seguem uma escala dependente da largura do modelo. O cronograma tem aquecimento curto (40 passos), taxa constante e **decaimento final longo** (65% dos passos), e o momento do Muon sobe até ~0,97 e desce a ~0,90 durante o decaimento. Os valores exatos mudam com o tempo; o relevante é a divisão de papéis: uma regra para matrizes, outra para tabelas e escalares.

## Dados e carregador

- **Conjunto de dados**: começou com o FineWeb-EDU (100B) e foi trocado em março de 2026 pelo **NVIDIA ClimbMix** (400B), o que reduziu o tempo até o GPT-2 de 2,76 h para 2,02 h, um salto maior que qualquer ajuste de arquitetura.
- **Carregador alinhado ao BOS** com *bin packing*: cada sequência do lote **começa em um token de início de documento**, e os documentos são empacotados para minimizar o desperdício, **cortando** (*cropping*) o que não couber (uma estratégia "BestFit-crop"), em vez de concatenar documentos aleatoriamente com contexto atravessando fronteiras. A versão com atenção de comprimento variável (*varlen*) foi testada e deu resultado negativo.
- **Métrica independente do vocabulário**: bits por byte (`val_bpb`), para que mudanças de tokenizador ou de vocabulário sejam comparáveis.

## Leis de escala e tamanho do lote

- **Razão tokens:parâmetros**. O artigo Chinchilla sugere cerca de 20 tokens por parâmetro. As medições do nanochat (miniseries e `scaling_laws.sh`) mostram que, para a *arquitetura e o otimizador deste repositório*, o ótimo é bem menor, perto de **8** tokens por parâmetro de "escala" (parâmetros das matrizes dos blocos mais `lm_head`), e é por isso que o `speedrun.sh` usa `--target-param-data-ratio=8` (o padrão do script de treino é 12). O número de passos é `razão × parâmetros / tamanho do lote`.
- **Tamanho de lote automático**. O lote total deixou de ser fixo (2¹⁹ ≈ 0,5M tokens): o ótimo cresce com o horizonte de treino. A regra usada é
  $B_\text{ótimo} = B_\text{ref}\,(D/D_\text{ref})^{0{,}383}$, com $B_\text{ref} = 2^{19}$ no d12, arredondada para a potência de 2 mais próxima (referências: Bergsma et al. sobre leis de potência para lote, modelo e horizonte; McCandlish et al. sobre treino em lotes grandes). Na prática: d8 usa 2¹⁸ tokens, d10 a d16 usam 2¹⁹, d18 a d26 usam 2²⁰ e d32 a d50 usam 2²¹. As taxas de aprendizado e o *weight decay* são reescalados com o lote e o horizonte (o decaimento escala com $\sqrt{B/B_\text{ref}}$ e com a razão entre horizontes de referência e atual).
- **CORE**: métrica composta (do artigo DCLM) sobre muitas tarefas, que serve para comparar com o GPT-2 e com o GPT-3 (há um caderno que estima o CORE do GPT-3).

## O diário de resultados negativos

O arquivo `dev/LOG.md` registra o que se tentou, **inclusive o que não funcionou**, e isso vale tanto quanto o código. Entradas notáveis (todas negativas, salvo indicação):

- **Mixture of Experts**: implementação fácil de começar, difícil de fechar bem; veredito negativo.
- **SwiGLU** no lugar de ReLU²: sem ganho.
- **Bigram hash embeddings** ("Engram-lite"): testado e revertido.
- **Atenção de comprimento variável**, **DyT** (substituto da normalização), **Hyperball/MuonH**, e várias ideias "do modded-nanogpt" ou do desafio *parameter-golf*: sem ganho ou mistas.
- **Misturas de pré-treino** (FineWeb, uma mistura própria, a do Olmo): negativas; o que valeu foi o ClimbMix.
- **Tirar o autocast e gerenciar o tipo de dado explicitamente** (com `GradScaler` para fp16): adotado, para ter controle total.
- **FP8 com `torchao`**: ganho de velocidade real, com lições de integração (o ganho depende do tamanho do modelo).
- **Rampa de tamanho de lote**: testada por fatiar os micro-lotes e atualizar mais vezes no começo; não adotada.

## Como acrescentar uma habilidade (o guia do "r em strawberry")

Uma das discussões do repositório ensina a **dar uma nova capacidade ao modelo de chat** usando como exemplo a contagem de letras (quantos "r" há em "strawberry"): em vez de esperar que a habilidade emerja, **gera-se dados sintéticos de tarefa** (tarefas de "SpellingBee"), mistura-se isso ao ajuste fino supervisionado e verifica-se com uma avaliação. A lição geral é a de que as capacidades de um modelo pequeno **se constroem por dados e por tarefas bem especificadas**, e que o problema da contagem de letras tem a ver com [tokenização](tokenizacao-bpe.md): o modelo vê tokens, não letras.

## O que levar daqui

1. **Um dial só (profundidade) mais as leis de escala medidas** é uma forma poderosa de reduzir o espaço de busca.
2. **A maior parte do ganho de velocidade veio de dados e de software** (conjunto de dados melhor, FP8, lote ótimo), não de uma arquitetura nova.
3. **Registrar o que falhou** economiza tempo de todo mundo.
4. O nanochat é a base natural para **experimentos conduzidos por um agente**, que é o assunto do [autoresearch](autoresearch.md).

## Fontes

- Repositório `karpathy/nanochat`: `README.md`, `nanochat/gpt.py`, `scripts/base_train.py`, `runs/speedrun.sh`, `dev/LOG.md`.
- Discussões do repositório: nº 481 (*Beating GPT-2 for <<$100: the nanochat journey*), nº 420 (*miniseries v1*), nº 164 (*counting r in strawberry*).
- Bergsma et al., *Power Laws for Batch Size, Model Size, and Training Horizon* (2025); McCandlish et al., *An Empirical Model of Large-Batch Training* (2018).
