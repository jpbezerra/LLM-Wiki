# MODELOS DE DIFUSÃO

Estragar uma imagem com ruído é fácil. Um modelo de difusão aprende o caminho contrário: dada uma imagem com ruído, dizer qual parte é ruído. Repetindo isso a partir de ruído puro, surge uma imagem nova.

## A ida: estragar aos poucos

O **DDPM** (Ho et al., 2020) mistura a imagem $x_0$ com ruído $\epsilon$ em $T = 1000$ passos. Não é preciso passar por todos, porque existe uma fórmula direta para qualquer passo $t$:

$$
x_t = \sqrt{\bar\alpha_t}\;x_0 + \sqrt{1 - \bar\alpha_t}\;\epsilon, \qquad \epsilon \sim \mathcal{N}(0, I)
$$

$\bar\alpha_t$ é fixo, vai de quase 1 a quase 0 e diz quanto da imagem sobrou.

![A mesma casinha com ruído crescente nos passos 0, 100, 250, 500 e 1000, até virar chuvisco](imagens/difusao-ruido.webp)

*O processo de ida com a tabela de ruído do DDPM. A porcentagem é o peso da imagem, $\sqrt{\bar\alpha_t}$.*

| $t$ | Peso da imagem | Peso do ruído |
|---|---|---|
| 100 | 0,947 | 0,321 |
| 250 | 0,724 | 0,690 |
| 500 | 0,280 | 0,960 |
| 1000 | 0,006 | 1,000 |

Na metade do caminho a imagem já está quase toda perdida.

## O treino: adivinhar o ruído

1. Sorteie uma imagem, um passo $t$ e um ruído $\epsilon$.
2. Monte $x_t$ com a fórmula acima.
3. Peça à rede que diga qual era o ruído.
4. Corrija pelo erro quadrático:

$$
\mathcal{L} = \big\lVert \epsilon - \epsilon_\theta(x_t, t) \big\rVert^2
$$

É só isso. Não há duas redes competindo, como nas GANs, e por isso o treino é estável.

!!! example "Um pixel, ida e volta"
    Pixel $x_0 = 0{,}8$, ruído $\epsilon = -0{,}5$, passo $t = 500$:

    $$
    x_{500} = 0{,}280 \cdot 0{,}8 + 0{,}960 \cdot (-0{,}5) = -0{,}256
    $$

    Se a rede acertar o ruído, a imagem volta por conta simples:

    $$
    \hat{x}_0 = \frac{-0{,}256 - 0{,}960 \cdot (-0{,}5)}{0{,}280} = 0{,}8
    $$

    Prever o ruído e prever a imagem são a mesma informação escrita de dois jeitos.

## A volta: por que não de uma vez

Se dá para recuperar $x_0$ com uma conta, por que tantos passos? Porque, com muito ruído, há **muitas imagens possíveis** por trás do mesmo chuvisco. A melhor resposta para o erro quadrático é a **média** delas, que é um borrão.

A saída é andar pouco: remover um pedaço do ruído, olhar de novo e decidir com mais informação. As primeiras etapas definem a composição, e as últimas, a textura.

O DDPM usa os 1.000 passos e soma um pouco de ruído novo em cada um. O **DDIM** (Song et al., 2020) mostrou que o mesmo modelo, **sem treinar de novo**, pode pular passos em um caminho determinístico. Fica de 10 a 50 vezes mais rápido.

## Difusão latente: trabalhar no resumo

Rodar a rede dezenas de vezes em milhões de pixels é caro. A **difusão latente** (Rombach et al., 2021), base do Stable Diffusion, comprime antes:

```mermaid
flowchart LR
  T[Texto] --> C[Codificador de texto]
  R[Ruído no espaço comprimido] --> U[Rede que tira ruído]
  C -->|atenção cruzada| U
  U -->|repete| U
  U --> D[Decodificador]
  D --> I[Imagem]
```

Uma imagem de $256 \times 256 \times 3$ vira um bloco de $32 \times 32 \times 4$: **48 vezes menos números**. O autocodificador cuida do detalhe fino, e a difusão, do conteúdo.

O texto entra por **atenção cruzada**: cada região da imagem consulta as palavras do pedido. No Stable Diffusion 1, quem lê essas palavras é o codificador de texto do [CLIP](imagem-e-texto.md).

## Orientação: obedecer ao texto

Só mostrar o texto à rede não basta, porque ela segue o pedido com pouca firmeza. A **orientação sem classificador** (*classifier-free guidance*, Ho e Salimans, 2022) treina a mesma rede com e sem o texto, apagando-o às vezes. Na geração, calcula as duas previsões e **exagera a diferença**:

$$
\tilde\epsilon = \epsilon_{sem} + s\,(\epsilon_{com} - \epsilon_{sem})
$$

!!! example "A conta com $s = 7{,}5$"
    Sem texto, a rede prevê 0,20. Com texto, 0,30. O texto "puxou" 0,10, e a orientação multiplica esse puxão:

    $$
    \tilde\epsilon = 0{,}20 + 7{,}5 \cdot 0{,}10 = 0{,}95
    $$

Com $s$ maior, a imagem obedece mais e varia menos. Com valores altos demais, as cores saturam. Não há um valor certo: no artigo, a medida que leva em conta a variedade (FID) foi melhor com orientação bem fraca, e a que premia imagens nítidas e reconhecíveis (IS), com orientação forte. O custo é rodar a rede duas vezes por passo.

O artigo escreve $(1 + w)\,\epsilon_{com} - w\,\epsilon_{sem}$, que é a mesma fórmula com $s = 1 + w$.

## Da U-Net ao Transformer

A rede que tira o ruído era uma [U-Net](segmentacao.md#u-net-descer-subir-e-lembrar). O **DiT** (Peebles e Xie, 2022) trocou-a por um Transformer: corta o bloco comprimido em patches, como o [ViT](modelos-que-enxergam.md#vit-a-imagem-como-texto), e trata cada um como token. O resultado foi o mesmo da linguagem: mais computação, melhor imagem, de forma previsível.

## Flow matching: andar em linha reta

A difusão faz um caminho curvo entre ruído e imagem, e curvas exigem passos curtos. O **flow matching** (Lipman et al., 2022) e o **rectified flow** propõem a linha reta:

$$
z_t = (1 - t)\,x_0 + t\,\epsilon
$$

A rede aprende a **velocidade** ao longo dela, que é constante:

$$
v = \epsilon - x_0
$$

!!! example "O mesmo pixel"
    $x_0 = 0{,}8$, $\epsilon = -0{,}5$, $t = 0{,}25$.

    - Posição: $z = 0{,}75 \cdot 0{,}8 + 0{,}25 \cdot (-0{,}5) = 0{,}475$.
    - Velocidade: $v = -0{,}5 - 0{,}8 = -1{,}3$.
    - Voltando: $x_0 = 0{,}475 - 0{,}25 \cdot (-1{,}3) = 0{,}8$.

A reta vale para cada par de imagem e ruído. O caminho que a rede percorre é uma média de muitas retas e ainda se curva um pouco, então um passo só não costuma bastar.

O **Stable Diffusion 3** (Esser et al., 2024) usa essa formulação e treina mais nos instantes do meio, que são os mais difíceis. Também dá pesos próprios para texto e imagem, deixando a informação correr nos dois sentidos, e usa um bloco comprimido com 16 canais em vez de 4: comprime menos e reconstrói melhor. Entre as 61 variantes comparadas, só a linha reta **com** essa ênfase nos instantes do meio superou a difusão tradicional. A linha reta pura, não.

!!! warning "Convenções trocadas"
    Aqui $t = 0$ é a imagem e $t = 1$ é o ruído, como no Stable Diffusion 3. O artigo do flow matching usa o contrário. Confira antes de copiar uma fórmula.

## O que isso tem a ver com as outras páginas

- **Edição e preenchimento**: ruído só na região marcada, com o resto da imagem servindo de condição. A máscara pode vir do [SAM](segmentacao.md#sam-segmentar-qualquer-coisa).
- **Vídeo**: a mesma ideia, com tokens no espaço e no tempo.
- **Percepção**: modelos de difusão também foram adaptados para prever profundidade a partir de uma foto.

## Limites

- **Velocidade**: gerar exige várias passadas pela rede. Há versões destiladas com poucas, em geral com alguma perda de variedade.
- **Contagem, texto e relações espaciais** melhoraram muito, mas ainda falham.
- **Não é um banco de fatos**: a imagem é plausível, não verdadeira.
- **Dados de treino**: a origem das imagens e os direitos autorais seguem em disputa.

## Fontes

- [DDPM](https://arxiv.org/abs/2006.11239), [DDIM](https://arxiv.org/abs/2010.02502), [difusão latente](https://arxiv.org/abs/2112.10752) e [orientação sem classificador](https://arxiv.org/abs/2207.12598).
- [DiT](https://arxiv.org/abs/2212.09748), [flow matching](https://arxiv.org/abs/2210.02747) e [Stable Diffusion 3](https://arxiv.org/abs/2403.03206).
- A figura e os números foram calculados para esta página com a tabela de ruído do DDPM ($\beta$ de 0,0001 a 0,02).
