# MOVIMENTO: FLUXO ÓPTICO E RASTREAMENTO

Para onde foi este ponto? A pergunta tem mais de 40 anos. Esta página mostra as duas famílias de resposta, **comparar** (correlação) e **buscar** (warping), e o que os experimentos dizem sobre cada uma.

## Dois problemas parecidos

| | Fluxo óptico | Rastreamento de pontos |
|---|---|---|
| Entre | dois quadros próximos | todos os quadros do vídeo |
| Cobre | todos os pixels | os pontos escolhidos, ou todos |
| Quando o ponto some | não trata | precisa dizer que sumiu e reencontrá-lo |
| Nome em inglês | *optical flow* | *track any point* (TAP) |

Encadear fluxos de quadro em quadro parece resolver o segundo, mas os erros se somam (deriva), e o ponto se perde na primeira vez que passa atrás de algo.

## A base: brilho constante

Os métodos clássicos partem de uma hipótese: o ponto muda de lugar, mas não de cor. Se ele andou $(d_x, d_y)$:

$$
I_x\,d_x + I_y\,d_y + I_t = 0
$$

$I_x$ e $I_y$ dizem como o brilho varia no espaço, e $I_t$ como varia no tempo. É **uma** equação com **duas** incógnitas. Olhando por um furinho uma linha que se move, só se percebe o movimento perpendicular a ela. Esse é o *problema da abertura*.

**Lucas e Kanade (1981)** resolvem supondo que uma janelinha inteira anda junto. São muitas equações para as mesmas duas incógnitas, resolvidas por mínimos quadrados. Em uma dimensão, com $G$ a primeira imagem, $F$ a segunda, $F'$ o gradiente de $F$ e $h$ o deslocamento, de modo que $F(x + h) \approx G(x)$:

$$
h \approx \frac{\sum F'\,(G - F)}{\sum F'^{\,2}}
$$

!!! example "Três pixels"
    Gradientes $F' = (2;\ 1;\ 0)$ e diferenças $G - F = (3;\ 1{,}5;\ 0)$:

    $$
    h = \frac{2 \cdot 3 + 1 \cdot 1{,}5 + 0}{4 + 1 + 0} = 1{,}5
    $$

    O terceiro pixel, em região lisa, não ajuda em nada. Por isso parede branca é difícil de rastrear em qualquer método.

Como a aproximação só vale para deslocamentos pequenos, o método repete:

1. chuta o deslocamento;
2. **busca a segunda imagem na posição chutada**;
3. mede o que sobrou de diferença;
4. corrige o chute e volta ao passo 2.

O passo 2 é o ***warping***.

Se o movimento é grande, o método pode parar no lugar errado. Os autores já davam a saída: começar com a imagem borrada e pequena, onde o deslocamento também fica pequeno, e refinar nas versões maiores. Quase todo método posterior usa alguma forma dessa **pirâmide**.

## A era da correlação: RAFT

Redes neurais trocaram "mesma cor" por "vetores parecidos". O **RAFT** (Teed e Deng, 2020) definiu o formato que quase todos seguiram:

1. Uma rede extrai um vetor por posição, a 1/8 da resolução.
2. Calcula-se a semelhança entre **todos** os pares de posições das duas imagens:

    $$
    C_{ijkl} = \sum_h F_1[i,j,h]\; F_2[k,l,h]
    $$

3. Uma rede recorrente começa com deslocamento zero. A cada iteração, consulta uma janela de $C$ em volta da estimativa atual e soma uma correção.

A tabela $C$ é o **volume de correlação**. Ela funciona bem, mas é grande: em uma imagem de $384 \times 640$ são $48 \times 80 = 3.840$ posições de cada lado, ou seja, 14,7 milhões de notas. Por isso se trabalha em baixa resolução, e as bordas finas se perdem.

## Rastrear juntos: a linha do CoTracker

Os primeiros rastreadores neurais seguiam cada ponto sozinho. O **CoTracker** (Karaev et al., 2023) partiu de uma observação simples: pontos do mesmo objeto se movem juntos. Se 9 de 10 pontos do carro continuam visíveis, dá para saber onde está o décimo.

A arquitetura monta uma grade de tokens, com pontos em um eixo e quadros no outro, e alterna duas atenções:

- **no tempo**: cada ponto olha a própria trajetória;
- **entre pontos**: os pontos de um mesmo quadro se olham.

Separar os dois eixos troca o custo $O(N^2T^2)$ por algo da ordem de $O(N^2T + NT^2)$.

Vieram daí duas ideias que o CoWTracker2 herda:

- **pontos de apoio**: rastrear pontos extras em volta do que interessa, só para dar contexto, e descartar o resultado;
- **janelas deslizantes**, para vídeos longos.

O **CoTracker3** (2024) atacou os dados. Quase todos treinavam com vídeo sintético, porque anotar pontos à mão é caro: no TAP-Vid, um vídeo de 10 segundos levava cerca de 3,3 horas. Ele usa rastreadores prontos como professores para criar rótulos em vídeos reais e, com 15 mil vídeos, superou um método que tinha usado 15 milhões.

## A volta do warping: WAFT

O **WAFT** (Wang e Deng, 2025) questionou o que parecia obrigatório. Em vez de comparar o ponto com uma vizinhança e guardar as notas, ele **busca o vetor na posição estimada** e o entrega inteiro à rede:

$$
g = F_2\big(p + u\big)
$$

![À esquerda, a correlação compara com 49 posições e guarda 49 notas; à direita, o warping busca um vetor inteiro de 64 números em uma única posição](imagens/correlacao-e-warping.webp)

*Correlação e warping em uma iteração.*

A posição $p + u$ quase nunca cai em um pixel exato, então o vetor é interpolado entre os vizinhos. Em uma dimensão, na posição 10,25:

$$
F(10{,}25) = 0{,}75\,F[10] + 0{,}25\,F[11]
$$

A interpolação é diferenciável, o que permite treinar tudo junto.

### O que a correlação esconde

!!! example "Duas respostas que a nota não distingue"
    O ponto original tem o vetor $(3, 1)$. Há dois candidatos no quadro seguinte:

    | Candidato | Vetor | Produto escalar |
    |---|---|---|
    | 1 | $(1, 3)$ | $3 \cdot 1 + 1 \cdot 3 = 6$ |
    | 2 | $(2, 0)$ | $3 \cdot 2 + 1 \cdot 0 = 6$ |

    A correlação passa adiante "6" e "6". O warping passa os dois vetores, e a rede vê que são coisas diferentes.

| | Correlação | Warping |
|---|---|---|
| Olha por iteração | uma janela | uma posição |
| Passa adiante | notas de semelhança | o vetor completo |
| Memória | cresce com a janela e a resolução | pequena |
| Resolução prática | 1/8 | 1/2 |
| Se o chute está longe | a janela pode alcançar | depende do contexto |

A última linha é, em tese, o ponto fraco do warping: se o chute está longe, o vetor buscado não diz para que lado ir. O WAFT compensa com um Transformer, em que a atenção leva informação de pontos bem resolvidos para os perdidos.

### O que os experimentos mostram

A história não é "warping ganhou". Três resultados ajudam a separar as coisas:

- **Em 2020, o warping perdia feio.** O próprio artigo do RAFT testou trocar a correlação por warping. No KITTI, os erros grandes subiram de 19,8% para 32,1% dos pixels.
- **A rede que atualiza decide o jogo.** No WAFT, trocar o Transformer por uma rede convolucional leva o erro no Sintel de 1,18 para 7,23 pixels. É a explicação que os autores dão para o warping ter saído de moda por volta de 2017.
- **Na mesma resolução, os dois empatam.** A 1/8, o WAFT com correlação e com warping dá resultados parecidos: 1,10 e 1,15 de erro no Sintel, 1,74% e 1,82% no Spring. A correlação gasta 2,2 vezes mais memória de treino (21,2 contra 9,5 GiB).

A leitura mais segura é que o warping ganha sobretudo por ser **barato**, o que permite trabalhar em resolução maior. O vetor completo é uma vantagem possível, e o exemplo acima mostra por quê, mas nesse teste ela não apareceu na precisão do fluxo.

## CoWTracker: warping no vídeo inteiro

O **CoWTracker** (Lai et al., CVPR 2026) levou o warping do WAFT ao rastreamento longo e juntou a atenção no tempo e entre pontos do CoTracker. Os vetores vêm do VGGT, em vez de uma rede treinada do zero.

Contra o esperado, foi bem em movimento grande: na faixa de maior deslocamento do Sintel, errou cerca de 46% menos que o SEA-RAFT, que usa correlação. Os dois diferem também na base e nos dados, então o ganho não é só do warping.

Ele é **denso**: rastreia todos os pixels de um quadro. Para caber na memória, cada token representa um bloco de $8 \times 8$ pixels. Se o bloco cai em uma borda, metade no carro e metade na rua, os 64 pixels dividem um token só para dois movimentos diferentes.

## A linha do tempo

| Ano | Método | O que trouxe | O que ficou faltando |
|---|---|---|---|
| 1981 | Lucas-Kanade | chutar, buscar e corrigir | exige um bom chute inicial |
| 2020 | RAFT | correlação de todos com todos | caro, baixa resolução |
| 2022 | TAP-Vid | definiu a tarefa e as métricas | dados reais são poucos |
| 2023 | CoTracker | pontos rastreados em conjunto | ainda usa correlação |
| 2024 | CoTracker3 | treino com vídeo real sem anotação | idem |
| 2025 | WAFT | warping sem correlação | só dois quadros |
| 2026 | CoWTracker | warping no vídeo inteiro | um token para 64 pixels |
| 2026 | [CoWTracker2](cowtracker2.md) | um token por ponto, e quem se moveu no mundo | próxima página |

## Outros caminhos

Correlação e warping não são as únicas respostas:

- **Direto, sem iterar**: uma rede grande vê os dois quadros e devolve o fluxo de uma vez. É simples, mas em geral pede muito mais computação para a mesma precisão.
- **Detectar e associar**: para seguir *objetos*, roda-se um [detector](deteccao-yolo.md) em cada quadro e ligam-se as caixas por posição e aparência. É o que mais se usa para contar carros e pessoas. Tem [página própria](rastreamento-de-objetos.md).
- **Memória de máscaras**: o [SAM 2](segmentacao.md#sam-2-agora-em-video).
- **Reconstruir a cena em 4D**: modelos recentes preveem de uma vez a geometria e como ela muda no tempo, e a trajetória sai como consequência.

## Como se mede

As métricas vêm do TAP-Vid, com o vídeo redimensionado para $256 \times 256$:

- **$\delta_{avg}$**: fração dos pontos visíveis que caíram a menos de 1, 2, 4, 8 e 16 pixels do lugar certo, na média dos cinco limites.
- **OA** (*occlusion accuracy*): acerto em dizer se o ponto está visível.
- **AJ** (*average Jaccard*): junta as duas coisas. É a mais exigente.

$$
J = \frac{VP}{VP + FP + FN}
$$

!!! example "Um Jaccard na mão"
    Dez pontos visíveis, com limite de 4 px. O modelo:

    - acerta 8 (VP = 8);
    - diz que 1 está visível, mas a 20 px do lugar. Conta **duas vezes**: é um falso positivo e também um ponto visível que faltou (FP = 1, FN = 1);
    - diz que 1 está escondido (FN = 1).

    $$
    J = \frac{8}{8 + 1 + 2} = 0{,}73
    $$

    A fração de posições certas é 0,80 se a do ponto dado como escondido estiver errada, e 0,90 se estiver certa. O Jaccard é mais baixo porque pune também o erro de visibilidade. O AJ é a média de $J$ nos cinco limites.

## Fontes

- Lucas e Kanade, [*An Iterative Image Registration Technique with an Application to Stereo Vision*](https://www.cs.princeton.edu/courses/archive/fall19/cos429/papers/lucas_kanade.pdf) (1981).
- [RAFT](https://arxiv.org/abs/2003.12039), [TAP-Vid](https://arxiv.org/abs/2211.03726), [CoTracker](https://arxiv.org/abs/2307.07635), [CoTracker3](https://arxiv.org/abs/2410.11831), [WAFT](https://arxiv.org/abs/2506.21526) e [CoWTracker](https://arxiv.org/abs/2602.04877).

**Para ver tudo isso junto em um modelo:** [CoWTracker2 a fundo](cowtracker2.md).
