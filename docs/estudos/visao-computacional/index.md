# VISÃO COMPUTACIONAL

Uma imagem é uma grade de números. Visão computacional é o que se faz para tirar dela respostas como "o que é isso", "onde está", "a que distância" e "para onde foi".

As páginas têm duas partes. A primeira é uma trilha, da geometria básica até um artigo de dezembro de 2026. A segunda reúne tarefas que se leem em qualquer ordem.

## Trilha: do pixel ao movimento

1. [Geometria: da foto ao 3D](geometria.md): câmera, profundidade, paralaxe e bundle adjustment, com contas resolvidas.
2. [Modelos que enxergam: ViT, DINO e VGGT](modelos-que-enxergam.md): como a imagem vira tokens, como se aprende sem rótulo e como uma rede passou a prever câmera e profundidade.
3. [Movimento: do fluxo óptico ao warping](movimento.md): Lucas-Kanade, RAFT, CoTracker e WAFT, e o que cada um resolveu.
4. [CoWTracker2 a fundo](cowtracker2.md): a arquitetura inteira, passo a passo, com o tamanho de cada tensor.

## Tarefas

- [Detecção de objetos e YOLO](deteccao-yolo.md): achar e nomear objetos com caixas.
- [Segmentação: da U-Net ao SAM 3](segmentacao.md): achar o contorno exato.
- [Modelos de difusão](difusao.md): gerar imagens a partir de ruído.
- [NeRF e Gaussian splatting](gaussian-splatting.md): reconstruir uma cena para vê-la de ângulos novos.

## Qual ferramenta para qual pergunta

| A pergunta | Tarefa | Ponto de partida |
|---|---|---|
| Há um capacete nesta foto? Onde? | Detecção | YOLO |
| Qual é o contorno exato dele? | Segmentação | SAM |
| Onde está *este* objeto nos próximos quadros? | Rastreamento de objeto | SAM 2 ou SAM 3 |
| Para onde foi cada pixel de um quadro ao seguinte? | Fluxo óptico | RAFT ou WAFT |
| Onde está *este ponto* daqui a 100 quadros? | Rastreamento de pontos | CoTracker3 ou CoWTracker2 |
| Onde estava a câmera? A que distância está cada coisa? | Reconstrução | COLMAP, VGGT ou VGGT-Ω |
| Como seria a cena vista de outro lugar? | Síntese de vistas | Gaussian splatting |
| Quero uma imagem que não existe | Geração | Difusão |

As três perguntas do meio parecem iguais, mas não são. Rastrear um **objeto** diz onde está o carro. Rastrear um **ponto** diz onde está aquele parafuso da roda. O **fluxo óptico** cobre todos os pixels, mas só entre dois quadros próximos.

## Uma cena para todas as contas

As páginas da trilha usam a mesma cena, com quatro pontos. A câmera anda 10 cm para a direita entre um quadro e outro.

| Ponto | Distância | Está se movendo? |
|---|---|---|
| **A**: parede | 2 m | não |
| **B**: prédio | 20 m | não |
| **C**: carro que acompanha a câmera | 5 m | sim, 10 cm |
| **D**: moto | 5 m | sim, 50 cm |

O ponto C é o interessante: ele se move no mundo e fica **parado na imagem**. Boa parte da dificuldade desta área está em casos assim.

!!! note "O que já está em outras páginas"
    Convolução está em [Redes Neurais](../../faculdade/periodo-7/redes-neurais.md) e em [Deep Learning](../../faculdade/periodo-5/aprendizagem-de-maquina-e-ciencia-de-dados/deep-learning.md). Atenção e Transformer estão em [Transformer e GPT](../llm-do-zero/transformer-gpt-nanogpt.md).
