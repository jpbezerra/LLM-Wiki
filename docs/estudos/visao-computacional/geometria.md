# GEOMETRIA: DA FOTO AO 3D

Uma foto achata o mundo. Esta página mostra como a câmera faz isso, por que uma foto só não permite desfazer a conta e como várias fotos permitem.

## Como a câmera projeta um ponto

No modelo mais simples (câmera *pinhole*), um ponto $(X, Y, Z)$, medido a partir da câmera, cai no pixel:

$$
u = f\,\frac{X}{Z} + c_x \qquad v = f\,\frac{Y}{Z} + c_y
$$

- $Z$ é a **profundidade**: a distância à frente da câmera.
- $f$ é a **distância focal** em pixels: quanto maior, mais "zoom".
- $(c_x, c_y)$ é o centro da imagem.

A divisão por $Z$ explica por que o que está longe parece pequeno. Ela também é a informação que se perde: $(1, 0, 2)$ e $(10, 0, 20)$ caem no mesmo pixel.

A mesma conta em forma de matriz separa dois grupos de parâmetros:

$$
\lambda \begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = \underbrace{\begin{bmatrix} f & 0 & c_x \\ 0 & f & c_y \\ 0 & 0 & 1 \end{bmatrix}}_{K}\,\big(R\,P + t\big)
$$

- **Intrínsecos** ($K$): como é a câmera por dentro.
- **Extrínsecos** ($R, t$): para onde ela aponta e onde está. Também se chama *pose*.
- $\lambda$ é a profundidade, que some depois da divisão.

!!! example "A cena do exemplo, no primeiro quadro"
    Imagem de $640 \times 384$, $f = 500$, $c_x = 320$, $c_y = 192$.

    | Ponto | $(X, Y, Z)$ em metros | $u$ | $v$ |
    |---|---|---|---|
    | A: parede | $(0{,}4;\ 0{,}2;\ 2)$ | $500 \cdot 0{,}2 + 320 = 420$ | 242 |
    | B: prédio | $(-2;\ -1;\ 20)$ | $500 \cdot (-0{,}1) + 320 = 270$ | 167 |
    | C: carro | $(1;\ 0{,}25;\ 5)$ | $500 \cdot 0{,}2 + 320 = 420$ | 217 |
    | D: moto | $(-1;\ 0{,}25;\ 5)$ | $500 \cdot (-0{,}2) + 320 = 220$ | 217 |

    A parede e o carro caem na mesma coluna, a 2 m e a 5 m. Olhando só esta foto, não dá para saber quem está mais perto.

## Paralaxe: o que duas fotos revelam

Se a câmera anda $b$ metros para a direita, um ponto **parado** anda para a esquerda na imagem:

$$
\Delta u = -\frac{f\,b}{Z}
$$

O que está perto anda muito, o que está longe anda pouco. É o que se vê pela janela do carro: o poste passa voando e a serra quase não sai do lugar. Isso é a **paralaxe**.

Lida ao contrário, a fórmula dá a profundidade:

$$
Z = \frac{f\,b}{|\Delta u|}
$$

!!! example "A profundidade recuperada"
    Com $b = 0{,}10$ m:

    - Parede: andou 25 px, então $Z = 500 \cdot 0{,}1 / 25 = 2$ m.
    - Prédio: andou 2,5 px, então $Z = 500 \cdot 0{,}1 / 2{,}5 = 20$ m.

    Os dois estão parados e andaram valores bem diferentes. Por isso não existe um número único de "movimento da câmera" para subtrair da imagem inteira.

    O erro também cresce com a distância. Errar 1 px na parede muda a conta de 2,00 m para 2,08 m ou 1,92 m. Errar 1 px no prédio leva a 14 m ou a 33 m.

Se a câmera só **gira**, sem sair do lugar, não há paralaxe, e nenhuma quantidade de fotos revela a profundidade. O MegaSaM mede essa incerteza e, quando ela é alta, se apoia em uma rede que estima [profundidade a partir de uma imagem só](profundidade-monocular.md).

## Quem se moveu de verdade

Agora os quatro pontos no segundo quadro:

![Quatro pontos na imagem: a parede e o prédio caem onde se espera de pontos parados; o carro fica no mesmo pixel e a moto anda para a direita, longe do esperado](imagens/cena-paralaxe.webp)

*Posição de cada ponto nos dois quadros. O × marca onde ele estaria se estivesse parado no mundo.*

| Ponto | Andou na imagem | Andaria se parado | Diferença (resíduo) |
|---|---|---|---|
| A: parede | −25 px | −25 px | **0** |
| B: prédio | −2,5 px | −2,5 px | **0** |
| C: carro | **0 px** | −10 px | **10 px** |
| D: moto | +40 px | −10 px | **50 px** |

O deslocamento na imagem engana nos dois sentidos: a parede parada andou 25 px e o carro em movimento andou zero. O que separa os dois é o **resíduo**, isto é, quanto o ponto se desviou do lugar em que a geometria o esperava.

Para calcular o resíduo é preciso conhecer a câmera e a profundidade. E elas costumam ser justamente o que se quer descobrir.

## O problema circular, e como se resolve

- Com as câmeras, acham-se os pontos 3D (triangulação).
- Com os pontos 3D, acham-se as câmeras.
- No começo não se tem nenhum dos dois.

**Structure from Motion** (SfM) é o caminho clássico, e o programa mais usado é o COLMAP:

```mermaid
flowchart LR
  A[Achar pontos marcantes] --> B[Casar entre fotos]
  B --> C[Estimar duas câmeras]
  C --> D[Triangular pontos]
  D --> E[Somar mais uma foto]
  E --> D
  D --> F[Bundle adjustment]
```

Duas peças seguram o processo:

- **Verificação geométrica.** Casar por aparência gera erros, porque toda janela de um prédio se parece. O **RANSAC** sorteia poucos pares, calcula o movimento de câmera que eles implicam e conta quantos outros pares concordam. Repete e fica com o melhor. Os que discordam são descartados. As contas estão em [visão clássica](visao-classica.md#ransac-achar-a-verdade-no-meio-dos-erros).
- **Posicionar uma foto nova** a partir dos pontos 3D já conhecidos, problema chamado de *PnP*.

O artigo do COLMAP mostra que a ordem importa. Um par inicial ruim pode condenar a reconstrução, e sem refinar com frequência ela "deriva" até não ter volta. Por isso o ajuste se repete a cada poucas fotos, e não só no fim.

Funciona muito bem em cena parada, com textura e boa sobreposição. Falha com poucas fotos, parede lisa, reflexo ou gente andando. Cada etapa também herda os erros da anterior.

**SLAM** resolve o mesmo problema ao vivo, com o vídeo chegando, e é o que um robô usa.

## Bundle adjustment

É o ajuste final, que mexe em tudo ao mesmo tempo. Cada ponto 3D estimado é projetado de volta em cada foto, e a distância até onde ele foi visto é o **erro de reprojeção**. O bundle adjustment procura as câmeras e os pontos que minimizam a soma:

$$
\min_{K,\,R_t,\,c_t,\,Y_i}\ \sum_{(i,t)} \kappa\Big(\big\lVert \pi\big(K,\ R_t Y_i + c_t\big) - x_{it} \big\rVert\Big)
$$

- $x_{it}$ é onde o ponto $i$ foi visto na foto $t$.
- $\pi$ é a projeção da primeira seção.
- $\kappa$ é uma função robusta (Cauchy, por exemplo), que reduz o peso dos erros muito grandes.

Repare que $Y_i$ não tem índice de tempo. A fórmula **supõe que cada ponto fica parado**.

!!! example "O que um ponto móvel faz com a conta"
    Suponha as posições 3D já conhecidas e só o deslocamento $b$ da câmera por descobrir, por mínimos quadrados. O valor certo é 10 cm.

    - Só com a parede e o prédio: $b = 10{,}0$ cm.
    - Com os quatro pontos, tratados como parados: $b = 2{,}8$ cm.

    Além de errar a câmera, a segunda conta espalha o erro: a parede, que estava certa, passa a ter 18 px de resíduo. A função robusta ajuda quando os pontos móveis são poucos. Aqui eles são metade.

Por isso vídeo com movimento pede uma etapa a mais: descobrir **quais pontos estão parados** antes de ajustar as câmeras. É onde entram métodos como o MegaSaM, que estima um mapa de probabilidade de movimento, e o [CoWTracker2](cowtracker2.md), que dá essa resposta ponto a ponto.

## Vocabulário

| Termo | O que é |
|---|---|
| Mapa de profundidade | Um valor de $Z$ por pixel |
| Mapa de pontos (*point map*) | Um $(X, Y, Z)$ por pixel, já em um sistema de coordenadas comum |
| Desprojetar | Levar o pixel de volta ao 3D: $P = Z\,K^{-1}[u, v, 1]^\top$ |
| Deriva (*drift*) | Erros pequenos que se acumulam ao longo da trajetória |
| Fechamento de ciclo | Reconhecer um lugar já visitado e corrigir a deriva |
| Ambiguidade de escala | Só com imagens não dá para saber se é uma casa ou uma maquete |

## Fontes

- Schönberger e Frahm, [*Structure-from-Motion Revisited*](https://openaccess.thecvf.com/content_cvpr_2016/papers/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.pdf) (CVPR 2016), o artigo do COLMAP.
- Li et al., [MegaSaM](https://arxiv.org/abs/2412.04463) (2024).
- Wang et al., [DUSt3R](https://arxiv.org/abs/2312.14132) (2023), de onde vem a formulação por mapas de pontos.
- Os números da cena foram calculados para esta página.

**Próxima:** [visão clássica](visao-classica.md), que mostra como achar e casar os pontos.
