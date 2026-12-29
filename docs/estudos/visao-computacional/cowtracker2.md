# COWTRACKER2 A FUNDO

O CoWTracker2 (Oxford e Meta, dezembro de 2026) recebe um vídeo e alguns pontos, e responde quatro coisas sobre cada ponto em cada quadro:

- **onde** ele está;
- se está **visível**;
- quanta **confiança** tem na posição;
- se ele **se moveu no mundo** desde o quadro em que foi marcado, descontado o movimento da câmera.

A quarta resposta é a novidade, e sai de uma camada com 129 parâmetros. Esta página explica por que isso basta. Ela usa a [geometria](geometria.md), os [modelos de base](modelos-que-enxergam.md) e o [warping](movimento.md) das páginas anteriores.

## A ideia em um parágrafo

O CoWTracker original usava warping para seguir **todos** os pixels, com um token para cada bloco de $8 \times 8$. O CoWTracker2 aplica o mesmo warping só aos pontos pedidos, **com um token por ponto e por quadro**. Isso dá precisão, porque ninguém divide token, mas tira o contexto que os vizinhos davam. Os **pontos de apoio** devolvem esse contexto. E, como o warping entrega o vetor inteiro e não só uma nota de semelhança, sobra informação para dizer quem se moveu de verdade.

## O caminho completo

```mermaid
flowchart TD
  V[Vídeo] --> O[VGGT-Ω: vetores com noção de geometria]
  V --> C[CNN pequena: detalhe fino]
  O --> D[DPT: sobe a resolução]
  D --> F[Mapa de 64 canais, um vetor a cada 2 pixels]
  C --> F
  Q[Pontos pedidos + pontos de apoio] --> T
  F --> T[Rastreador: 6 rodadas]
  T --> S[Posição, visibilidade, confiança, movimento]
```

O exemplo abaixo usa **48 quadros** de $384 \times 640$ e **1.000 pontos**.

### 1. Extrair os vetores (uma vez só)

| Etapa | Saída | Observação |
|---|---|---|
| Vídeo | $48 \times 3 \times 384 \times 640$ | |
| DINOv3 ViT-L/16 | $48 \times 977 \times 1024$ | $24 \times 40$ patches, 1 token de câmera e 16 registradores |
| 24 pares de atenção do VGGT-Ω | 4 camadas de $48 \times 977 \times 2048$ | blocos 5, 12, 18 e 24; junta as saídas de quadro e entre quadros |
| DPT | $48 \times 128 \times 192 \times 320$ | um vetor a cada 2 pixels |
| CNN sobre a imagem | $48 \times 128 \times 192 \times 320$ | herdada do WAFT |
| Junta e projeta ($1 \times 1$) | $48 \times 64 \times 192 \times 320$ | é o mapa $F$ usado daqui em diante |

- O DINOv3 fica **congelado**. As camadas de atenção do VGGT-Ω são ajustadas junto com o rastreador.
- As previsões de câmera e profundidade do VGGT-Ω são **descartadas**. Só os vetores internos interessam.
- A CNN olha a imagem direto, porque o Transformer trabalha em blocos de 16 pixels e perde o que é muito fino.

### 2. Preparar cada ponto

Para o ponto $i$, marcado na posição $p_i$ do quadro $s_i$:

- **Modelo** (*template*): o vetor do ponto no quadro em que foi marcado, $f_i = F_{s_i}(p_i)$, com 64 números. É a "foto de identidade" dele e não muda mais.
- **Deslocamento** em cada quadro: $u_{it} = 0$. O chute inicial é "ninguém andou".
- **Memória** $h_{it}$, com 64 números, calculada a partir do modelo e do vetor na mesma posição do quadro $t$.

### 3. Repetir seis vezes

**a) Buscar (warping).** Lê o mapa do quadro $t$ onde o ponto parece estar agora:

$$
g_{it} = F_t\big(p_i + u_{it}\big)
$$

**b) Montar o token.** Um por ponto e por quadro, com quatro peças lado a lado:

$$
\big[\ \underbrace{f_i}_{64}\ ;\ \underbrace{g_{it}}_{64}\ ;\ \underbrace{h_{it}}_{64}\ ;\ \underbrace{u_{it}}_{2}\ \big] \in \mathbb{R}^{194}
$$

Uma camada linear leva os 194 números a 384, e somam-se a posição do ponto e o número do quadro. Nenhuma semelhança é calculada: a rede recebe "como o ponto era" e "o que há onde acho que ele está", e aprende sozinha a comparar.

**c) Conversar.** Os $48 \times 1000$ tokens passam por um ViT-S com 12 blocos:

- em cada bloco, os 1.000 pontos do mesmo quadro se olham (**espaço**);
- a cada dois blocos, os 48 instantes do mesmo ponto se olham (**tempo**).

É aqui que o ponto perdido descobre, pelos vizinhos, para onde ir. O mesmo passo permite comparar a própria trajetória com a dos outros.

**d) Corrigir.** As saídas dos blocos 3, 6, 9 e 12 são fundidas ponto a ponto e atualizam a memória. Uma rede pequena lê a memória e devolve a correção:

$$
u_{it} \leftarrow u_{it} + \Delta u_{it}
$$

Os pesos são os mesmos nas seis rodadas.

### 4. Ler as respostas

A memória de 64 números passa por uma camada de 128, e dela saem duas leituras:

- uma camada linear com 4 saídas: $\Delta x$, $\Delta y$, visibilidade e confiança;
- **outra camada linear com 1 saída: o movimento.**

A segunda tem 128 pesos e 1 viés. São os 129 parâmetros.

??? note "A cabeça do rastreador em pseudocódigo"
    Escrito para esta página, com base no artigo e no código. Omite detalhes de tipo e de lote.

    ```python
    F = projeta(concat(DPT(vggt_omega(video)), cnn(video)))  # [T, 64, 192, 320]
    f = amostra(F[quadro_do_ponto], p)   # modelo: [N, 64]
    u = zeros(T, N, 2)                   # "ninguém andou"
    h = inicia(f, amostra(F, p))         # memória: [T, N, 64]

    for _ in range(6):
        g = amostra(F, p + u)            # warping: [T, N, 64]
        x = linear(concat(f, g, h, u))   # [T, N, 384]
        x = x + pos(p) + tempo(T)
        for i, bloco in enumerate(vit):  # 12 blocos
            x = bloco(x, eixo="pontos")
            if i % 2 == 1:
                x = bloco_tempo[i // 2](x, eixo="quadros")
        h = atualiza(funde(x_dos_blocos_3_6_9_12), h)
        z = relu(linear_128(h))
        du, visivel, confianca = saida(z)
        movimento = sigmoid(camada_movimento(z))
        u = u + du                       # sem gradiente entre rodadas

    return p + u, visivel, confianca, movimento
    ```

## Os pontos de apoio

Quem pede um ponto só deixa a atenção espacial sem ninguém para consultar. O modelo então rastreia também pontos extras e joga o resultado deles fora:

- uma **grade fixa** com espaçamento de 4,5 pixels;
- usam-se só os nós a até **28 pixels** de algum ponto pedido;
- cada nó entra uma vez, mesmo que sirva a vários pontos.

O custo cresce com a **área** coberta, e não com o número de pontos.

| Apoio | AJ médio (três conjuntos) |
|---|---|
| Grade compartilhada (a escolhida) | **77,3** |
| Grade $15 \times 15$ por ponto | 77,0 |
| Local mais global, como no CoTracker3 | 76,5 |
| Só uma grade global | 75,8 |

Quando já se rastreiam muitos pontos, eles servem de apoio uns aos outros e a grade é dispensada. O treino inteiro é assim: 3.840 pontos por vídeo, sem apoio extra.

## Como ele sabe quem se moveu

O estado de movimento é a probabilidade de o ponto ter saído do lugar **no mundo** desde o quadro em que foi marcado:

$$
m_{it} = P\big(\lVert X_{it} - X_{is_i} \rVert > \epsilon\big)
$$

$X_{it}$ é a posição 3D e $\epsilon = 0{,}01$ é medido em unidades da cena sintética.

!!! warning "Não é 'está se movendo agora'"
    Um carro que andou e estacionou continua com $m = 1$. A pergunta é se ele **saiu de onde estava** no quadro de referência.

Na [cena do exemplo](geometria.md#quem-se-moveu-de-verdade):

| Ponto | Andou na imagem | Resposta certa |
|---|---|---|
| A: parede | 25 px | $m = 0$ |
| B: prédio | 2,5 px | $m = 0$ |
| C: carro que acompanha a câmera | **0 px** | $m = 1$ |
| D: moto | 40 px | $m = 1$ |

Não existe limite em pixels que acerte os quatro. A tabela do artigo confirma: usar o deslocamento na imagem como critério dá 22,8 de precisão média no Sintel.

### Por que uma camada linear basta

Uma camada linear não descobre geometria. Ela só lê o que já foi calculado. O trabalho está em dois lugares anteriores:

1. **Os vetores do VGGT-Ω.** O modelo foi treinado para prever câmera e profundidade, então a informação que separa "a câmera andou" de "isto andou" está nos vetores. O warping os entrega inteiros.
2. **A atenção entre pontos.** Cada ponto compara sua trajetória com a de todos os outros. Se cem pontos se movem de um jeito coerente com uma cena parada e três não, a diferença aparece.

O experimento que apoia essa explicação é direto. Os autores puseram **a mesma camada** no CoTracker3, que usa correlação e vetores próprios, e treinaram com os mesmos dados:

| Quem se moveu? | AP no Kubric (sintético, como no treino) | AP no Sintel (nunca visto) |
|---|---|---|
| Deslocamento na imagem | 67,4 | 22,8 |
| Resíduo com câmera e profundidade do VGGT-Ω | 86,6 | 78,3 |
| Mapa de movimento do MegaSaM | 66,6 | 66,0 |
| CoTracker3 com a mesma camada | 97,6 | 77,8 |
| **CoWTracker2** | **99,5** | **87,5** |

No conjunto parecido com o treino, os dois vão bem. A distância abre no conjunto novo. A segunda linha é o cálculo que fizemos na página de geometria, com valores previstos pelo VGGT-Ω, e perde porque depende de a câmera e a profundidade estarem certas.

O teste não separa quanto vem dos vetores e quanto vem do warping, porque os dois mudam ao mesmo tempo.

## Treino

- **Dados**: só Kubric, vídeos sintéticos de objetos rígidos que caem e batem. A posição 3D exata de cada ponto é conhecida, então o rótulo de movimento sai de graça.
- **Duas fases**: 50 mil iterações com clipes de 8 a 15 quadros e 10 mil com clipes de 16 a 120, em 32 GPUs H100.
- **Posição**: cobrada nas seis rodadas, com peso maior nas últimas ($\gamma = 0{,}8$). Pontos visíveis pesam 5 vezes mais que os escondidos:

$$
\mathcal{L} = \frac{1}{6}\sum_{k=1}^{6} \gamma^{\,6-k}\Big(0{,}05\,\mathcal{L}_{vis}^{(k)} + 0{,}01\,\mathcal{L}_{esc}^{(k)}\Big)
$$

- **Visibilidade, confiança e movimento**: entropia cruzada binária. "Confiante" quer dizer erro abaixo de 12 pixels.
- **Um cuidado**: o gradiente da camada de movimento é multiplicado por 0,1 ao entrar nas camadas compartilhadas, para não atrapalhar o rastreamento.

Vídeos com mais de 125 quadros são processados em janelas. Cada janela recebe também o quadro original e sete quadros de memória.

## Resultados

### Rastrear em 2D

| AJ | DAVIS | RGB-Stacking | RoboTAP | Kinetics | Média |
|---|---|---|---|---|---|
| CoTracker3, com vídeo real | 64,4 | 74,3 | 64,7 | 54,7 | 64,5 |
| CoWTracker (denso) | 65,5 | 85,4 | 73,2 | 60,9 | 71,3 |
| **CoWTracker2** | **70,0** | **87,7** | **74,1** | **61,5** | **73,3** |

### Precisão abaixo de um pixel

O erro mediano é de **0,16 pixel**, contra 0,24 do CoWTracker com interpolação. É o efeito de dar um token a cada ponto, na posição exata, em vez de interpolar a partir de blocos.

### De onde vem o ganho

| Mudança testada | $\delta_{avg}$ no DAVIS |
|---|---|
| Denso, com warping | 79,0 |
| Por ponto, com correlação | 78,0 |
| **Por ponto, com warping** | **80,8** |
| Por ponto, com warping, trocando VGGT-Ω por VGGT | 80,9 |

A última linha importa: **para rastrear**, trocar o VGGT pelo VGGT-Ω não fez diferença. Isso não quer dizer que a base não conte. No CoWTracker original, passar dos vetores convolucionais do CoTracker para os do VGGT levou a mesma medida de 62,9 para 78,0, um salto bem maior que os desta tabela.

!!! note "Quanto disso é o warping?"
    A versão com correlação usa a cabeça do CoTracker3, que muda mais de uma coisa ao mesmo tempo. Em fluxo óptico, o WAFT comparou os dois na **mesma resolução** e eles [empataram](movimento.md#o-que-os-experimentos-mostram). O que está bem sustentado é que warping mais resolução alta, com um token por ponto, funciona melhor que as alternativas testadas.

### Achar a câmera em vídeo com movimento

É a aplicação que junta tudo:

1. rastreia uma grade de pontos;
2. guarda só as observações visíveis;
3. **descarta os pontos que se moveram no mundo**;
4. começa das câmeras do VGGT-Ω e refina com bundle adjustment.

| Pose de câmera, AUC a 3° (média de cinco conjuntos com movimento) | |
|---|---|
| VGGT-Ω, sem ajuste | 55,9 |
| MegaSaM | 77,2 |
| CoWTracker2 e ajuste com todos os pontos | 77,6 |
| **CoWTracker2 e ajuste só com os parados** | **86,8** |

As duas últimas linhas usam as mesmas trajetórias. Os 9,2 pontos vêm só de saber quem deixar de fora. É o exemplo dos 2,8 cm da página de geometria, em escala real.

Se mais da metade dos pontos parece se mover, o método guarda todos, porque já não há um fundo parado confiável.

### Rastrear em 3D

O modelo rastreia em 2D, e a profundidade vem de fora: $X = Z\,K^{-1}[u, v, 1]^\top$. Com a profundidade do modelo ARROW, chega a 40,6 de APD 3D. Com a **profundidade verdadeira**, 80,9. As trajetórias são as mesmas nos dois casos, então o que limita hoje é a profundidade.

### Custo

Uma passada com 125 quadros e 1.000 pontos, em uma H100:

| | CoWTracker | CoWTracker2 |
|---|---|---|
| Base (VGGT ou VGGT-Ω) | 3.742 ms | 3.080 ms |
| Rastreador | 1.133 ms | **351 ms** |
| Memória | 38,2 GiB | 17,2 GiB |

O rastreador ficou 3 vezes mais rápido, mas quase 90% do tempo está na base. Uma base menor é o próximo passo sugerido pelos autores.

## Limites

- **Objetos que se deformam.** O Kubric só tem objetos rígidos, então pessoas e panos são aprendidos por tabela. Treinar com vídeo real, como no CoTracker3, é a saída sugerida.
- **Todos os pixels.** Se a aplicação precisa disso, um rastreador denso continua sendo a escolha natural.
- **3D depende da profundidade**, como visto acima.
- **Licença não comercial** (FAIR Noncommercial Research License). Serve para estudo e pesquisa, não para produto.
- **Artigo recente.** É de dezembro de 2026, e os resultados são dos próprios autores.

## O que levar daqui

- **Guardar a informação bruta abre portas.** O warping deixa a rede decidir o que é útil, inclusive para uma pergunta nova. Para quem só quer a posição, a vantagem principal pode ser o custo.
- **Uma tarefa bem escolhida ensina outra.** Um modelo treinado para câmera e profundidade acabou servindo para dizer quem se move.
- **Uma leitura simples é um bom teste.** Se uma camada linear resolve, a informação já estava lá.

## Fontes

- Lai, Monnier e Vedaldi, [CoWTracker2](https://arxiv.org/abs/2612.37752) (2026), com [página do projeto](https://facebookresearch.github.io/cowtracker2/) e [código](https://github.com/facebookresearch/cowtracker2).
- Lai et al., [CoWTracker](https://arxiv.org/abs/2602.04877) (CVPR 2026).
- Os tamanhos dos tensores foram tirados do código e do apêndice do artigo. O modelo não foi executado para esta página.
