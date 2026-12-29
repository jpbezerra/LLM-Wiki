# RASTREAMENTO DE OBJETOS

Um [detector](deteccao-yolo.md) diz que há três pessoas neste quadro e três no próximo. Não diz **quem é quem**. Rastrear é dar um número a cada objeto e mantê-lo o vídeo inteiro.

Sem isso não dá para contar quantos carros passaram, quanto tempo alguém ficou na fila ou por onde a bola andou.

## Detectar e associar

A receita mais usada se chama *tracking-by-detection*:

```mermaid
flowchart LR
  A[Quadro novo] --> B[Detector]
  B --> C[Caixas]
  D[Trilhas existentes] --> E[Prever onde estarão]
  C --> F[Casar caixas e trilhas]
  E --> F
  F --> G[Atualizar as trilhas]
  G --> D
```

São três peças: **prever**, **casar** e **decidir o que fazer com quem sobrou**.

### Casar: o algoritmo húngaro

Monta-se uma tabela com o [IoU](deteccao-yolo.md#iou-quanto-duas-caixas-concordam) entre cada trilha e cada caixa. Escolher o melhor par de cada trilha, uma por vez, pode dar errado:

!!! example "Por que não pegar o melhor de cada uma"
    | | Caixa 1 | Caixa 2 |
    |---|---|---|
    | Trilha A | 0,60 | 0,50 |
    | Trilha B | 0,55 | 0,05 |

    - **Guloso**: A fica com a caixa 1 (0,60) e sobra 0,05 para B. Total: 0,65.
    - **Húngaro**: A fica com a caixa 2 e B com a caixa 1. Total: $0{,}50 + 0{,}55 = 1{,}05$.

O algoritmo húngaro acha a combinação de maior soma, para todos ao mesmo tempo.

### Prever: o filtro de Kalman

Se a pessoa anda 5 pixels por quadro, compare a caixa nova com o lugar em que ela **deve estar**, e não com o último em que esteve.

O **filtro de Kalman** guarda posição e velocidade, cada uma com a sua incerteza. A cada quadro:

1. **Prevê**: soma a velocidade à posição. A incerteza cresce.
2. **Corrige**: mistura a previsão com a medida, dando mais peso à mais confiável.

$$
x = x_{\text{prev}} + K\,(z - x_{\text{prev}}) \qquad K = \frac{P}{P + R}
$$

$P$ é a incerteza da previsão, $R$ a do detector e $z$ a medida.

!!! example "Uma correção"
    A previsão diz 110 px, com $P = 9$. O detector diz 113 px, com $R = 3$.

    $$
    K = \frac{9}{9 + 3} = 0{,}75 \qquad x = 110 + 0{,}75 \cdot 3 = 112{,}25
    $$

    O detector era mais confiável, então a resposta ficou mais perto dele. Se ele não achar nada, fica só a previsão, e $P$ aumenta.

## Do SORT ao ByteTrack

| Método | O que acrescentou |
|---|---|
| **SORT** (2016) | Kalman, IoU e húngaro. Rápido: 260 quadros por segundo em CPU, sem contar o detector |
| **DeepSORT** (2017) | Um vetor de **aparência** por pessoa, para reconhecer quem sumiu e voltou |
| **ByteTrack** (2021) | Não joga fora as caixas de baixa confiança |
| **OC-SORT** (2022) | Ao reencontrar alguém, corrige a velocidade que derivou durante o sumiço |

O SORT original apagava a trilha assim que ela ficava um quadro sem par. O DeepSORT passou a esperar 30 quadros e, com a aparência, cortou as trocas de número em cerca de 45%.

A sacada do **ByteTrack** é simples. Quando alguém passa atrás de um banco, o detector não perde a pessoa de uma vez: a confiança cai de 0,9 para 0,3. O costume era descartar tudo abaixo de um limite. O ByteTrack casa em duas rodadas:

1. trilhas com as caixas de confiança **alta**;
2. as trilhas que sobraram com as de confiança **baixa**.

Uma caixa fraca que cai bem onde se esperava alguém deve ser esse alguém. Uma caixa fraca longe de tudo é ruído, e vai fora.

## Testando na prática

Escrevi versões mínimas desses rastreadores e simulei duas pessoas andando, 200 vezes cada cena, com ruído nas caixas. A tabela mostra em quantas simulações ninguém trocou de número:

| | Cruzam (5 quadros escondida) | 45 quadros meio escondida | Param e voltam |
|---|---|---|---|
| Só IoU | 0% | 0% | 0% |
| Kalman, espera 1 quadro | 0% | 0% | 0% |
| Kalman, espera 30 | 92,5% | 0% | 0% |
| Kalman, espera 30, duas rodadas (ByteTrack) | 94,5% | **100%** | **0%** |

![Três gráficos da posição de duas pessoas ao longo do tempo: no primeiro uma ganha número novo, no segundo ambas mantêm, no terceiro os números trocam de dono](imagens/rastreamento-ids.webp)

*A cor é o número dado pelo rastreador. Na faixa cinza, uma pessoa esconde a outra.*

- **Cruzar** se resolve com previsão e paciência. As duas coisas são necessárias juntas.
- **Meio escondida por muito tempo** é o caso do ByteTrack: a pessoa nunca deixou de ser detectada, só com confiança baixa.
- **Parar e voltar** derrota todos. O filtro supõe que cada um segue em linha reta, então entrega os números trocados, com total segurança. Nenhuma pista de movimento resolve isso. É preciso olhar a **aparência**.

É uma simulação pequena, feita para isolar cada efeito. Em vídeo real os números serão outros.

## Quando a linha reta não vale

Em rua e estacionamento, quase todo mundo anda reto por alguns quadros. Em dança e esporte, não. O conjunto **DanceTrack** foi feito para isso: pessoas com roupa parecida, em movimento irregular. O mesmo ByteTrack que faz 63 de HOTA em pedestres (MOT17) cai para 47 nele.

Aí entram os rastreadores **de ponta a ponta**, em que a própria rede aprende a dizer quem é quem. O MOTIP2 (outubro de 2026) mostra bem que não há um vencedor único:

| HOTA | Pedestres (MOT17) | Dança (DanceTrack) |
|---|---|---|
| ByteTrack | **63,1** | 47,7 |
| MOTIP2-L | 60,4 | **73,4** |

Onde o movimento é previsível e há pouco dado de treino, a regra simples ainda ganha.

Um terceiro caminho é usar um modelo de vídeo com **memória**, como o [SAM 2 ou o SAM 3](segmentacao.md#sam-2-agora-em-video), que guarda como é cada objeto. Funciona muito bem para poucos objetos, mas é mais pesado. Alguns sistemas de 2026 chamam o SAM só nos trechos em que as pessoas se misturam.

## Objeto ou ponto?

| | Rastrear objeto | [Rastrear ponto](movimento.md) |
|---|---|---|
| Unidade | uma caixa com número | um pixel da superfície |
| Responde | onde está o carro 7 | onde está *este* parafuso da roda |
| Precisa de | detector que conheça a classe | nada, qualquer ponto serve |
| Usa-se em | contagem, segurança, esporte | robótica, efeitos, reconstrução 3D |

## Como se mede

- **MOTA** soma objetos perdidos, alarmes falsos e trocas de número. Como há muito mais erro de detecção que troca, na prática mede quase só o detector.
- **IDF1** olha quanto tempo cada objeto ficou com o número certo.
- **HOTA** (2020) equilibra os dois lados: a média geométrica entre acertar a detecção (DetA) e acertar a associação (AssA). A conta é repetida com vários limites de IoU, e tira-se a média.

$$
\text{HOTA} = \sqrt{\text{DetA} \cdot \text{AssA}}
$$

!!! example "Uma troca no meio do vídeo"
    Um objeto em 100 quadros, sempre detectado. No quadro 50, o rastreador lhe dá outro número.

    - **MOTA**: um erro em 100, ou seja, **0,99**. Parece ótimo.
    - **HOTA**: a detecção é perfeita (DetA = 1), mas cada metade só concorda com metade da trajetória (AssA = 0,5). Dá $\sqrt{0{,}5} =$ **0,71**.

    Para contar pessoas, esse vídeo está errado: contou duas. O HOTA mostra isso, e o MOTA esconde.

## Na prática

1. **Melhore o detector primeiro.** No SORT, só trocar o detector rendeu 18,9 pontos de MOTA. Rastreador nenhum recupera quem não foi detectado.
2. **Comece pelo ByteTrack.** É simples e roda em qualquer lugar.
3. **Some aparência** se as pessoas se cruzam, param ou saem e voltam. Não ajuda com uniforme.
4. **Cuidado com quadros por segundo.** Com poucos, o objeto anda demais entre um e outro, e o IoU zera.
5. **Para contar, use uma linha virtual.** Conte quem a cruza, e não quantos números foram criados.

## Fontes

- Bewley et al., [SORT](https://arxiv.org/abs/1602.00763) (2016); Wojke et al., [DeepSORT](https://arxiv.org/abs/1703.07402) (2017).
- Zhang et al., [ByteTrack](https://arxiv.org/abs/2110.06864) (2021); Cao et al., [OC-SORT](https://arxiv.org/abs/2203.14360) (2022).
- Luiten et al., [HOTA](https://arxiv.org/abs/2009.07736) (2020).
- [MOTIP2](https://arxiv.org/abs/2610.10391) (2026), de onde vêm os números da comparação.
- [*Selective Mask Propagation*](https://arxiv.org/abs/2606.13033) (2026), que chama o SAM só quando precisa.
- As simulações foram feitas para esta página.
