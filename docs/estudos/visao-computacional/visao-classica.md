# VISÃO CLÁSSICA: BORDAS, SIFT E RANSAC

Antes das redes neurais, visão computacional era feita com filtros, estatística e geometria. Boa parte disso continua em uso, muitas vezes dentro de sistemas modernos. Esta página monta o caminho inteiro: achar pontos em duas fotos, casar os pares e descobrir como uma foto se relaciona com a outra.

## Filtro: a operação de base

Um filtro é uma pequena grade de pesos que desliza pela imagem. Em cada posição, multiplica e soma. Mudando os pesos, muda o efeito:

- **Pesos iguais ou em forma de sino** (gaussiana): cada pixel vira uma média dos vizinhos. A imagem borra e o ruído diminui.
- **Pesos com sinais opostos**: mede o quanto o brilho **muda**. É assim que se acha uma borda.

!!! example "Achar uma borda em uma linha de pixels"
    Brilhos: $10,\ 10,\ 10,\ 50,\ 50,\ 50$. O filtro $[-1,\ 0,\ 1]$ subtrai o vizinho da esquerda do vizinho da direita:

    $$
    0,\quad 40,\quad 40,\quad 0
    $$

    Zero onde nada muda, 40 na transição.

Em duas dimensões, faz-se isso na horizontal ($I_x$) e na vertical ($I_y$). Juntos, os dois formam o **gradiente**, com força e direção:

$$
m = \sqrt{I_x^2 + I_y^2} \qquad \theta = \operatorname{atan2}(I_y,\ I_x)
$$

É a mesma conta de uma rede convolucional. A diferença é quem escolhe os pesos: aqui, uma pessoa; lá, o treino.

## Bordas: Canny

O gradiente puro dá bordas grossas e cheias de ruído. O método de **Canny (1986)** partiu de três exigências: achar as bordas reais, marcá-las no lugar certo e marcar cada uma só uma vez. O resultado são quatro passos:

1. Borrar com uma gaussiana, para o ruído não virar borda.
2. Calcular o gradiente.
3. Manter só o pixel mais forte ao longo da direção do gradiente. A borda fica fina.
4. Usar **dois limiares**. Acima do alto, é borda. Entre os dois, só vale se estiver ligado a uma borda forte. Isso evita linhas picotadas.

O passo 1 tem um custo que não se elimina: borrar mais acha bordas com mais segurança, mas erra mais a posição.

![Uma xícara de café em quatro versões: original, força do gradiente, bordas finas de Canny e cantos de Harris marcados com círculos](imagens/bordas-e-cantos.webp)

*A mesma foto passando pelos filtros. Os cantos se concentram onde há detalhe, como na colher, e faltam nas áreas lisas.*

## Cantos: Harris

Para casar duas fotos, borda não basta: deslizando ao longo dela, tudo parece igual. É o mesmo [problema da abertura](movimento.md#a-base-brilho-constante) do movimento. O que serve é um ponto em que **qualquer** deslocamento muda a imagem.

**Harris e Stephens (1988)** medem isso somando os gradientes de uma janela em uma matriz:

$$
M = \sum_{\text{janela}} \begin{bmatrix} I_x^2 & I_x I_y \\ I_x I_y & I_y^2 \end{bmatrix}
$$

Os dois autovalores de $M$ dizem quanto a janela muda na direção em que mais muda e na que menos muda:

| Região | Autovalores | Serve para casar? |
|---|---|---|
| Lisa | os dois pequenos | não |
| Borda | um grande, um pequeno | não, desliza |
| Canto | os dois grandes | sim |

Em vez de calcular os autovalores, usa-se um número só:

$$
R = \det(M) - k\,\operatorname{tr}(M)^2
$$

!!! example "Três janelas, com $k = 0{,}05$"
    | Janela | $M$ | Autovalores | $R$ |
    |---|---|---|---|
    | Lisa | $\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$ | 1 e 2 | 1,55, perto de zero |
    | Borda | $\begin{bmatrix} 400 & 0 \\ 0 & 2 \end{bmatrix}$ | 2 e 400 | −7.280, negativo |
    | Canto | $\begin{bmatrix} 300 & 40 \\ 40 & 250 \end{bmatrix}$ | 228 e 322 | 58.275, positivo |

Esta matriz é a mesma do Lucas-Kanade em 2D. Faz sentido: um ponto bom de casar é um ponto bom de rastrear.

O limite do Harris é a **escala**. Um canto visto de longe pode virar uma curva suave quando se chega perto.

## SIFT: o mesmo ponto em outro tamanho e ângulo

O **SIFT** (Lowe, 2004) resolve escala e rotação, e ainda descreve cada ponto para que ele possa ser reconhecido depois.

**1. Achar o ponto e o tamanho dele.** A imagem é borrada em vários níveis, e subtraem-se níveis vizinhos. Um ponto fica se for o maior ou o menor entre seus 26 vizinhos: 8 no mesmo nível, 9 acima e 9 abaixo. O nível em que ele aparece é a sua escala.

**2. Descartar os fracos.** Saem os de pouco contraste e os que estão em bordas.

**3. Dar uma direção.** Um histograma dos gradientes em volta mostra a direção dominante. Tudo o que vem depois é medido em relação a ela, então girar a foto não muda o resultado.

**4. Descrever.** A vizinhança é dividida em $4 \times 4$ blocos, e cada bloco guarda um histograma com 8 direções:

$$
4 \times 4 \times 8 = 128 \text{ números}
$$

O vetor é normalizado para ter tamanho 1, o que cancela mudança de contraste. O brilho somado por igual já não importava, porque o gradiente só olha diferenças.

Uma imagem de $500 \times 500$ rende cerca de 2.000 pontos. O limite está no ponto de vista: segundo o artigo, funciona bem até uns 50° de inclinação em superfícies planas, e só uns 30° em objetos 3D.

### Casar, com um pé atrás

O par de um ponto é o descritor mais próximo na outra imagem. O problema é que **sempre existe** um mais próximo, mesmo quando o ponto certo nem aparece na outra foto.

O **teste da razão** compara o melhor candidato com o segundo melhor:

$$
\frac{d_1}{d_2} < 0{,}8
$$

!!! example "Dois casos com a mesma distância"
    | Ponto | $d_1$ | $d_2$ | Razão | Decisão |
    |---|---|---|---|---|
    | Letra de uma placa | 0,30 | 0,75 | 0,40 | aceita |
    | Uma entre muitas janelas iguais | 0,30 | 0,32 | 0,94 | rejeita |

    A janela até é parecida, mas há outra quase tão parecida quanto. Não dá para saber qual é.

Nos testes de Lowe, essa regra eliminou 90% dos pares errados e perdeu menos de 5% dos certos.

## RANSAC: achar a verdade no meio dos erros

Ainda sobram pares errados. Ajustar um modelo por mínimos quadrados não resolve, porque o método tenta agradar a todos, e poucos erros grandes puxam a resposta para longe.

O **RANSAC** (Fischler e Bolles, 1981) inverte a lógica. Em vez de usar o máximo de dados, usa o **mínimo**:

1. sorteia só os pares necessários para calcular o modelo;
2. calcula o modelo com eles;
3. conta quantos dos outros concordam, dentro de uma tolerância;
4. repete, fica com o modelo que teve mais apoio e refaz a conta final com todos os que concordaram.

A ideia é que os pares certos concordam entre si, e cada par errado erra do seu jeito.

Quantas tentativas? Se uma fração $w$ dos pares está certa e cada sorteio usa $n$ pares, a chance de um sorteio limpo é $w^n$. Para ter confiança $z$ de conseguir ao menos um:

$$
k = \frac{\log(1 - z)}{\log(1 - w^n)}
$$

!!! example "Tentativas para 99% de confiança"
    | Modelo | $n$ | 90% certos | 70% | 50% | 30% |
    |---|---|---|---|---|---|
    | Reta | 2 | 3 | 7 | 17 | 49 |
    | Homografia | 4 | 5 | 17 | 72 | 567 |
    | Matriz essencial | 5 | 6 | 26 | 146 | 1.893 |
    | Matriz fundamental | 8 | 9 | 78 | 1.177 | 70.188 |

    Dois recados: usar o menor $n$ possível, e limpar antes com o teste da razão. Passar de 30% para 70% de pares certos corta as tentativas de 567 para 17 na homografia.

### As três etapas juntas

Para testar, a foto abaixo foi girada, inclinada, escurecida e recebeu ruído. Como a transformação é conhecida, dá para conferir cada par.

![Três comparações entre a foto original e a transformada: muitas linhas vermelhas erradas no início, poucas depois do teste da razão e só linhas verdes depois do RANSAC](imagens/casamento-de-pontos.webp)

*Verde: par certo, a menos de 3 pixels do lugar correto. Vermelho: errado. São desenhadas até 150 linhas por quadro.*

| Etapa | Pares | Certos |
|---|---|---|
| Vizinho mais parecido | 632 | 125 (20%) |
| Teste da razão | 135 | 113 (84%) |
| RANSAC | 113 | 113 (100%) |

O teste da razão jogou fora 12 pares bons para se livrar de 485 ruins. E mesmo com 84% de acerto, mínimos quadrados direto erra a transformação em 28 pixels, em média. Com RANSAC, o erro cai para 0,13.

```python
import cv2, numpy as np

sift = cv2.SIFT_create()
k1, d1 = sift.detectAndCompute(img1, None)
k2, d2 = sift.detectAndCompute(img2, None)

pares = cv2.BFMatcher().knnMatch(d1, d2, k=2)
bons = [a for a, b in pares if a.distance < 0.8 * b.distance]

p1 = np.float32([k1[m.queryIdx].pt for m in bons])
p2 = np.float32([k2[m.trainIdx].pt for m in bons])
H, certos = cv2.findHomography(p1, p2, cv2.RANSAC, 3.0)
```

## Homografia: quando uma matriz basta

A **homografia** leva cada ponto de uma foto direto ao ponto da outra:

$$
\lambda \begin{bmatrix} u' \\ v' \\ 1 \end{bmatrix} = H \begin{bmatrix} u \\ v \\ 1 \end{bmatrix}
$$

$H$ é $3 \times 3$, mas multiplicá-la por qualquer número dá o mesmo resultado, então são 8 incógnitas. Cada par dá duas equações, e por isso bastam 4 pares.

Ela só vale em dois casos:

- **a cena é plana**: uma folha, uma quadra, uma fachada;
- **a câmera só girou**: uma foto panorâmica feita sem sair do lugar.

Nos dois, a profundidade não atrapalha. Usos comuns: endireitar a foto de um documento, montar panorama e ver uma quadra de cima.

## Geometria epipolar: quando a cena tem profundidade

Se a câmera anda e a cena tem relevo, uma matriz só não resolve, porque o destino de cada ponto depende da distância. Mas ainda há uma restrição forte.

![Um ponto x na câmera 1 define um raio; pontos desse raio, perto, a meia distância e longe, aparecem na câmera 2 todos sobre a mesma linha](imagens/geometria-epipolar.webp)

*Não se sabe a que distância está o ponto, mas todas as respostas possíveis caem na mesma linha da segunda foto.*

Essa é a **linha epipolar**. Procurar o par de um ponto deixa de ser uma busca na imagem inteira e vira uma busca em uma linha. Em fórmula, com $x$ e $x'$ os pontos nas duas fotos:

$$
x'^{\top} F\, x = 0
$$

- $F$ é a **matriz fundamental**. Vale para câmeras de intrínsecos desconhecidos. Calcula-se com 8 pares por um sistema linear, desde que as coordenadas sejam centralizadas e reescaladas antes. Sem isso, a conta fica muito sensível a ruído, como mostrou Hartley em 1997.
- $E = K'^{\top} F K$ é a **matriz essencial**, para quando se conhece $K$. Dela se extraem a rotação e a **direção** em que a câmera andou. A distância, não: é a [ambiguidade de escala](geometria.md#vocabulario).

!!! example "Na cena do exemplo, um movimento que a regra não vê"
    A câmera anda 10 cm para a direita, sem girar. Nesse caso, a equação se reduz a $v' = v$: cada ponto deve continuar **na mesma linha** da imagem.

    | Ponto | $v$ antes | $v$ depois | Erro epipolar |
    |---|---|---|---|
    | A: parede, parada | 242 | 242 | 0 |
    | C: carro, andou 10 cm | 217 | 217 | **0** |
    | D: moto, andou 50 cm | 217 | 217 | **0** |
    | D, se tivesse subido 20 cm | 217 | 197 | 20 px |

    O carro e a moto se moveram e passaram no teste, porque andaram na mesma direção da câmera, ao longo da própria linha epipolar. Para pegá-los é preciso a **profundidade**, como na [conta do resíduo](geometria.md#quem-se-moveu-de-verdade).

| | Homografia | Matriz fundamental |
|---|---|---|
| Diz | o ponto exato | uma linha |
| Vale para | plano, ou câmera que só gira | câmera que anda, cena com relevo |
| Pares | 4 | 8 (ou 7) |
| Falha quando | há relevo e a câmera anda | a cena é plana ou a câmera só gira |

## O que as redes trocaram, e o que ficou

| Peça | Clássico | Versão aprendida |
|---|---|---|
| Achar e descrever pontos | SIFT | SuperPoint |
| Casar | vizinho mais próximo e razão | SuperGlue, LightGlue |
| Casar sem achar pontos antes | — | LoFTR |
| Descartar erros | RANSAC | RANSAC, na maioria dos casos |

O maior ganho veio no **casamento**. O teste da razão olha um ponto por vez. O SuperGlue e o LightGlue usam atenção para olhar todos juntos, nas duas fotos. Com os mesmos pontos do SuperPoint, trocar o vizinho mais próximo pelo LightGlue levou a nota de pose (AUC a 5°, no MegaDepth) de 31,7 para 49,9.

Na **detecção** a vantagem é menos clara. No teste HPatches, o SuperPoint fica pouco à frente do SIFT com tolerância de 3 pixels (0,684 contra 0,676). Com 1 pixel, o SIFT ganha (0,424 contra 0,310), porque refina a posição abaixo do pixel.

### Quando ainda vale usar o clássico

- Não há GPU, nem dados para treinar.
- A cena é controlada: documento, linha de produção, placa fixa.
- É preciso explicar por que deu errado.

Quando a luz, o ângulo ou a aparência mudam muito, os aprendidos costumam ganhar.

## Fontes

- Canny, [*A Computational Approach to Edge Detection*](https://cecas.clemson.edu/~ahoover/ece431/refs/Canny.pdf) (1986).
- Harris e Stephens, [*A Combined Corner and Edge Detector*](https://bmva-archive.org.uk/bmvc/1988/avc-88-023.pdf) (1988).
- Lowe, [*Distinctive Image Features from Scale-Invariant Keypoints*](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf) (2004).
- Fischler e Bolles, [*Random Sample Consensus*](https://classes.cs.uchicago.edu/archive/2005/fall/35040-1/ransac.pdf) (1981).
- Hartley, [*In Defense of the Eight-Point Algorithm*](https://www.cse.unr.edu/~bebis/CS485/Handouts/hartley.pdf) (1997).
- DeTone et al., [SuperPoint](https://arxiv.org/abs/1712.07629) (2017); Sarlin et al., [SuperGlue](https://arxiv.org/abs/1911.11763) (2019); Lindenberger et al., [LightGlue](https://arxiv.org/abs/2306.13643) (2023).
- A foto da xícara vem dos dados de exemplo do scikit-image. As figuras e os testes foram feitos para esta página.

**Próxima:** [modelos que enxergam](modelos-que-enxergam.md).
