# PROFUNDIDADE COM UMA FOTO SÓ

Com duas fotos, a [paralaxe](geometria.md#paralaxe-o-que-duas-fotos-revelam) dá a distância. Com uma, a geometria diz que é impossível. Mesmo assim, uma pessoa olha uma foto e sabe quem está na frente. Esta página mostra de onde vem essa informação, e até onde dá para confiar nela.

## Por que é impossível, em teoria

Um objeto duas vezes maior e duas vezes mais longe ocupa exatamente os mesmos pixels:

$$
\text{altura na imagem} = f\,\frac{H}{Z} = f\,\frac{2H}{2Z}
$$

![À esquerda, uma pessoa de 1,70 m a 5 m e uma estátua de 3,40 m a 10 m aparecem iguais na foto. À direita, converter a saída do modelo em metros só funciona corrigindo escala e deslocamento](imagens/profundidade-ambigua.webp)

*À esquerda, a ambiguidade. O gráfico da direita é explicado mais abaixo.*

A distância focal $f$ traz outra dúvida: o zoom também aumenta o objeto. Com $f = 500$, uma pessoa de 1,70 m a 5 m ocupa 170 pixels. Com $f = 1000$, ela ocupa os mesmos 170 pixels a 10 m.

## As pistas

O que resolve é conhecer o mundo. Portas têm uns 2 m, carros ficam no chão, o que tampa está na frente. As principais pistas são:

- **tamanho conhecido** dos objetos;
- **posição vertical**: no chão, o que está mais longe aparece mais perto do horizonte;
- **oclusão**, perspectiva, sombra e textura, que fica mais miúda ao longe.

A da posição vertical vira uma conta. Com a câmera nivelada a uma altura $h$ do chão, e $v_0$ a linha do horizonte:

$$
Z = \frac{f\,h}{v - v_0}
$$

!!! example "Onde o pé toca o chão"
    Câmera a 1,5 m, $f = 500$, horizonte na linha 192.

    - Pé na linha 342: $Z = 750 / 150 = 5$ m.
    - Pé na linha 242: $Z = 750 / 50 = 15$ m.

    Agora a câmera inclina só 2° para cima. O chão desce uns 17 pixels na imagem, e quem não perceber a inclinação calcula 11 m em vez de 15.

As redes usam as mesmas pistas? Um estudo de 2019 abriu uma delas, treinada em cenas de rua, e mudou uma pista por vez. Mexendo só no **tamanho** aparente dos carros, a distância estimada não mudou. Mexendo só na **posição vertical**, mudou quase como o esperado. Ela tinha aprendido um atalho que vale para uma câmera fixa no carro, e só compensava em parte a inclinação. É um lembrete útil: a rede aprende a pista que funciona **nos dados dela**.

## Relativa ou métrica

| | Relativa | Métrica |
|---|---|---|
| Diz | quem está na frente de quem | quantos metros |
| Serve para | desfoque de fundo, efeitos, ordem das camadas | medir, robô, realidade aumentada |
| Precisa saber da câmera | não | sim, ou estimar |
| Confiabilidade fora do treino | boa | bem menor |

## A ideia que destravou: perdoar escala e deslocamento

Os conjuntos de dados não falam a mesma língua. Laser dá metros, vídeo reconstruído dá uma escala qualquer, e filme 3D nem isso. Durante anos, cada modelo treinou em um só tipo e falhou nos outros.

O **MiDaS** (Ranftl et al., 2019) resolveu mudando a cobrança. Antes de medir o erro, ele procura a escala $s$ e o deslocamento $t$ que melhor encaixam a previsão no gabarito, e só cobra o que sobrou:

$$
L = \min_{s,\,t}\ \frac{1}{n} \sum_i \big( s\,\hat{d}_i + t - d_i \big)^2
$$

Aqui $d$ não é a distância, e sim o **inverso** dela ($1/Z$). Assim o céu, que está "no infinito", vira zero em vez de estourar a conta.

Com isso, todos os dados podem ser misturados. O preço é que a saída perde a unidade.

!!! example "Da saída relativa para metros"
    O modelo devolve estes valores para quatro pontos. São inventados, para a conta ficar redonda.

    | Ponto | Saída | Distância real |
    |---|---|---|
    | 1 | 120 | 1 m |
    | 2 | 70 | ? |
    | 3 | 45 | 4 m |
    | 4 | 30 | ? |

    Com **duas** distâncias conhecidas, acham-se $s$ e $t$:

    $$
    s = \frac{1/1 - 1/4}{120 - 45} = 0{,}01 \qquad t = 1 - 0{,}01 \cdot 120 = -0{,}2
    $$

    Ponto 2: $1/(0{,}7 - 0{,}2) = 2$ m. Ponto 4: $1/(0{,}3 - 0{,}2) = 10$ m.

    Quem usa **uma** referência e só multiplica erra feio: o ponto 4 sai com 4 m em vez de 10. É a linha laranja da figura.

    E o que está longe é frágil. Se a saída do ponto 4 oscilar de 30 para 28 ou 32, a distância vai de 10 para 12,5 ou 8,3 m.

## Depth Anything: o professor que estudou em mundo sintético

O **Depth Anything V2** (2024) partiu de um incômodo: os gabaritos reais são ruins. Sensor erra em vidro, laser é esparso, e o contorno sai borrado. A receita foi:

1. treinar um **professor** grande só com imagens sintéticas, em que a profundidade é perfeita;
2. usar o professor para rotular 62 milhões de fotos reais;
3. treinar **alunos** menores só com esses rótulos.

O passo 1 dá precisão, e o passo 2 traz a variedade do mundo real. A base é o [DINOv2](modelos-que-enxergam.md), e o menor modelo tem 25 milhões de parâmetros. Em objetos transparentes, a nota foi de 53,5% na versão anterior para 83,6%.

O **Depth Anything 3** (fim de 2025) mantém o professor e estende o modelo a várias fotos: recebe uma, duas ou muitas, e devolve profundidade e câmeras consistentes entre si. Fica no meio do caminho entre esta página e o [VGGT](modelos-que-enxergam.md).

## Chegar aos metros

Para dar metros, o modelo precisa lidar com o zoom. O truque comum é treinar como se todas as fotos viessem de uma **mesma câmera imaginária**, com distância focal $f_c$, e converter no fim:

$$
Z = Z_c \cdot \frac{f}{f_c}
$$

Se a rede responde 3 m para uma câmera de $f_c = 300$ e a sua tem $f = 600$, a distância é 6 m. Errar o $f$ em 20% erra todas as distâncias em 20%.

O **Depth Pro** (Apple, 2024) estima também a distância focal, para quando a foto não traz esse dado.

### Quanto se pode confiar

Pouco, se o que importa é o número:

- Um estudo de novembro de 2026 testou 11 modelos métricos em cenas comuns. O melhor, mesmo sabendo os dados da câmera, ainda **falhou em 7,7% das imagens**.
- Em quase 80% das falhas, o **formato** da cena estava certo e só a **escala** estava errada. Acertando a escala, 98% deixavam de ser falhas.
- As piores cenas são as sem referência de tamanho: mesa vazia, parede lisa.

A saída prática é a do exemplo acima: ter na cena algo de tamanho ou distância conhecida.

!!! tip "Se dá para pôr uma segunda câmera, ponha"
    Em um teste de outubro de 2026, em ambientes internos, a visão estéreo errou cerca de **0,7%** na distância. Os melhores modelos de uma foto só erraram cerca de **12%**. O autor trabalha em uma empresa de estéreo, e avisa isso no artigo, mas a diferença combina com a teoria: com duas câmeras se mede, com uma se estima.

## Onde falha

- **Foto de foto.** Um pôster, uma TV ou um espelho recebem a profundidade do que mostram, e não da superfície.
- **Vídeo.** Rodando quadro a quadro, a escala muda um pouco de um para o outro e a cena "respira".
- **Contornos.** Na borda entre um objeto e o fundo, aparecem pontos flutuando no meio do caminho. Fica evidente ao virar nuvem de pontos.
- **Imagem girada.** O modelo espera o chão embaixo.

## Como se mede

| Medida | O que é |
|---|---|
| **AbsRel** | erro médio dividido pela distância real. 0,10 quer dizer errar 10% |
| $\delta_1$ | fração dos pixels em que previsto e real diferem por um fator menor que 1,25 |

Antes de comparar números, veja se houve **alinhamento**. Muitos artigos ajustam escala e deslocamento por imagem usando o gabarito, coisa que na prática você não tem. Um modelo pode ter $\delta_1$ de 97% assim e errar todos os metros.

## Fontes

- Eigen et al., [*Depth Map Prediction from a Single Image*](https://arxiv.org/abs/1406.2283) (2014), o primeiro com rede profunda.
- Ranftl et al., [MiDaS](https://arxiv.org/abs/1907.01341) (2019).
- van Dijk e de Croon, [*How Do Neural Networks See Depth in Single Images?*](https://arxiv.org/abs/1905.07005) (2019).
- Yang et al., [Depth Anything V2](https://arxiv.org/abs/2406.09414) (2024), e Lin et al., [Depth Anything 3](https://arxiv.org/abs/2511.10647) (2025).
- Bochkovskii et al., [Depth Pro](https://arxiv.org/abs/2410.02073) (2024).
- [*What the Averages Hide*](https://arxiv.org/abs/2611.20518) (2026), sobre as falhas de escala.
- [*Which Depth Estimator for Jetson AGX Orin?*](https://arxiv.org/abs/2610.27199) (2026), a comparação com estéreo.
