# NERF E GAUSSIAN SPLATTING

Você tira 100 fotos de uma sala. Dá para gerar a 101ª, de um ângulo em que ninguém esteve? É o problema da **síntese de vistas**. O NeRF mostrou que dá, com qualidade de foto. O Gaussian splatting fez isso em tempo real.

Os dois usam o mesmo truque: definir uma cena ajustável, **desenhá-la** do ponto de vista de cada foto, comparar com a foto e corrigir a cena pelo erro. Para isso, o desenho precisa ser diferenciável.

## NeRF: a cena dentro de uma rede

O **NeRF** (Mildenhall et al., 2020) guarda a cena nos pesos de uma rede pequena. Ela recebe uma posição e uma direção de olhar, e devolve cor e densidade:

$$
(x, y, z, \theta, \phi) \longrightarrow (r, g, b, \sigma)
$$

A direção entra para que um reflexo mude conforme o lugar de onde se olha. A densidade depende só da posição, porque um objeto não muda de forma com o ponto de vista.

Para pintar um pixel, lança-se um raio, consulta-se a rede em vários pontos e soma-se de frente para trás:

$$
C = \sum_i T_i\,\alpha_i\,c_i, \qquad \alpha_i = 1 - e^{-\sigma_i \delta_i}, \qquad T_i = \prod_{j<i}(1 - \alpha_j)
$$

- $\alpha_i$ é quanto o trecho $i$ tapa.
- $T_i$ é quanta luz ainda passa até chegar nele.

!!! example "Três camadas em um pixel"
    Vermelho com $\alpha = 0{,}6$, depois verde com $0{,}5$, depois azul com $0{,}9$:

    | Camada | $T$ | Peso $T \cdot \alpha$ |
    |---|---|---|
    | Vermelho | 1 | 0,60 |
    | Verde | 0,4 | 0,20 |
    | Azul | 0,2 | 0,18 |

    O azul é quase opaco e contribui pouco, porque está atrás dos outros. Sobram 0,02 para o fundo.

Dois truques foram necessários para ficar nítido:

- **Codificação posicional.** Uma rede que recebe só $(x, y, z)$ aprende uma versão borrada da cena. A solução é dar a ela também senos e cossenos da posição, em frequências crescentes:

$$
\gamma(p) = \big(\sin 2^0\pi p,\ \cos 2^0\pi p,\ \dots,\ \sin 2^{L-1}\pi p,\ \cos 2^{L-1}\pi p\big)
$$

- **Amostragem em duas etapas.** Uma rede grosseira olha 64 pontos do raio e descobre onde há algo. A fina gasta mais 128 pontos ali.

O problema é o custo. São mais de 200 consultas à rede por pixel, e treinar uma única cena levava de 1 a 2 dias em uma GPU.

## Gaussian splatting: a cena feita de manchas

O **3D Gaussian Splatting** (Kerbl et al., 2023) joga a rede fora. A cena vira uma coleção de elipsoides borrados, as **gaussianas**. Cada uma tem:

| Propriedade | Números |
|---|---|
| Posição | 3 |
| Tamanho em cada eixo | 3 |
| Rotação (quaternião) | 4 |
| Opacidade | 1 |
| Cor, variando com a direção do olhar | 48 |
| **Total** | **59** |

Um milhão delas, em 32 bits, ocupa 236 MB.

A troca de fundo é esta: o NeRF pergunta, **para cada pixel**, o que há no caminho. O splatting pega **cada mancha** e a joga na tela. Espaço vazio não custa nada, porque não há mancha lá.

![Um desenho de casinha aproximado por 15 e por 120 gaussianas, com as manchas isoladas no último quadro](imagens/gaussianas-ajuste.webp)

*Ajuste em 2D feito para esta página, partindo de manchas aleatórias e corrigindo pelo erro. Repare nas gaussianas finas ao longo do telhado e do horizonte.*

### A forma da mancha

O formato é uma matriz de covariância $\Sigma$. Ajustá-la direto por gradiente não funciona, porque nem toda matriz é uma covariância válida. A saída é montá-la a partir de rotação e escala, o que sempre dá uma matriz válida:

$$
\Sigma = R\,S\,S^\top R^\top
$$

### Projetar na tela

A gaussiana 3D vira, de forma aproximada, uma gaussiana 2D:

$$
\Sigma' = J\,W\,\Sigma\,W^\top J^\top
$$

$W$ leva o mundo para a câmera, e $J$ é a derivada da [projeção](geometria.md#como-a-camera-projeta-um-ponto) no centro da mancha.

!!! example "Uma mancha no carro da nossa cena"
    Centro em $(1;\ 0{,}25;\ 5)$, com desvios de 5 cm, 2 cm e 1 cm, alinhada à câmera, e $f = 500$:

    $$
    J = \begin{bmatrix} f/Z & 0 & -fX/Z^2 \\ 0 & f/Z & -fY/Z^2 \end{bmatrix} = \begin{bmatrix} 100 & 0 & -20 \\ 0 & 100 & -5 \end{bmatrix}
    $$

    Na tela, os desvios ficam em **5,0 e 2,0 pixels**. A 10 m, seriam cerca de metade disso.

Depois, as manchas são ordenadas por profundidade e somadas com a mesma fórmula do NeRF. A tela é dividida em blocos de $16 \times 16$ para a GPU trabalhar em paralelo.

### O treino

1. Começa de uma **nuvem de pontos** do [Structure from Motion](geometria.md#o-problema-circular-e-como-se-resolve), com as câmeras já calculadas.
2. Desenha a vista de uma foto e compara com ela. A perda é 80% diferença de cor e 20% diferença de estrutura (D-SSIM).
3. Ajusta todas as propriedades por gradiente.
4. A cada 100 iterações, acerta a quantidade:
    - mancha **pequena** onde falta detalhe: **clona**;
    - mancha **grande** cobrindo detalhe: **divide** em duas;
    - mancha quase transparente: **apaga**.

A cada 3.000 iterações, a opacidade de todas é levada para perto de zero. As úteis voltam a crescer, e as que flutuavam no ar são apagadas.

O sinal para clonar ou dividir é a posição da mancha continuar sendo empurrada com força pelo gradiente. É sinal de que ela não dá conta sozinha.

### O resultado

Médias no conjunto Mip-NeRF 360:

| | PSNR | Treino | Quadros por segundo |
|---|---|---|---|
| Mip-NeRF 360 | **27,69** | 48 h | 0,06 |
| 3DGS, 7 mil iterações | 25,60 | 6 min | 160 |
| 3DGS, 30 mil iterações | 27,21 | 42 min | **134** |

A qualidade é próxima, e o desenho é cerca de 2 mil vezes mais rápido. O preço é a memória: 734 MB contra 8,6 MB.

## Depois do original

- **2DGS** (Huang et al., 2024): achata as manchas em discos. Um elipsoide é visto de forma diferente de cada ângulo, o que deixa a superfície imprecisa. Um disco se cola à parede e permite extrair uma malha melhor.
- **4DGS** (Wu et al., 2023): cenas em movimento. Mantém um conjunto só de gaussianas e aprende uma rede leve que diz como cada uma se desloca e deforma no tempo.

## O elo com os fundamentos

O splatting **precisa das câmeras prontas**, e a qualidade delas limita tudo. Se a pose está errada, as manchas borram para agradar fotos que se contradizem.

- Com gente ou carros passando, o método original deixa fantasmas, porque supõe cena parada, assim como o [bundle adjustment](geometria.md#bundle-adjustment).
- Modelos como o [VGGT](modelos-que-enxergam.md#vggt-geometria-em-uma-passada) dão câmera e pontos iniciais em segundos.
- Saber [quem se moveu](cowtracker2.md#como-ele-sabe-quem-se-moveu) ajuda duas vezes: melhora as câmeras e diz o que tratar como dinâmico.

## Quando usar

- **Bom para**: passeio virtual, imóveis, patrimônio, efeitos visuais e simulação para robôs.
- **Ruim para**: medir com precisão, imprimir em 3D ou trocar a iluminação, porque luz e cor estão misturadas em cada mancha.
- **Defeito típico**: manchas que piscam ao mover a câmera, porque a ordem entre elas muda de repente.
- **Atenção**: ele reconstrói o que foi fotografado. Atrás do sofá, onde ninguém filmou, aparecem manchas sem sentido.

## Fontes

- [NeRF](https://arxiv.org/abs/2003.08934), [3D Gaussian Splatting](https://arxiv.org/abs/2308.04079), [2DGS](https://arxiv.org/abs/2403.17888) e [4DGS](https://arxiv.org/abs/2310.08528).
- O ajuste em 2D e as contas foram feitos para esta página.
