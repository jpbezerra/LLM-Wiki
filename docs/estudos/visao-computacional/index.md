# VISÃO COMPUTACIONAL

Uma imagem é uma grade de números. Visão computacional é o que se faz para tirar dela respostas como "o que é isso", "onde está", "a que distância" e "para onde foi".

## Fundamentos

Leia nesta ordem. Elas servem de base para o resto.

1. [Geometria: da foto ao 3D](geometria.md): câmera, profundidade, paralaxe e bundle adjustment, com contas resolvidas.
2. [Visão clássica: bordas, SIFT e RANSAC](visao-classica.md): achar pontos em duas fotos, casar os pares e jogar fora os errados.
3. [Modelos que enxergam: ViT, DINO e VGGT](modelos-que-enxergam.md): como a imagem vira tokens, como se aprende sem rótulo e como uma rede passou a prever câmera e profundidade.
4. [Imagem e texto: do CLIP aos modelos que conversam](imagem-e-texto.md): buscar, classificar e detectar por texto livre.
5. [Movimento: fluxo óptico e rastreamento](movimento.md): comparar ou buscar, de 1981 a 2026, e o que os experimentos dizem.

## Tarefas

Em qualquer ordem.

- [Detecção de objetos e YOLO](deteccao-yolo.md): achar e nomear objetos com caixas.
- [Rastreamento de objetos](rastreamento-de-objetos.md): dar um número a cada objeto e mantê-lo no vídeo.
- [Segmentação: da U-Net ao SAM 3](segmentacao.md): achar o contorno exato.
- [Profundidade com uma foto só](profundidade-monocular.md): por que é impossível em teoria, por que funciona e quanto confiar.
- [OCR: ler texto em imagens](ocr.md): do cupom fiscal à página inteira, e o perigo do texto inventado.
- [Modelos de difusão](difusao.md): gerar imagens a partir de ruído.
- [NeRF e Gaussian splatting](gaussian-splatting.md): reconstruir uma cena para vê-la de ângulos novos.

## Estudo de caso

- [CoWTracker2 a fundo](cowtracker2.md): um rastreador de pontos de dezembro de 2026 que junta geometria, modelos pré-treinados e movimento. A arquitetura inteira, passo a passo, com o tamanho de cada tensor.

!!! note "O recorte destas páginas"
    O peso maior está em **3D e movimento**. Ficam de fora, por enquanto, imagens médicas, reconhecimento de rosto e pose do corpo.

## Qual ferramenta para qual pergunta

| A pergunta | Tarefa | Ponto de partida |
|---|---|---|
| Estas duas fotos são do mesmo lugar? Como se encaixam? | Casamento de pontos | SIFT com RANSAC, ou LightGlue |
| Quais fotos do acervo mostram "obra com andaime"? | Busca por texto | CLIP ou SigLIP 2 |
| Há um capacete nesta foto? Onde? | Detecção | YOLO |
| Qual é o contorno exato dele? | Segmentação | SAM |
| Onde está *este* objeto nos próximos quadros? | Rastreamento de objeto | SAM 2 ou SAM 3 |
| Quantos carros passaram? Quem é quem no vídeo? | Rastreamento de vários objetos | YOLO com ByteTrack |
| O que está escrito aqui? | OCR | PP-OCR ou PaddleOCR-VL |
| Tenho uma foto só. O que está mais perto? | Profundidade monocular | Depth Anything |
| Para onde foi cada pixel de um quadro ao seguinte? | Fluxo óptico | RAFT ou WAFT |
| Onde está *este ponto* daqui a 100 quadros? | Rastreamento de pontos | CoTracker3 ou CoWTracker2 |
| Onde estava a câmera? A que distância está cada coisa? | Reconstrução | COLMAP, VGGT ou VGGT-Ω |
| Como seria a cena vista de outro lugar? | Síntese de vistas | Gaussian splatting |
| Quero uma imagem que não existe | Geração | Difusão |

As três perguntas sobre "onde está" e "para onde foi" parecem iguais, mas não são. Rastrear um **objeto** diz onde está o carro. Rastrear um **ponto** diz onde está aquele parafuso da roda. O **fluxo óptico** cobre todos os pixels, mas só entre dois quadros próximos.

## Uma cena para todas as contas

A geometria e o estudo de caso usam a mesma cena, com quatro pontos. A câmera anda 10 cm para a direita entre um quadro e outro.

| Ponto | Distância | Está se movendo? |
|---|---|---|
| **A**: parede | 2 m | não |
| **B**: prédio | 20 m | não |
| **C**: carro que acompanha a câmera | 5 m | sim, 10 cm |
| **D**: moto | 5 m | sim, 50 cm |

O ponto C é o interessante: ele se move no mundo e fica **parado na imagem**. Boa parte da dificuldade desta área está em casos assim.

!!! note "O que já está em outras páginas"
    Convolução está em [Redes Neurais](../../faculdade/periodo-7/redes-neurais.md) e em [Deep Learning](../../faculdade/periodo-5/aprendizagem-de-maquina-e-ciencia-de-dados/deep-learning.md). Atenção e Transformer estão em [Transformer e GPT](../llm-do-zero/transformer-gpt-nanogpt.md).
