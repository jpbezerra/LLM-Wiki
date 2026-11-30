# MICROGPT: UM GPT EM ~200 LINHAS

O microgpt é um único arquivo de cerca de 200 linhas de Python puro, sem dependências, que treina e executa um modelo de linguagem do tipo GPT. A tese do autor é que esse arquivo contém o **algoritmo completo**, e que tudo o que existe num sistema de produção é engenharia de eficiência. Ele é a síntese do [micrograd](micrograd-autograd.md), do [makemore](makemore.md) e do [nanoGPT](transformer-gpt-nanogpt.md).

## Peças do arquivo

| Peça | Escolha |
|---|---|
| Dados | ~32 mil nomes, um por linha; cada nome é um "documento" |
| Tokenizador | caracteres; 26 letras + um token BOS que marca início e fim de documento (vocabulário de 27) |
| Autograd | a classe `Value` com soma, multiplicação, potência, log, exp e ReLU; `backward()` ordena topologicamente e aplica a regra da cadeia |
| Parâmetros | tabelas de embedding, projeções de atenção, pesos do MLP e cabeça de saída, iniciados com gaussiana de desvio 0,08 |
| Hiperparâmetros | embedding 16, 4 cabeças (dimensão 4 por cabeça), 1 camada, contexto 16: **4.192 parâmetros** |
| Funções auxiliares | `linear` (um produto escalar por linha de saída), `softmax` (subtraindo o máximo por estabilidade), `rmsnorm` |

Exemplo: o nome "emma" vira `BOS, e, m, m, a, BOS`. Os ids não têm significado além de serem símbolos distintos.

## Arquitetura

É um GPT-2 com três simplificações: **RMSNorm** no lugar de LayerNorm, **sem vieses** e **ReLU** no lugar de GELU. Para cada token e posição:

1. soma o embedding do token com o da posição e normaliza;
2. **bloco de atenção**: normaliza, projeta em consulta, chave e valor; anexa chaves e valores ao **cache KV** de todas as posições anteriores; cada cabeça calcula produtos escalares escalados entre sua consulta e as chaves em cache, aplica softmax e faz a média ponderada dos valores; concatena as cabeças, projeta e soma ao fluxo residual;
3. **bloco MLP**: normaliza, expande para 4× a largura, aplica ReLU, projeta de volta e soma ao fluxo residual;
4. uma camada linear final produz 27 logits, um por token do vocabulário.

!!! note "Comunicação e computação"
    A atenção é o **único** lugar em que uma posição reúne informação de posições anteriores (comunicação); o MLP é onde cada posição processa o que reuniu (computação). O modelo alterna os dois sobre o fluxo residual.

!!! tip "O cache KV aqui é diferente"
    Como o microgpt processa um token por vez, o cache é explícito, e **durante o treino** as chaves e valores em cache continuam sendo nós vivos do grafo de computação, então o gradiente flui através deles. Sistemas reais escondem isso em operações matriciais em lote.

## Treino

1.000 passos. Em cada um: escolhe um documento, tokeniza com BOS, percorre as posições prevendo o próximo token e calcula a perda como o **log-verossimilhança negativa** média (entropia cruzada), chama `backward()` e atualiza com **Adam**: taxa 0,01, $\beta_1 = 0{,}85$, $\beta_2 = 0{,}99$, $\epsilon = 10^{-8}$, correção de viés, taxa decaindo linearmente até zero, gradientes zerados após cada atualização.

A perda inicial é cerca de 3,3, que é $\ln 27$, o valor de um chute uniforme sobre 27 tokens. Ao fim dos 1.000 passos cai para cerca de 2,37. O script leva em torno de um minuto num laptop.

## Inferência

Parâmetros congelados: começa com BOS, calcula os 27 logits, **divide por uma temperatura** (0,5 no exemplo), aplica softmax, sorteia um token, o realimenta, e para ao sortear BOS ou ao atingir 16 tokens. Temperatura perto de 1 segue a distribuição aprendida; mais baixa fica conservadora; tendendo a zero vira decodificação gulosa; mais alta dá variedade com menos coerência.

## Trilha para reconstruir

O autor sugere montar em estágios: tabela de contagem de bigramas, depois MLP com gradientes manuais, depois autograd, depois embeddings de posição e atenção de uma cabeça, depois múltiplas cabeças e camadas, e por fim o Adam. É a mesma sequência que esta seção percorre.

## O que muda em produção (o algoritmo continua o mesmo)

| Aspecto | microgpt | Sistemas reais |
|---|---|---|
| Dados | 32 mil nomes | trilhões de tokens de web, livros e código, deduplicados, filtrados e misturados |
| Tokenizador | caracteres | subpalavras (BPE), vocabulário na casa de 100 mil |
| Computação | escalares em Python | tensores em GPU/TPU, kernels fundidos (FlashAttention) |
| Arquitetura | 4 mil parâmetros, 1 camada | centenas de bilhões de parâmetros, larguras acima de 10 mil, 100+ camadas; RoPE, atenção por grupos de consulta, ativações com porta, mistura de especialistas |
| Treino | um documento por passo | lotes enormes, acúmulo de gradiente, precisão mista, ajuste guiado por scaling laws, milhares de GPUs por meses |
| Otimização | Adam simples | schedules, weight decay, warmup, precisão reduzida |
| Pós-treino | nenhum | SFT em conversas curadas, depois RL sobre respostas do próprio modelo avaliadas por humanos ou outros modelos |
| Inferência | um token por vez | lotes de requisições, KV cache paginado, decodificação especulativa, quantização (int8/int4) |

## Lições do FAQ do autor

- O modelo é uma função que mapeia tokens a uma distribuição sobre o próximo token; se isso é "entender" é uma questão filosófica, mas o mecanismo está inteiro no script.
- Ele aprende **regularidades estatísticas**, não regras explícitas (para nomes, padrões de consoantes comuns e a raridade de três consoantes seguidas).
- "Alucinação" é uma amostra plausível que não é real: o modelo só tem noção de plausibilidade estatística, não de verdade.
- Melhorar é treinar mais, aumentar o modelo ou trocar os dados (trocar nomes por cidades ou poemas produz texto nesse estilo).
- O ChatGPT usa o mesmo laço prever-amostrar-repetir, em escala enorme e ajustado no pós-treino para conversar.
