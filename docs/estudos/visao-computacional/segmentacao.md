# SEGMENTAÇÃO: DA U-NET AO SAM 3

Segmentar é decidir, para **cada pixel**, a que ele pertence. A [detecção](deteccao-yolo.md) dá uma caixa. A segmentação dá o contorno.

## Três perguntas diferentes

![Uma imagem com dois cães juntos: na semântica os dois viram uma mancha só, na de instância cada um tem uma cor e na panóptica o fundo também é rotulado](imagens/tipos-de-segmentacao.webp)

*A mesma imagem nos três tipos.*

- **Semântica**: que classe é este pixel? Dois cães encostados viram uma mancha só.
- **De instância**: a qual objeto ele pertence? Cada cão tem sua máscara, e o fundo fica sem resposta.
- **Panóptica**: as duas coisas. Todo pixel tem classe, e os objetos contáveis são separados.

## O dilema do tamanho

Para saber **o que** é, a rede precisa ver uma área grande, e por isso vai reduzindo a imagem. Para saber **onde** é a borda, precisa de resolução. Uma coisa atrapalha a outra.

A **FCN** (Long et al., 2014) deu o primeiro passo: trocou as camadas totalmente conectadas do fim de uma rede de classificação por convoluções. A saída deixou de ser um rótulo e virou um mapa de rótulos. O mapa saía 32 vezes menor que a imagem, e somar informação de camadas anteriores reduziu esse fator para 16 e depois 8.

## U-Net: descer, subir e lembrar

A **U-Net** (Ronneberger et al., 2015) levou a ideia até o fim e virou o desenho padrão:

```mermaid
flowchart LR
  E1[Alta resolução] --> E2[Média] --> E3[Baixa: sabe o quê]
  E3 --> D2[Média] --> D1[Alta: sabe onde]
  E2 -.->|atalho| D2
  E1 -.->|atalho| D1
```

- **Descida**: duas convoluções e uma redução pela metade, dobrando os canais.
- **Subida**: o caminho inverso, até a resolução original.
- **Atalhos**: em cada nível, o mapa da descida é **colado** ao da subida.

Sem os atalhos, a subida teria de adivinhar as bordas a partir de um resumo minúsculo. Com eles, recebe o detalhe de volta.

O artigo tratava de células em microscópio, com 20 a 35 imagens anotadas por tarefa. Dois truques fizeram diferença: deformar as imagens de treino para multiplicar os exemplos e dar **peso maior aos pixels entre células vizinhas**, para a rede aprender a separá-las.

A U-Net foi muito além da medicina. É a rede dos primeiros [modelos de difusão](difusao.md), e o DPT usado no [CoWTracker2](cowtracker2.md) segue o mesmo princípio.

## Mask R-CNN: uma máscara por objeto

O **Mask R-CNN** (He et al., 2017) pegou o Faster R-CNN e acrescentou um ramo. Para cada região encontrada, uma pequena rede prevê também uma máscara.

A contribuição que ficou é o **RoIAlign**. Para recortar a região do mapa de características, o método antigo arredondava as coordenadas. Para classificar, tanto faz. Para máscara, o arredondamento desalinha tudo. O RoIAlign lê o valor na posição exata, por interpolação, e melhorou a precisão das máscaras em 10% a 50%, em termos relativos.

!!! tip "A mesma operação, de novo"
    Ler um mapa em posição fracionária por interpolação é também o que faz o [warping](movimento.md#a-volta-do-warping-waft).

## SAM: segmentar qualquer coisa

Até aqui, cada modelo conhecia uma lista fixa de classes. O **SAM** (Kirillov et al., 2023) trocou a pergunta: em vez de "que classe é?", passou a ser "**qual é o objeto aqui?**", com um clique ou uma caixa como dica.

| Peça | O que faz | Custo |
|---|---|---|
| Codificador de imagem (ViT) | resume a imagem | alto, uma vez por imagem |
| Codificador de dica | transforma clique ou caixa em vetor | mínimo |
| Decodificador | cruza os dois e gera a máscara | cerca de 50 ms no navegador, em CPU |

Como a parte cara roda uma vez, dá para clicar à vontade.

**Um clique é ambíguo.** Clicar na camisa pode querer dizer a camisa, a pessoa ou o grupo. O SAM devolve **três máscaras** com uma nota para cada. No treino, só a melhor das três é corrigida, o que evita que o modelo aprenda uma média borrada.

**Os dados vieram do próprio modelo**, em três fases: pessoas anotando com ajuda do SAM, depois só o que ele deixava passar e, por fim, tudo automático. O resultado foi 1,1 bilhão de máscaras em 11 milhões de imagens, 99,1% delas geradas sem ninguém tocar. Em uma amostra corrigida por profissionais, 94% tinham IoU acima de 0,90 com a versão corrigida.

## SAM 2: agora em vídeo

O **SAM 2** (Ravi et al., 2024) processa um quadro por vez e guarda uma **memória** com:

- os últimos quadros e as máscaras previstas neles;
- os quadros em que o usuário deu alguma dica;
- vetores curtos que resumem o objeto.

Cada quadro novo consulta essa memória antes de gerar a máscara. Uma saída extra diz se o objeto está presente, porque ele pode ter saído de cena. Segundo os autores, precisa de 3 vezes menos interações em vídeo que os métodos anteriores e é 6 vezes mais rápido que o SAM em imagem.

## SAM 3: clicar virou descrever

O **SAM 3** (2025) aceita um **conceito**: "ônibus escolar amarelo", ou um exemplo marcado na imagem. Ele devolve **todas** as ocorrências, cada uma com sua máscara e identidade, e as segue no vídeo.

Por dentro, junta um detector no estilo [DETR](deteccao-yolo.md#sem-nms-detr-e-yolov10) e o rastreador do SAM 2, sobre a mesma base. A novidade é o **token de presença**, que separa duas perguntas:

$$
\text{nota} = P(\text{o conceito está na imagem}) \times P(\text{é este objeto} \mid \text{está})
$$

Assim, cada consulta cuida só de localizar, e a decisão global fica em outro lugar. Isso reduz o erro de achar algo parecido quando o objeto pedido nem está na cena.

No teste principal dos autores, mais que dobrou a nota do melhor concorrente e chegou a **74% do desempenho humano** estimado. Termos muito especializados ainda pedem ajuste fino.

## SAM 2 ou rastreador de pontos?

| | SAM 2 | [CoWTracker2](cowtracker2.md) |
|---|---|---|
| Segue | o contorno do objeto | pontos exatos |
| Sabe que é o mesmo objeto | sim | não, só pontos |
| Sabe que é o mesmo parafuso | não | sim |
| Serve para | recortar, contar, borrar | medir movimento, achar a câmera |

Um pneu girando mostra a diferença: a máscara fica igual enquanto cada ponto dá uma volta completa.

Para seguir muitos objetos ao mesmo tempo, com um número para cada um, veja [rastreamento de objetos](rastreamento-de-objetos.md).

## Como se mede

- **IoU** entre a máscara prevista e a real. O *mIoU* é a média entre classes.
- **Dice**, comum em medicina:

$$
\text{Dice} = \frac{2\,|A \cap B|}{|A| + |B|} = \frac{2\,\text{IoU}}{1 + \text{IoU}}
$$

Um IoU de 0,60 equivale a um Dice de 0,75. O Dice é sempre maior ou igual, então confira qual dos dois está sendo relatado antes de comparar artigos.

!!! warning "Acurácia por pixel engana"
    Se um tumor ocupa 1% da imagem, dizer "não há tumor" acerta 99% dos pixels. O IoU dessa resposta para o tumor é zero.

## Fontes

- [FCN](https://arxiv.org/abs/1411.4038), [U-Net](https://arxiv.org/abs/1505.04597) e [Mask R-CNN](https://arxiv.org/abs/1703.06870).
- [SAM](https://arxiv.org/abs/2304.02643), [SAM 2](https://arxiv.org/abs/2408.00714) e [SAM 3](https://arxiv.org/abs/2511.16719).
