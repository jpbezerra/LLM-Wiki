# TRANSFORMER E GPT (NANOGPT)

O nanoGPT é a forma mais curta de ter um GPT treinável de verdade: `model.py` com cerca de 300 linhas (a definição do modelo, capaz de carregar os pesos do GPT-2 da OpenAI) e `train.py` com cerca de 300 linhas (o laço de treino). O repositório reproduz o GPT-2 de 124M de parâmetros no OpenWebText em um nó 8×A100 de 40 GB em cerca de 4 dias. Hoje está **deprecado**: o autor aponta o [nanochat](nanochat.md) como sucessor, mas o nanoGPT continua sendo a leitura mais limpa para entender o Transformer e as contas do treino.

## O modelo (GPT-2)

Um GPT é um Transformer **só decodificador** que prevê o próximo token. Fluxo, para uma entrada `idx` de forma $(B, T)$ (lote × tempo):

1. **Embeddings**: soma do embedding do token (vocabulário × $C$) com um embedding de **posição aprendido** ($T_{\max} \times C$). Forma $(B, T, C)$, em que $C$ = `n_embd`.
2. **`n_layer` blocos** idênticos, cada um com **pré-normalização** e conexões residuais:

$$
x \leftarrow x + \text{Attn}(\text{LN}(x)), \qquad x \leftarrow x + \text{MLP}(\text{LN}(x))
$$

3. **LayerNorm final** e uma camada linear $C \to V$ que produz os logits.
4. Perda: entropia cruzada contra o próximo token.

### Atenção causal multi-cabeça

Para cada posição, o modelo calcula consulta $q$, chave $k$ e valor $v$ por projeções lineares (no código, uma única matriz `c_attn` de $C \to 3C$, cortada em três). Com `n_head` cabeças, cada uma de dimensão $d = C / n_{head}$:

$$
\text{Atenção}(Q, K, V) = \text{softmax}\!\left(\frac{Q K^\top}{\sqrt{d}} + M\right) V
$$

em que $M$ é a **máscara causal** (0 para posições passadas e $-\infty$ para as futuras), de modo que cada token só enxerga o que veio antes. O fator $1/\sqrt{d}$ evita que os produtos escalares cresçam com a dimensão e saturem o softmax. As saídas das cabeças são concatenadas e passam por uma projeção `c_proj` ($C \to C$). Se o PyTorch for ≥ 2.0, o código usa `scaled_dot_product_attention` (Flash Attention) em vez de materializar a matriz $T \times T$.

O custo dessa conta cresce com $T^2$. Como os modelos atuais contornam isso está em [Atenção linear e Gated DeltaNet](atencao-linear-gated-deltanet.md).

### MLP

Duas camadas lineares com expansão de 4× e GELU no meio: $C \to 4C \to C$. É onde cada posição "computa" o que a atenção reuniu (a atenção é a comunicação entre posições, o MLP a computação por posição).

### Detalhes que importam

- **Weight tying**: o embedding de entrada (`wte`) e a cabeça de saída (`lm_head`) compartilham os mesmos pesos. Isso economiza $V \cdot C$ parâmetros (cerca de 38,6 milhões no GPT-2 pequeno).
- **Inicialização**: pesos com desvio 0,02; as projeções que escrevem no fluxo residual (`c_proj`) usam $0{,}02 / \sqrt{2 \cdot n_{layer}}$, porque cada bloco soma duas contribuições ao fluxo e a variância do resíduo cresceria com a profundidade.
- **Weight decay só em matrizes**: parâmetros com 2 ou mais dimensões (matrizes e embeddings) recebem decaimento; vieses e parâmetros de LayerNorm (1D) não. AdamW com versão *fused* em CUDA quando disponível.
- **Amostragem** (`generate`): aplica o modelo no contexto atual, pega os logits da última posição, divide pela temperatura, opcionalmente corta nos `top_k` mais prováveis, aplica softmax e sorteia o próximo token.

## Construindo um GPT do zero, passo a passo (o caminho didático)

Esta seção reconstrói o modelo acima na ordem em que ele é entendido mais facilmente: começa com o modelo mais simples possível e acrescenta, uma peça por vez, o que cada uma ganha. O alvo é um modelo **de caracteres** treinado no *Tiny Shakespeare* (cerca de 1 milhão de caracteres, **65** símbolos distintos), com o objetivo de ver como funciona o núcleo do ChatGPT, e não de reproduzi-lo (ele é um sistema de produção, treinado em boa parte da internet e com etapas de ajuste fino).

### Dados, tokens e lotes

- **Tokenização**: converter texto em inteiros. Em nível de caractere o vocabulário é pequeno (65), com `encode` e `decode` triviais, mas as sequências ficam longas. Os esquemas usados na prática são de **subpalavras**: o SentencePiece (Google) e o BPE do `tiktoken` (OpenAI; o do GPT-2 tem ~50 mil tokens, de modo que "hi there" vira apenas 3 inteiros). É uma troca entre o tamanho do vocabulário e o comprimento das sequências (veja [Tokenização e BPE](tokenizacao-bpe.md)).
- **Divisão**: 90% treino, 10% validação.
- **Janelas**: nunca se alimenta o texto inteiro; sorteiam-se trechos de comprimento até `block_size` (o contexto máximo; no exemplo, 8). Um trecho de `block_size + 1` caracteres contém **`block_size` exemplos** de treino ao mesmo tempo: com contexto de 1, 2, ..., 8 caracteres, o alvo é sempre o caractere seguinte. Isso não é só eficiência: a rede **aprende a prever com contextos de qualquer tamanho**, de 1 até `block_size`, o que é necessário na geração (que começa com um único caractere e precisa de qualquer tamanho depois). Passado `block_size`, o contexto é **truncado**.
- **Lotes**: `batch_size` trechos independentes empilhados em um tensor, só por eficiência da GPU (são independentes, não "conversam"). `get_batch` sorteia posições aleatórias, monta `x` (os `block_size` caracteres a partir de `i`) e `y` (os mesmos deslocados em 1, ou seja, os alvos), com `torch.stack`. Um lote de 4×8 traz **32 exemplos independentes**.

### O modelo mais simples: bigrama com tabela de embedding

Uma tabela `nn.Embedding(vocab, vocab)`: cada token indexa uma linha de logits do próximo caractere. A saída tem forma $(B, T, C)$. Para a perda, `F.cross_entropy` exige $(N, C)$, então achata-se com `view(B*T, C)` e os alvos com `view(B*T)`. Perda inicial esperada: $-\ln(1/65) \approx 4{,}17$ (obteve-se 4,87, o que mostra que a inicialização não é perfeitamente difusa). A função `generate` pega o contexto $(B, T)$, calcula os logits, usa **só o último passo**, aplica softmax, sorteia com `torch.multinomial` e concatena à sequência; repete até gerar `max_new_tokens`. Treinado com AdamW (taxa da ordem de $10^{-3}$) e lote 32, a perda cai de ~4,7 para ~2,5, mas o texto continua ruim, porque os tokens **não se comunicam**: a previsão depende só do último caractere. A função de geração já é escrita de forma geral (guarda o histórico) para depois funcionar com o Transformer. Pequenos aspectos práticos incorporados ao script: dispositivo (`cuda`) para dados e modelo, e um `estimate_loss` com `@torch.no_grad()` e `model.eval()` que **tira a média em vários lotes**, porque a perda de um único lote é muito ruidosa.

### O truque matemático da atenção: média ponderada com matriz triangular

Queremos que cada token só receba informação dos **anteriores** (e dele mesmo), nunca dos futuros, pois os futuros são justamente o que se quer prever. A forma mais simples de comunicação é uma **média** dos vetores anteriores (um "saco de palavras", bastante lossy, pois perde a ordem e o espaço, mas serve de ponto de partida). Evoluções do mesmo cálculo, todas equivalentes:

1. Um laço duplo (batch e tempo) tirando a média dos prefixos: correto, mas lento.
2. **Multiplicação de matrizes** com a matriz triangular inferior normalizada: `wei = torch.tril(torch.ones(T, T)); wei = wei / wei.sum(1, keepdim=True); out = wei @ x`. Cada linha de `wei` diz quanto de cada token anterior entra naquela posição, e o resultado é uma média ponderada em uma só operação em lote.
3. **Softmax com máscara**: `wei = torch.zeros(T, T); wei = wei.masked_fill(tril == 0, float('-inf')); wei = F.softmax(wei, dim=-1)`. Os zeros iniciais são "afinidades" e o `-inf` impede qualquer comunicação com o futuro; o softmax então normaliza. É esta a versão que serve de base para a auto-atenção, porque as afinidades deixam de ser constantes e passam a ser **dependentes dos dados**.

Antes disso, acrescenta-se ao embedding de token um **embedding de posição** (tabela `block_size × n_embd`, soma com broadcasting), porque a atenção por si só não tem noção de espaço: ela opera sobre um conjunto de vetores.

### Uma cabeça de auto-atenção

Cada token, em cada posição, emite três vetores por projeções lineares sem viés (`nn.Linear(n_embd, head_size, bias=False)`):

- **query** ("o que estou procurando?"),
- **key** ("o que eu contenho?"),
- **value** ("o que eu comunicarei se você se interessar por mim?").

As afinidades são o produto escalar entre queries e keys: `wei = q @ k.transpose(-2, -1)` (forma $(B, T, T)$, uma matriz $T \times T$ por exemplo do lote). Se query e key estão alinhados, a afinidade é alta e o token aprende muito sobre aquele outro. Depois: **máscara triangular** (`masked_fill`), softmax, e a saída é `wei @ v` (agrega-se o *value*, não o `x` bruto). Um exemplo intuitivo do autor: uma vogal na posição 8 pode gerar uma query "procuro consoantes nas posições anteriores", e as consoantes anteriores têm keys que casam com isso.

**Observações conceituais** (as mais importantes do vídeo):

1. A atenção é um **mecanismo de comunicação** entre nós de um grafo dirigido: cada nó agrega, por soma ponderada e de forma dependente dos dados, a informação dos nós que apontam para ele. No modelo de linguagem, o grafo é "cada token vê os anteriores"; em outros domínios poderia ser qualquer grafo.
2. **Não há noção de espaço** (por isso o embedding de posição). É diferente de uma convolução, que tem o espaço embutido.
3. Os exemplos do lote nunca se comunicam entre si.
4. **Bloco de decodificador versus de codificador**: a máscara triangular é o que faz do bloco um decodificador (autorregressivo); remover a linha da máscara deixa todos os nós conversarem, e é o que se faz em um codificador (por exemplo, análise de sentimento, em que se quer o texto inteiro).
5. **Auto-atenção versus atenção cruzada**: é "auto" porque keys, queries e values vêm da **mesma** fonte $x$. Na atenção cruzada, as queries vêm de $x$, mas keys e values vêm de uma fonte externa (por exemplo, a saída de um codificador).
6. **Atenção escalada** (a divisão por $\sqrt{d_k}$, `wei = q @ k.T * head_size**-0.5`): se $q$ e $k$ têm variância 1, a variância de `q @ k.T` é da ordem de `head_size`; escalando por $1/\sqrt{\text{head\_size}}$ ela volta a ser 1. Isso importa porque o softmax de valores muito grandes converge para um vetor **one-hot** (muito "pontudo": o token só olharia para um outro), e isso é especialmente indesejável na inicialização. Ilustração do autor: o softmax de um vetor de valores pequenos é difuso, mas o mesmo vetor multiplicado por 8 já fica quase concentrado no maior valor.
7. A matriz triangular entra no módulo como um **buffer** (`register_buffer('tril', ...)`), não como parâmetro.

Com uma cabeça (e `head_size = n_embd`), a perda vai de 2,5 para ~2,4 (usando taxa menor, porque a auto-atenção não tolera taxas muito altas). Na geração é preciso **recortar o contexto aos últimos `block_size` tokens**, senão a tabela de posições estoura.

### Multi-cabeças, MLP e blocos

- **Multi-head attention**: várias cabeças em paralelo, com as saídas **concatenadas** na dimensão dos canais. Com `n_embd = 32`, 4 cabeças de `head_size = 8` dão 32 de novo. São 4 canais de comunicação independentes (um token pode procurar vogais, outro consoantes de certa posição...). O autor compara com **convoluções em grupos**. Perda: ~2,28.
- **MLP posição a posição** (`FeedForward`): `Linear → ReLU → Linear`, aplicado a cada token independentemente. A atenção é a **comunicação**; o MLP é a **computação** em cima do que cada token coletou ("antes os tokens olhavam uns para os outros mas não tinham tempo de pensar"). Perda: ~2,24.
- **Bloco**: comunicação (atenção multi-cabeça) seguida de computação (MLP), repetido várias vezes (`nn.Sequential` de blocos). Sozinho, empilhar blocos treina mal; faltam duas ideias.

### Conexões residuais, projeção, LayerNorm e Dropout

- **Residuais** (He et al., ResNet, 2015): $x \leftarrow x + \text{sublayer}(x)$. Pense em uma **via residual** que vai da entrada à saída só por somas, da qual cada bloco "se bifurca", computa algo e **soma de volta**. No backward, a soma distribui o gradiente igualmente para os dois ramos, então há uma "super-rodovia de gradiente" da perda até a entrada, sem impedimentos; e os blocos residuais costumam ser inicializados de modo que, no início, contribuam pouco, entrando "em operação" ao longo da otimização. Isso é decisivo para redes profundas.
- **Projeção**: depois da concatenação das cabeças, aplica-se um `nn.Linear(n_embd, n_embd)`, a projeção de volta para a via residual. O MLP tem uma largura interna de **$4 \times$ `n_embd`** (como no artigo), com a segunda linear voltando a `n_embd`. Perda: **2,08**, e o treino começa a se afastar da validação.
- **LayerNorm**: igual ao BatchNorm da série makemore, mas normaliza **as linhas** (cada token, sobre seus `n_embd` canais) em vez das colunas; como a conta não atravessa exemplos, **não há buffers nem modo treino/avaliação**. Usa-se a formulação **pré-norma** (a normalização vem *antes* da subcamada: `x = x + sa(ln1(x))`, `x = x + ffwd(ln2(x))`), que difere do artigo original (pós-norma) e é a prática atual, mais um LayerNorm final antes da camada que decodifica os logits. Perda: **2,06**; o autor espera que ajude mais em redes maiores e mais profundas.
- **Dropout** (Srivastava et al., 2014): a cada passo desliga-se aleatoriamente uma fração dos neurônios (vira zero), como se treinasse um conjunto de sub-redes. Aplica-se antes da conexão de volta à via residual, no fim da atenção multi-cabeça e nos pesos de atenção após o softmax. No modelo maior, 20%.

### O modelo "escalado"

`batch_size = 64`, `block_size = 256` (agora com 256 caracteres de contexto), `n_embd = 384`, **6 cabeças** (64 dimensões cada), **6 camadas**, dropout 0,2 e taxa menor. Em cerca de 15 minutos numa A100, a validação chega a **1,48** (de 2,07), com texto que imita Shakespeare na forma mas não faz sentido. O modelo tem cerca de **10 milhões de parâmetros** e o conjunto de dados equivale a ~300 mil tokens do vocabulário da OpenAI.

### Por que a figura do artigo é diferente (codificador–decodificador)

O artigo "Attention Is All You Need" era sobre **tradução automática**, então tinha um **codificador** (lê o francês, sem máscara triangular, todos os tokens conversam) e um **decodificador** (gera o inglês, com a máscara, e com uma **atenção cruzada** em cada bloco: queries vindas do decodificador, keys e values vindos da saída do codificador, de modo que a geração é **condicionada** ao texto codificado). A geração começa com um token especial de início e termina com um de fim. O GPT não condiciona em nada, só imita um texto, então é **só decodificador**: bloco com auto-atenção mascarada e MLP, sem a atenção cruzada.

### Do nosso modelo ao nanoGPT e ao ChatGPT

- **`model.py` do nanoGPT**: praticamente o mesmo. A diferença é que as cabeças são calculadas **em lote** em um único tensor 4D $(B, \text{heads}, T, d)$ em vez de uma lista de cabeças concatenadas (é equivalente e mais eficiente), usa **GELU** em vez de ReLU (para carregar os pesos do GPT-2), e separa os parâmetros com e sem *weight decay*. O `train.py` acrescenta checkpoints, decaimento da taxa, `torch.compile` e treino distribuído.
- **Escala**: o GPT-3 (175 bilhões de parâmetros, treinado em **300 bilhões de tokens**) tem arquitetura praticamente igual à do vídeo, mas é um milhão de vezes mais treinado em tokens e ~10 mil a 1 milhão de vezes maior, dependendo de como se conta, e exige milhares de GPUs. Isso é só o **pré-treino**.
- **Ajuste fino para virar um assistente**: o modelo pré-treinado é só um completador de documentos: responde pergunta com pergunta ou continua uma notícia. O ChatGPT, segundo o post da OpenAI, tem três etapas depois: (1) **ajuste fino supervisionado** com milhares de exemplos de pergunta e resposta, (2) avaliadores humanos **ranqueiam** respostas e com isso treina-se um **modelo de recompensa**, (3) um otimizador de aprendizado por reforço com gradiente de política (**PPO**) ajusta a política para maximizar a recompensa. Boa parte desses dados é interna da OpenAI e difícil de replicar. O nanoGPT só cobre o pré-treino.


## O laço de treino

Valores padrão do `train.py` (reprodução do GPT-2 124M):

| Item | Valor |
|---|---|
| Contexto (`block_size`) | 1.024 |
| Micro-lote × acúmulo de gradiente | 12 × (5 × 8) por iteração, ou seja, ~0,5 milhão de tokens por passo |
| Taxa de aprendizado | máx. $6 \times 10^{-4}$, *warmup* linear de 2.000 passos, depois **decaimento cosseno** até $6 \times 10^{-5}$ (cerca de 1/10) em 600.000 passos |
| Otimizador | AdamW, $\beta_2 = 0{,}95$, *grad clipping* em 1,0 |
| Precisão | `bfloat16` (autocast) quando disponível; `float16` usa `GradScaler` automaticamente |
| Aceleração | `torch.compile` e DDP para múltiplas GPUs |

Pontos de projeto do laço:

- **Acúmulo de gradiente**: o lote que cabe na memória é pequeno; somar gradientes de vários micro-lotes antes de atualizar simula um lote grande (no DDP, o número de passos de acúmulo é dividido pelo número de processos).
- **Warmup**: no começo, as estatísticas do Adam ainda são ruins e os gradientes grandes; subir a taxa devagar evita divergência.
- **Cosseno até um mínimo**: a taxa decai suavemente até cerca de 10% do máximo, e o horizonte (`lr_decay_iters`) deve ser da ordem do número total de iterações (recomendação do Chinchilla).
- **Avaliação periódica** (`eval_interval`) em lotes aleatórios do treino e da validação para estimar as perdas; o checkpoint é salvo sempre ou só quando a validação melhora.
- Para ajustar ao seu hardware, o README ensina a reduzir o modelo (`n_layer`, `n_head`, `n_embd`, `block_size`) e desligar `compile` para rodar na CPU ou num laptop.

!!! note "Treinar vs. ajustar fino"
    O mesmo código serve para treinar do zero (char-level no Shakespeare em ~3 minutos numa A100) ou para ajustar fino a partir de pesos do GPT-2 (`init_from='gpt2'`), com taxa menor e menos iterações.

## As contas do modelo (notebook `transformer_sizing`)

Este notebook é uma "teoria do Transformer": estima parâmetros, FLOPs, memória e utilização sem rodar nada. Vale refazer à mão.

### Parâmetros do GPT-2 pequeno ($C = 768$, 12 camadas, $V = 50.257$, $T = 1024$, sem viés)

| Componente | Parâmetros | Fórmula |
|---|---|---|
| Embedding de posição | 786.432 | $T \cdot C$ |
| Embedding de token | 38.597.376 | $V \cdot C$ |
| Atenção: QKV | 1.769.472 por bloco | $3C^2$ |
| Atenção: projeção | 589.824 por bloco | $C^2$ |
| MLP: expansão | 2.359.296 por bloco | $4C^2$ |
| MLP: contração | 2.359.296 por bloco | $4C^2$ |
| LayerNorms | 768 cada | $C$ |
| Cabeça de saída | 0 | compartilha os pesos do embedding |
| **Total** | **124.337.664** | bate com o número da OpenAI |

Cada bloco tem cerca de $12C^2$ parâmetros; os embeddings pesam cerca de **31,7%** do total, uma fração enorme para um modelo pequeno e que cai muito em modelos grandes.

### FLOPs de um passo (forward)

Regra: uma multiplicação de matrizes $(B \times C) \cdot (C \times D)$ custa $2BCD$ FLOPs (um multiply-add conta 2). Só se contam as operações com pesos; LayerNorm e softmax são desprezíveis. Para uma sequência de 1.024 tokens:

| Parte | FLOPs |
|---|---|
| Atenção: QKV | $2 T \cdot 3C^2$ |
| Atenção: pontuações $QK^\top$ | $2 T^2 C$ |
| Atenção: redução com $V$ | $2 T^2 C$ |
| Atenção: projeção | $2 T C^2$ |
| MLP (as duas camadas) | $2 \cdot 2 T \cdot 4C^2$ |
| Cabeça de saída (logits) | $2 T C V$ |

Em números, um bloco custa cerca de 17,7 GFLOPs (atenção 8,05 e MLP 9,66), os 12 blocos somam cerca de 72,9% do forward, e a cabeça de saída cerca de 27,1%. O forward totaliza ~291,6 GFLOPs por sequência. Como o backward custa cerca de **2×** o forward, forward + backward = **3×**: ~874,9 GFLOPs.

A fórmula do artigo PaLM dá quase o mesmo: $6N + 12 L H Q T$ FLOPs por token (com $N$ os parâmetros sem o embedding de posição, $L$ camadas, $H$ cabeças, $Q$ dimensão da cabeça e $T$ o contexto), e o notebook encontra razão 1,0001 entre as duas.

### Memória

Os parâmetros são guardados em fp32 (4 bytes) e o AdamW mantém 2 buffers por parâmetro (média e variância), então o checkpoint tem cerca de $3 \times 4 \times N$ bytes: **1,49 GB** estimados contra 1,54 GB medidos num `wc -c` (a "gordura" de 3% são metadados). Em uma A100 de 40 GB isso é só 3,7% da memória; a maior parte vai para as **ativações** do forward e do backward, e isso muda drasticamente conforme o modelo cresce.

### MFU (utilização de FLOPs do modelo)

Medindo 100 sequências em 0,755 s numa A100 (312 TFLOPS em bf16 nos tensor cores):

$$
\text{MFU} = \frac{\text{FLOPs úteis por segundo}}{\text{FLOPs de pico}} = \frac{874{,}9 \times 10^{9} \cdot (100 / 0{,}755)}{312 \times 10^{12}} \approx 37\%
$$

O alvo razoável é 50% ou mais, não só numa GPU mas num DDP inteiro. Por isso o `train.py` tem `estimate_mfu` para acompanhar durante o treino.

### Custo total: a regra $6ND$

O custo de treinar um modelo com $N$ parâmetros em $D$ tokens é aproximadamente

$$
C \approx 6 N D
$$

(2 FLOPs por parâmetro no forward, 4 no backward). Para o GPT-2 pequeno com 300 bilhões de tokens, a conta com um nó de 8×A100 a 30% de MFU dá:

$$
\frac{6 \times 124{,}3 \times 10^{6} \times 300 \times 10^{9}}{312 \times 10^{12} \times 8 \times 0{,}3} \approx 3{,}46 \text{ dias}
$$

O autor treinou o modelo e ele convergiu em cerca de 4 dias, então a estimativa é boa. Ainda falta incluir tráfego de memória (carga e escrita), que é a outra restrição além dos FLOPs; o notebook deixa isso como pendência.

## Scaling laws (notebook `scaling_laws`)

O notebook reproduz resultados do artigo Chinchilla (sem bater os números exatamente), e é um guia aproximado para escolher modelos **compute-optimal**.

- **Parâmetros e FLOPs** dos modelos, conferidos contra a tabela do artigo (em particular, o GPT-2 pequeno com 124M).
- **Abordagem 3 (ajuste paramétrico)**: modela a perda final como função do tamanho do modelo $N$ e dos dados $D$:

$$
L(N, D) = \frac{A}{N^{\alpha}} + \frac{B}{D^{\beta}} + E
$$

  com $A = 406{,}4$, $B = 410{,}7$, $\alpha = 0{,}34$, $\beta = 0{,}28$ e $E = 1{,}69$, que se interpreta como a **entropia da linguagem natural**, o piso para um modelo infinito com dados infinitos.
- **O problema do orçamento**: dado um orçamento de FLOPs $C$, achar $(N, D)$ que minimiza $L$ sob $C = 6ND$. Varia-se $N$ (de 10M a 100B), calcula-se $D = C / 6N$ e avalia-se $L$: à esquerda do ótimo estão modelos pequenos demais treinados por tempo demais; à direita, modelos grandes demais treinados por pouco tempo. O notebook encontra 316M de parâmetros e 11,65 B de tokens para um orçamento de $2{,}21 \times 10^{19}$ FLOPs, enquanto o artigo diz 400M e 9,2 B (uma discrepância que o autor deixa registrada).
- **Abordagem 2 (a favorita do autor)**: fixa-se o orçamento de FLOPs, treinam-se vários pares modelo/dados, mede-se a perda, ajusta-se uma **parábola** e pega-se o mínimo. É uma medição direta. Depois, uma regressão em escala log-log dos pares (parâmetros, tokens ótimos) permite interpolar quantos tokens treinar para qualquer tamanho de modelo (por exemplo, para 124M).

!!! tip "A mesma metodologia no nanochat"
    O [nanochat](nanochat.md) aplica exatamente a abordagem 2 em suas miniséries e obtém uma razão tokens/parâmetros bem diferente da do Chinchilla.

## Referências de leitura que o repositório assume

- Artigo do GPT-2 (*Language Models are Unsupervised Multitask Learners*) para arquitetura e tokenização; ver [Tokenização e BPE](tokenizacao-bpe.md).
- *Attention Is All You Need* (Vaswani et al.) para a atenção e a estrutura do Transformer.
- Artigo Chinchilla (Hoffmann et al.) para scaling laws.
- Artigo PaLM para a fórmula de FLOPs usada em MFU.
