# ATENÇÃO LINEAR E GATED DELTANET

A atenção do [Transformer](transformer-gpt-nanogpt.md) relê todo o passado a cada token. A atenção linear troca essa releitura por uma **memória de tamanho fixo** que vai sendo atualizada. A ideia é de 2020, mas só ficou competitiva quando o modelo aprendeu a **corrigir** e a **esquecer** o que anotou. O Gated DeltaNet (GDN) junta as duas coisas, e hoje é a camada mais numerosa de modelos como o Qwen3-Next e o Qwen3.5.

Esta página segue a linha inteira: atenção linear → DeltaNet → GDN → KDA → GDN-2 → Stable GDN-2.

## O problema

Com $T$ tokens de contexto, a atenção normal tem dois custos que crescem:

- **Computação**: cada token é comparado com todos os anteriores, então o custo é $O(T^2)$. Contexto 16 vezes maior significa 256 vezes mais comparações.
- **Memória na geração**: as chaves e os valores de todo o passado ficam guardados (o *KV cache*), e ele cresce com $T$.

## Atenção linear: a memória fixa

A atenção é uma soma ponderada $o_t = \sum_i \text{softmax}(k_i^\top q_t)\, v_i$. Sem o softmax, dá para mudar a ordem da conta:

$$
o_t = \sum_{i \le t} v_i\,(k_i^\top q_t) = \Big(\sum_{i \le t} v_i k_i^\top\Big)\, q_t = S_t\, q_t
$$

O passado inteiro cabe na matriz $S_t$, de tamanho $d_v \times d_k$, que se atualiza a cada token:

$$
S_t = S_{t-1} + v_t k_t^\top
$$

Pense em $S$ como um caderno: $k$ é o assunto, $v$ é a anotação e $q$ é a pergunta. O caderno tem sempre o mesmo número de páginas, por mais longo que seja o texto. Por isso o custo total é $O(T)$ e a memória é constante. Essa é a leitura de *Transformers are RNNs* (Katharopoulos et al., 2020): sem o softmax, um Transformer vira uma rede recorrente.

!!! warning "O preço"
    O caderno só soma. Nada é corrigido e nada é apagado. Quando há mais associações do que a dimensão comporta, elas se misturam e a leitura sai borrada (Schlag et al., 2021).

## A regra delta: corrigir em vez de somar

O **DeltaNet** (Schlag et al., 2021) usa a regra de correção de erro de Widrow e Hoff (1960). Antes de escrever, o modelo lê o que já está anotado naquela chave e corrige só a diferença:

$$
S_t = S_{t-1} + \beta_t\,(v_t - S_{t-1}k_t)\,k_t^\top
$$

- $S_{t-1}k_t$ é o que o caderno diz hoje sobre $k_t$.
- $v_t - S_{t-1}k_t$ é o erro (o "delta").
- $\beta_t \in (0,1)$ é a força da correção, calculada a partir do próprio token.

Isso é um passo de gradiente descendente sobre $\tfrac12\lVert S k_t - v_t\rVert^2$, com taxa de aprendizado $\beta_t$. Ou seja: **a camada treina uma pequena memória enquanto lê o texto**.

O que segurava a ideia era a velocidade, porque cada passo depende do anterior. Yang et al. (2024) mostraram como calcular a recorrência em blocos, com multiplicações de matrizes (a representação WY de produtos de Householder). Foi isso que permitiu treinar em escala.

## Gated DeltaNet: corrigir e esquecer

O DeltaNet corrige uma chave por vez, mas não tem como limpar o caderno quando o assunto muda. O Mamba-2 tem o oposto: um fator que apaga tudo por igual, sem mirar em nada. O **GDN** (Yang, Kautz e Hatamizadeh, ICLR 2025) junta os dois:

$$
S_t = \alpha_t S_{t-1} + \beta_t\,(v_t - \alpha_t S_{t-1}k_t)\,k_t^\top
$$

O artigo escreve a mesma conta já expandida:

$$
S_t = S_{t-1}\,\alpha_t\,(I - \beta_t k_t k_t^\top) + \beta_t v_t k_t^\top
$$

| Portão | Pergunta que responde | Extremos |
|---|---|---|
| $\alpha_t$ | quanto do caderno inteiro eu mantenho? | 0 limpa tudo; 1 vira DeltaNet puro |
| $\beta_t$ | com que força corrijo esta chave? | 0 não escreve; 1 substitui |

As chaves são normalizadas ($\lVert k_t \rVert = 1$), o que mantém a atualização estável.

!!! warning "Detalhe fácil de errar"
    O erro é medido contra o caderno **já decaído**, $\alpha_t S_{t-1}k_t$, e não contra $S_{t-1}k_t$. Com $\alpha = 0{,}9$, $\beta = 1$, valor antigo 2 e novo 5, a versão certa dá exatamente 5. Esquecendo o $\alpha$ dentro do parêntese, dá 4,8.

!!! example "O limite do cartão mudou de 2 para 5 mil"
    Mesma chave ("limite"), primeiro com valor 2, depois 5. O que cada regra responde:

    | Regra | Conta | Resposta |
    |---|---|---|
    | Só soma | $2 + 5$ | 7 |
    | Soma com decaimento ($\alpha = 0{,}9$) | $0{,}9 \cdot 2 + 5$ | 6,8 |
    | Delta ($\beta = 1$) | $2 + (5 - 2)$ | **5** |
    | GDN ($\alpha = 0{,}9$, $\beta = 1$) | $1{,}8 + (5 - 1{,}8)$ | **5** |

### O que o artigo mediu

Modelos de 1,3B treinados em 100B de tokens, buscando uma informação escondida no texto (acerto em %):

| Modelo | Número, texto real, 4 mil tokens | Número, texto real, 8 mil | Senha simples, 8 mil |
|---|---|---|---|
| DeltaNet (só corrige) | 18,6 | 14,4 | **98,8** |
| Mamba-2 (só esquece) | 56,2 | 17,0 | 30,4 |
| Gated DeltaNet | **92,2** | **29,6** | 91,8 |

A leitura: esquecer ajuda quando há muito texto irrelevante e atrapalha quando basta guardar uma coisa só. O GDN fica bem nos dois casos, mas mesmo ele cai para 29,6% com 8 mil tokens. **Memória fixa tem limite.**

!!! example "Experimento próprio: onde a memória satura"
    Simulação em NumPy com chaves aleatórias de dimensão 64, cada uma regravada 3 vezes, medindo se a leitura recupera o último valor (média de 20 sementes):

    | Associações | Só soma | Delta | GDN com $\alpha$ fixo em 0,99 |
    |---|---|---|---|
    | 32 | 95,6% | 99,5% | 99,2% |
    | 64 | 81,2% | 89,5% | 80,5% |
    | 128 | 52,6% | 52,7% | 42,1% |

    Perto da dimensão (64) a regra delta ajuda. Muito acima dela, nenhuma regra salva. E um esquecimento fixo **piora** o resultado aqui, porque não há nada irrelevante para limpar: a vantagem do GDN depende de o modelo aprender quando esquecer.

## Por que manter um pouco de atenção

Os modelos grandes usam GDN na maior parte das camadas e atenção completa em algumas. O padrão comum é **3 para 1**. A memória fixa carrega o resumo e a atenção busca o detalhe exato.

![Três modelos com blocos de GDN intercalados com atenção](imagens/nuformer-blocos-gdn-atencao.webp)

*O padrão em três modelos reais do Nubank: três blocos de GDN para um de atenção, repetidos 7 e 6 vezes. O Mini, com 6 camadas, fica com uma atenção só. Fonte: [NuFormer 2.0](https://arxiv.org/abs/2612.30145), Nubank, 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), recortada.*

O Kimi Linear testou a proporção (perplexidade de validação, menor é melhor):

| Linear : atenção | 0:1 | 1:1 | **3:1** | 7:1 | 15:1 |
|---|---|---|---|---|---|
| Perplexidade | 5,77 | 5,66 | **5,65** | 5,70 | 5,82 |

A diferença para 1:1 é mínima. O 3:1 ganha porque entrega a mesma qualidade com menos custo.

## A linha do tempo

| Ano | Modelo | O que mudou na atualização |
|---|---|---|
| 1960 | Widrow e Hoff | a regra delta, fora de redes profundas |
| 2020 | Atenção linear | $S + v k^\top$ |
| 2021 | DeltaNet | corrige o erro, com força $\beta$ |
| 2024 | DeltaNet paralelo | mesma regra, treino eficiente em GPU |
| 2024 | Gated DeltaNet | acrescenta o esquecimento $\alpha$, um número por cabeça |
| 2025 | KDA (Kimi Linear) | $\alpha$ vira vetor: cada canal esquece no seu ritmo |
| 2026 | GDN-2 | $\beta$ se divide em dois vetores: apagar e escrever |
| 2026 | Stable GDN-2 | apagamento simétrico, para o estado não explodir |

### KDA

A **Kimi Delta Attention** troca o $\alpha$ único por um valor por canal. Num modelo de 48B (3B ativos), o Kimi Linear superou a atenção completa na média dos testes de contexto longo (54,5 contra 52,2) e foi cerca de 6 vezes mais rápido ao gerar com 1 milhão de tokens. O híbrido com GDN comum ficou em 51,2, **abaixo** da atenção completa nesses testes.

### GDN-2

No GDN e no KDA, o mesmo $\beta$ decide quanto apagar e quanto escrever. O **GDN-2** separa as duas decisões, com um portão de apagar $b_t$ (por canal da chave) e um de escrever $w_t$ (por canal do valor). Na orientação desta página:

$$
S_t = S_{t-1} D_t\,\big(I - (b_t \odot k_t)\,k_t^\top\big) + (w_t \odot v_t)\,k_t^\top
$$

em que $D_t = \text{diag}(\alpha_t)$. Com $b_t$ e $w_t$ iguais ao mesmo número, volta a ser o KDA. Nos modelos de 1,3B, foi o melhor na média dos testes, e a ablação mostra que a maior parte do ganho vem do portão de **apagar**.

Nem todo caso melhora: ao buscar um código longo com 4 mil tokens, o GDN comum acertou 60,6% e o GDN-2, 31,8%.

### Stable GDN-2: o preço da flexibilidade

Seis meses depois, outro grupo mostrou que o GDN-2 pode **explodir** em contexto longo. Com 64 mil tokens, 3 de 8 pré-treinos terminaram em `NaN`.

A causa é geométrica. No GDN, o modelo lê e modifica na mesma direção ($k_t$). No GDN-2, ele lê em $b_t \odot k_t$ e modifica em $k_t$. Com direções diferentes, "apagar" pode **aumentar** o estado.

!!! example "Um apagador que amplifica"
    Com $k = (1,1)/\sqrt2$ e $b = (1, 0)$, o operador de apagar é

    $$
    A = I - (b \odot k)\,k^\top = \begin{pmatrix} 0{,}5 & -0{,}5 \\ 0 & 1 \end{pmatrix}
    $$

    Os autovalores são 0,5 e 1, o que parece seguro. Mas a norma é **1,144**: existe uma direção em que o vetor cresce 14% em um passo. Repetido por milhares de tokens em direções alinhadas, isso vira crescimento exponencial. Autovalor menor ou igual a 1 só garante estabilidade quando a matriz é bem-comportada (normal), e esta não é.

A correção usa $u_t = \sqrt{b_t} \odot k_t$ nos dois lados, o que torna o apagador simétrico e impede a amplificação. Um termo extra devolve parte da escrita perdida. O ganho foi claro no modelo só recorrente (média do RULER em 128 mil tokens: de 4,8 para 11,6). No híbrido foi pequeno (de 8,6 para 8,8), e outros métodos de estabilização ficaram na frente.

## Vale a pena quando

| Situação | O que esperar |
|---|---|
| Contexto curto (até ~8 mil tokens) | pouco ou nenhum ganho de velocidade; a atenção é muito otimizada nas GPUs |
| Contexto longo | é onde compensa, e o ganho cresce com o tamanho |
| Geração longa | a memória quase não cresce, pois só as poucas camadas de atenção guardam cache |
| Recuperar detalhe exato de longe | ponto fraco: precisa das camadas de atenção |

No NuFormer 2.0, do Nubank, o híbrido 3:1 foi 13% mais lento que a atenção pura com 4 mil tokens e 13% mais rápido com 16 mil.

A recorrência também resiste bem à quantização. Um estudo levou o Qwen3.8-27B inteiro a 4 bits, com GDN incluído, sem perda relevante. O motivo é a própria regra delta: cada escrita corrige a chave atual, então o erro antigo é apagado em vez de se acumular.

## Ressalvas

- O GDN e o GDN-2 vêm em boa parte do mesmo grupo (NVIDIA), e o KDA, da empresa que o usa. São comparações feitas por quem propõe o método.
- O estudo do Stable GDN-2 usa uma semente na comparação principal, e as notas em 128 mil tokens são baixas para todos os métodos.
- Os três últimos artigos são recentes. A versão "certa" do GDN-2 ainda está em disputa.

!!! tip "Para levar"
    1. Tirar o softmax transforma a atenção numa memória fixa que se atualiza.
    2. Corrigir ($\beta$) e esquecer ($\alpha$) são habilidades diferentes, e o GDN precisa das duas.
    3. Memória fixa satura. Por isso os modelos grandes mantêm uma camada de atenção a cada quatro.

## Fontes

- Katharopoulos et al., 2020. [Transformers are RNNs](https://arxiv.org/abs/2006.16236)
- Schlag, Irie e Schmidhuber, 2021. [Linear Transformers Are Secretly Fast Weight Programmers](https://arxiv.org/abs/2102.11174)
- Yang et al., 2024. [Parallelizing Linear Transformers with the Delta Rule](https://arxiv.org/abs/2406.06484)
- Yang, Kautz e Hatamizadeh, ICLR 2025. [Gated Delta Networks](https://arxiv.org/abs/2412.06464)
- Kimi Team, 2025. [Kimi Linear](https://arxiv.org/abs/2510.26692)
- Hatamizadeh et al., 2026. [Gated DeltaNet-2](https://arxiv.org/abs/2605.22791)
- Zhang et al., 2026. [Stable Gated DeltaNet-2](https://arxiv.org/abs/2611.34051)
- [Why Gated DeltaNet Survives 4-Bit Quantization](https://arxiv.org/abs/2609.04098), 2026
- Nubank, 2026. [NuFormer 2.0](https://arxiv.org/abs/2612.30145)
- Sebastian Raschka. [Hybrid Attention](https://sebastianraschka.com/llm-architecture-gallery/hybrid-attention/) (quais modelos usam o padrão 3:1)
