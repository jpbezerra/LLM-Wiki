# EVENTOS COMO LINGUAGEM: CONCEITO E ARQUITETURA

O jeito tradicional de prever calote, fraude ou churn é resumir o histórico em colunas ("gasto médio em 90 dias", "número de atrasos") e treinar um [modelo de boosting](../../faculdade/periodo-5/aprendizagem-de-maquina-e-ciencia-de-dados/modelos-supervisionados.md). Funciona bem, mas cada coluna é uma decisão que alguém tomou antes, e a ordem dos acontecimentos se perde.

Um modelo de fundação para eventos lê a **sequência crua** e aprende sozinho o que importa. As decisões abaixo são as que mais mudam o resultado.

## 1. Como o evento vira token

Um evento mistura categoria, número, texto e data. Tratar tudo como texto é ruim: os campos ocupam espaço demais, e um valor como 14,99 vira pedaços que perdem a noção de grandeza.

| Parte do evento | Solução comum | Por quê |
|---|---|---|
| Tipo, canal, direção | um token próprio | poucas opções, repetidas sempre |
| Valor | **faixa** (por exemplo, percentil) | preserva a ordem de grandeza |
| Descrição, loja | subpalavras, como em [BPE](../llm-do-zero/tokenizacao-bpe.md) | texto aberto, com nomes raros |
| Data | tempo decorrido até a previsão ou até o último evento | "há 12 dias" generaliza; "3 de março" não |

!!! example "Um evento hipotético"
    `[cartão] [saída] [faixa 50–100] padaria do zé [há 12 dias]`

![Um registro de pagamento separado em data, campos e valores, cada um com seu token](imagens/pragma-tokenizacao.webp)

*Um pagamento virando tokens. O valor 14,99 vira a faixa `perc_24`, a descrição é quebrada em pedaços e a data vira tempo decorrido mais hora, dia da semana e dia do mês. Fonte: [PRAGMA](https://arxiv.org/abs/2604.08649), Revolut, 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), recortada.*

**Cota por fonte.** Quem faz 20 transferências por dia enche o contexto e expulsa o empréstimo do ano passado, que é raro e importante. Dar um limite de tokens a cada fonte resolve isso.

![Seleção de eventos de birô, empréstimo e débito, codificados e juntados numa sequência só](imagens/nubank-eventos-em-tokens.webp)

*A cota na prática: 22 compras no débito ficam de fora, e o atraso no birô e o refinanciamento entram. No final, o que se repete entre eventos vizinhos é escrito uma vez só. Fonte: [NuFormer 2.0](https://arxiv.org/abs/2612.30145), Nubank, 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), recortada.*

## 2. Para que lado o modelo lê

| | Decoder (estilo GPT) | Encoder (estilo BERT) |
|---|---|---|
| Treino | prevê o próximo token | adivinha tokens escondidos |
| Enxerga | só o passado | os dois lados |
| Quem usa | Nubank, Visa | Revolut |

Não há vencedor claro: não encontrei comparação dos dois nos mesmos dados entre esses casos.

Histórico longo é caro com atenção comum. O Nubank usa um híbrido de [Gated DeltaNet](../llm-do-zero/atencao-linear-gated-deltanet.md) com atenção.

## 3. Uma tarefa ou várias

- **Um modelo por tarefa:** simples, mas são muitos sistemas para manter.
- **Base comum com ajuste pequeno:** a base fica quase congelada, e cada tarefa treina uma fração dos pesos (LoRA).
- **Prompt de tarefa:** um modelo só, e um token aprendido diz o que prever e em que prazo.

Para prever **valores** com a mesma saída que prevê classes, o NuFormer 2.0 escreve o número como sinal mais sete dígitos. Os oito saem ao mesmo tempo, e a resposta é a média ponderada pelas probabilidades de cada dígito.

## 4. A fusão com os dados de tabela

Muita informação importante já está em tabela (renda, nota de crédito). Há três formas de juntar com a sequência:

| Fusão | O que é treinado | Vantagem | Limite |
|---|---|---|---|
| **Precoce** (*early*) | só o boosting, sobre embeddings pré-treinados | a mais simples | embedding genérico |
| **Tardia** (*late*) | ajusta o Transformer na tarefa, congela, e treina a parte final | barata de refazer | a sequência não aprende junto com a tabela |
| **Conjunta** (*joint*) | sequência e parte final juntas | aprende a interação entre as duas | cara; não serve com árvores, que não passam gradiente |

![Fusão conjunta e fusão tardia lado a lado](imagens/fusao-conjunta-e-tardia.webp)

*As duas são quase iguais. A diferença está no quadro de cima: na conjunta, o Transformer ainda é ajustado (por adaptadores LoRA, no caso do Nubank); na tardia, ele está congelado e o embedding fica guardado. Fonte: [NuFormer 2.0](https://arxiv.org/abs/2612.30145), Nubank, 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), recortada.*

!!! tip "O melhor dos dois"
    No NuFormer 2.0, o Nubank pegou embeddings de um modelo já treinado de forma conjunta, guardou e treinou só a parte final. Passou de 97 horas em 64 GPUs para 5 horas em uma GPU pequena, sem queda de AUC no teste. A conta não inclui gerar os embeddings (cerca de 15 horas em 48 GPUs), então compensa quando eles são reaproveitados.

## 5. Do grande para o pequeno

O modelo grande é caro para rodar em milhões de clientes todo dia. A saída usual é a **destilação**: um modelo pequeno aprende a imitar as probabilidades do grande. No Nubank, o que roda no cartão tem 134 milhões de parâmetros e imita um de 508 milhões.

## Isso ganha do boosting?

**Sozinho, nem sempre. Combinado, costuma ajudar.** Um estudo de 2026 (Relvas e Bernardo) comparou 27 métodos contra LightGBM em quatro bases:

- Embeddings congelados raramente melhoraram a base.
- A rede ajustada, sozinha, ganhou em 9 de 21 situações.
- **Rede e boosting combinados** ganharam em 19 de 21, com ganho mediano de 1,8 ponto de AUC.
- O ganho diminui quando há mais rótulos e tabelas ricas.

As redes desse estudo eram pequenas (0,4 milhão de parâmetros), então ele não mede o que acontece na escala de um Nubank.

## Quando não usar

- **Pouco histórico por pessoa**: não há sequência para aprender.
- **O sinal está nas ligações entre pessoas**, como em lavagem de dinheiro. Um modelo que lê cada cliente isolado não enxerga a rede.
- **É preciso explicar cada decisão.** Colunas têm significado; um embedding, não.
- **O boosting atual já resolve** e ninguém vai manter o sistema novo.

!!! note "Para levar"
    1. A tokenização é parte do modelo, não um detalhe de preparação.
    2. A sequência complementa a tabela em vez de substituir.
    3. Antes de treinar algo grande, meça contra um boosting bem feito.

## Fontes

- Braithwaite et al., 2025. [Your Spending Needs Attention (NuFormer 1.0)](https://arxiv.org/abs/2507.23267)
- Nubank, 2026. [NuFormer 2.0](https://arxiv.org/abs/2612.30145)
- Ostroukhov et al., 2026. [PRAGMA: Revolut Foundation Model](https://arxiv.org/abs/2604.08649)
- Relvas e Bernardo, 2026. [How Much Do Foundation Models Add to Gradient Boosting on Financial Event Sequences?](https://arxiv.org/abs/2611.18914) (lido só o resumo)
