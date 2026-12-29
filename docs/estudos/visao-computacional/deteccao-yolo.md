# DETECÇÃO DE OBJETOS E YOLO

Detectar é responder duas perguntas ao mesmo tempo: **o que** há na imagem e **onde**. A resposta é uma lista de caixas, cada uma com classe e confiança.

A dificuldade é que o tamanho da lista não é fixo. Uma foto pode ter zero ou duzentos objetos, e uma rede neural gosta de saída de tamanho fixo. A história da área é a história de como contornar isso.

## IoU: quanto duas caixas concordam

$$
\text{IoU} = \frac{\text{área da interseção}}{\text{área da união}}
$$

!!! example "Dois casos"
    Caixas de $40 \times 40$, escritas como $(x_1, y_1, x_2, y_2)$.

    - $(10,10,50,50)$ e $(20,10,60,50)$: interseção $30 \cdot 40 = 1200$, união $1600 + 1600 - 1200 = 2000$. IoU = **0,60**.
    - $(10,10,50,50)$ e $(40,10,80,50)$: interseção $400$, união $2800$. IoU = **0,14**.

    Um deslocamento de 10 pixels em 40 já derruba o IoU para 0,60. Ele é mais severo do que parece.

## Dois estágios: procurar, depois classificar

O **Faster R-CNN** (Ren et al., 2015) divide o trabalho:

1. uma rede propõe regiões que *parecem* ter algo;
2. outra classifica cada região e ajusta a caixa.

Ele popularizou as **âncoras**: em cada posição do mapa há 9 caixas de referência (3 tamanhos × 3 proporções), e a rede prevê só a correção em relação a elas. É preciso, mas o segundo passo se repete para cada região. Com a VGG-16, rodava a 5 quadros por segundo.

## YOLO: olhar uma vez só

O **YOLO** (*You Only Look Once*, Redmon et al., 2015) tratou tudo como uma regressão única, da imagem direto para as caixas:

1. Divide a imagem em uma grade de $S \times S$ células.
2. O objeto pertence à célula em que cai o **centro** dele.
3. Cada célula prevê $B$ caixas, com $x, y, w, h$ e confiança, e as probabilidades das $C$ classes.

$$
S \times S \times (5B + C) = 7 \times 7 \times (5 \cdot 2 + 20) = 7 \times 7 \times 30
$$

Pronto: a saída tem tamanho fixo. A confiança prevista mistura duas coisas, se há objeto e quão boa é a caixa:

$$
\text{confiança} = P(\text{objeto}) \cdot \text{IoU}
$$

No Pascal VOC 2007 fez 63,4 de mAP a **45 quadros por segundo**. Errava mais a posição que os concorrentes, mas confundia menos o fundo com objeto, porque via a imagem inteira.

Os limites vinham do desenho. Cada célula tinha só duas caixas e **uma** classe, então um bando de pássaros pequenos era um problema.

### Dois detalhes da função de perda

- Quase todas as células estão vazias, e o excesso de "não há nada" dominaria o treino. Por isso o erro de caixa vale 5 e o de célula vazia vale 0,5.
- Errar 5 pixels em uma caixa pequena é pior que em uma grande. O YOLO prevê $\sqrt{w}$ e $\sqrt{h}$, o que aumenta o peso relativo das pequenas.

## NMS: limpar as repetidas

Um objeto costuma acender várias previsões. A **supressão de não máximos** (NMS) escolhe:

1. ordena as caixas por confiança;
2. fica com a melhor;
3. apaga as da mesma classe com IoU alto em relação a ela;
4. repete com as que sobraram.

No YOLO original ela rendia só 2 a 3 pontos de mAP, porque a grade já evita boa parte das repetições. Nas versões seguintes, que geram milhares de caixas, virou peça central.

Ela tem dois custos. O tempo varia com o número de caixas, o que atrapalha quem precisa de latência previsível. E há um limite para ajustar: se for baixo, apaga uma pessoa que está ao lado de outra. Se for alto, deixa repetidas.

## Sem NMS: DETR e YOLOv10

O **DETR** (Carion et al., 2020) mudou a pergunta. Um Transformer recebe um número fixo de *consultas* aprendidas, e cada uma responde com um objeto ou com "nada". No treino, um **casamento um para um** liga cada objeto real a uma única previsão, pelo algoritmo húngaro. Quem repete é punido, então o próprio modelo aprende a não repetir. Em relação a um Faster R-CNN do mesmo tamanho, foi melhor em objetos grandes (+7,8 de AP), pior em pequenos (−5,5) e pediu um treino bem mais longo.

O **YOLOv10** (Wang et al., 2024) trouxe a ideia para a família YOLO, com duas cabeças no treino:

- **um para muitos**: várias previsões por objeto, o que dá mais sinal para aprender;
- **um para um**: uma previsão por objeto.

As duas aprendem juntas. No uso, fica só a segunda, e o NMS deixa de ser necessário. No teste com o modelo pequeno, a precisão caiu 0,6 ponto (44,9 para 44,3 de AP) e a latência total foi de 7,07 para 2,44 ms.

## A família hoje

"YOLO" virou nome de família, e não de um projeto. Equipes diferentes assinam versões diferentes, e o número maior não quer dizer continuação do anterior.

| Versão | Quem | O que mudou |
|---|---|---|
| v1 (2015) | Redmon et al. | detecção como regressão única |
| v5 (2020) | Ultralytics | versão em PyTorch, fácil de treinar |
| v8 (2023) | Ultralytics | sem âncoras; caixa e classe em ramos separados |
| v10 (2024) | Tsinghua | treino com duas cabeças, sem NMS |
| 11 (2024) | Ultralytics | mais eficiente, com várias tarefas |
| 26 (jan. 2026) | Ultralytics | saída sem NMS, cabeça mais simples para exportar |

Na documentação da Ultralytics, o YOLO26 tem as duas cabeças. A que dispensa NMS é ligada com `nms=False` e custa de 0,6 a 0,8 ponto de mAP:

| Modelo | mAP 50-95 | mAP sem NMS | CPU (ms) | Parâmetros |
|---|---|---|---|---|
| YOLO26n | 40,9 | 40,1 | 5,5 | 2,4 M |
| YOLO26s | 48,6 | 47,8 | 15,8 | 9,5 M |
| YOLO26m | 53,1 | 52,5 | 47,8 | 20,4 M |
| YOLO26x | 57,5 | 56,9 | 125,8 | 55,7 M |

O tempo de CPU é em um servidor AMD EPYC com 8 núcleos. Em um notebook ou celular será outro.

!!! note "Consulta feita em 28/12/2026"
    O YOLO27 já foi anunciado, mas a documentação ainda dizia que os pesos não estavam disponíveis e recomendava o YOLO26.

!!! warning "Licença"
    O código e os modelos da Ultralytics são **AGPL-3.0**. Usar em produto fechado exige licença comercial. Vale conferir antes de colocar em um sistema da empresa.

## Como ler o mAP

- **Precisão**: das caixas que o modelo deu, quantas estão certas.
- **Revocação**: dos objetos que existiam, quantos ele achou.
- **AP**: a área sob a curva das duas, conforme se varia a confiança mínima. Calcula-se por classe.
- **mAP@50**: a média entre classes, contando como certa a caixa com IoU de pelo menos 0,5.
- **mAP@50-95**: a média com o limite de IoU indo de 0,50 a 0,95. Exige caixa bem encaixada, e por isso os valores são menores.

O 63,4 do YOLO original e o 40,9 do YOLO26n **não são comparáveis**: mudaram o conjunto de dados e a métrica.

## Quando usar

- **Câmera ao vivo, contagem, dispositivo pequeno**: YOLO, no menor tamanho que atenda.
- **Classe que não existe nos conjuntos prontos**: ajuste fino com imagens suas.
- **Achar qualquer coisa descrita em texto**: modelos de vocabulário aberto, como o [OWL-ViT](imagem-e-texto.md#da-imagem-inteira-para-as-regioes) e o [SAM 3](segmentacao.md#sam-3-clicar-virou-descrever).
- **Contar ou seguir objetos no vídeo**: detecção mais [rastreamento](rastreamento-de-objetos.md).
- **Precisa do contorno, e não da caixa**: [segmentação](segmentacao.md).

## Fontes

- [YOLO](https://arxiv.org/abs/1506.02640), [Faster R-CNN](https://arxiv.org/abs/1506.01497), [DETR](https://arxiv.org/abs/2005.12872) e [YOLOv10](https://arxiv.org/abs/2405.14458).
- [Revisão da linha Ultralytics](https://arxiv.org/abs/2510.09653) e documentação do [YOLO26](https://docs.ultralytics.com/models/yolo26/).
