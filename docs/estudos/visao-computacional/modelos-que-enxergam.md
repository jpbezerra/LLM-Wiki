# MODELOS QUE ENXERGAM: VIT, DINO E VGGT

Esta página segue uma linha só: o **ViT** transformou imagem em tokens, o **DINO** ensinou o ViT a enxergar sem rótulos, e o **VGGT** usou os dois para prever geometria. O **VGGT-Ω** fez isso funcionar em escala e em cenas com movimento.

## ViT: a imagem como texto

O Vision Transformer (Dosovitskiy et al., 2020) corta a imagem em quadrados de $P \times P$ pixels, os *patches*, e trata cada um como uma palavra:

1. O patch de $16 \times 16 \times 3$ vira um vetor de 768 números.
2. Uma camada linear leva esse vetor à dimensão do modelo.
3. Soma-se um vetor de posição, porque a atenção não sabe onde cada token estava.
4. Um [Transformer](../llm-do-zero/transformer-gpt-nanogpt.md) comum processa a sequência.

$$
N = \frac{H \cdot W}{P^2}
$$

Uma imagem de $384 \times 640$ com $P = 16$ vira $24 \times 40 = 960$ tokens. Reduzir o patch à metade quadruplica os tokens e multiplica por 16 os pares da atenção.

Junto dos patches entra um token extra, o `[CLS]`, que não corresponde a nenhum pedaço da imagem e serve para resumir o todo.

**O que se perde em relação à CNN.** A convolução já nasce sabendo que vizinhos importam e que um gato é um gato em qualquer canto. O ViT aprende isso com exemplos. Com poucos dados, perde da CNN. Com 14 a 300 milhões de imagens, empatou ou passou à frente.

## DINO: aprender sem rótulo

Rotular imagens é caro, e o rótulo empobrece: uma foto cheia de coisas vira a palavra "cachorro". O DINO (Caron et al., 2021) aprende só com as imagens, com duas redes de arquitetura igual:

```mermaid
flowchart LR
  I[Imagem] --> R1[Recorte pequeno]
  I --> R2[Recorte grande]
  R1 --> S[Aluno]
  R2 --> T[Professor]
  S --> L{As saídas concordam?}
  T --> L
  L -->|gradiente| S
  S -.->|média lenta dos pesos| T
```

O aluno vê um pedaço e precisa dar a mesma resposta que o professor deu vendo quase tudo. Para acertar, precisa entender que aquela orelha faz parte daquele cachorro.

O professor não é treinado. Ele é uma média lenta do próprio aluno, com $\lambda$ entre 0,996 e 1:

$$
\theta_{prof} \leftarrow \lambda\,\theta_{prof} + (1-\lambda)\,\theta_{aluno}
$$

!!! warning "O colapso"
    Existe um jeito trivial de concordar sempre: responder a mesma coisa para tudo. O DINO evita isso com duas forças opostas na saída do professor. A **centralização** impede que uma resposta domine, e a **temperatura baixa** impede o extremo oposto, em que todas as respostas ficam com a mesma probabilidade.

O achado que deu fama ao artigo foi uma surpresa: os mapas de atenção do modelo contornavam os objetos, sem ninguém ter ensinado segmentação.

### DINOv2 e DINOv3

| | DINOv2 (2023) | DINOv3 (2025) |
|---|---|---|
| Maior modelo | 1,1 bilhão de parâmetros | 6,7 bilhões |
| Imagens de treino | 142 milhões, selecionadas | 1,689 bilhão no conjunto principal |
| Tamanho do patch | 14 | 16 |
| Posição | tabela aprendida | RoPE |

O DINOv2 acrescentou um segundo objetivo: esconder patches do aluno e pedir que ele preveja o que o professor viu ali. O primeiro objetivo ensina a imagem inteira, e o segundo ensina cada pedaço.

O DINOv3 encontrou um problema ao treinar por mais tempo. A classificação melhorava sem parar, mas a qualidade de cada patch **piorava** a partir de umas 200 mil iterações. A correção se chama **Gram anchoring**: guarda-se uma versão antiga do modelo, em que os patches ainda eram bons, e exige-se que as **semelhanças entre patches** continuem parecidas com as dela.

$$
\mathcal{L}_{Gram} = \big\lVert X_S X_S^\top - X_G X_G^\top \big\rVert_F^2
$$

$X_S$ traz os patches do aluno e $X_G$ os da versão antiga. Como só os produtos entre patches são comparados, os vetores podem mudar à vontade, desde que a estrutura entre eles se mantenha.

Na prática, usa-se o modelo de 6,7 bilhões para ensinar versões menores. O ViT-L, com 300 milhões, é o que aparece dentro do VGGT-Ω.

### Registradores

Em modelos grandes, cerca de 2% dos patches ficavam estranhos: vetores de norma umas 10 vezes maior, quase sempre em regiões lisas, como o céu. Darcet et al. (2023) mostraram que o modelo estava **reaproveitando patches inúteis como rascunho** para guardar informação global.

A solução foi dar a ele um rascunho de verdade: alguns tokens extras, sem ligação com a imagem, descartados no fim. São os **registradores**. Os artefatos sumiram. A ideia volta logo abaixo, com outro uso.

## VGGT: geometria em uma passada

O processo clássico da [página anterior](geometria.md) casa pontos, triangula e ajusta, com várias etapas que podem falhar. O **DUSt3R** (2023) abriu outro caminho: uma rede recebe duas fotos e devolve um ponto 3D por pixel. Com mais de duas fotos, ainda precisava de uma otimização para juntar os pares.

O **VGGT** (Wang et al., 2025, melhor artigo da CVPR) aceita de uma a centenas de imagens e devolve tudo de uma vez:

- **câmera**: 9 números por imagem (4 de rotação, 3 de posição e 2 de campo de visão);
- **profundidade** de cada pixel;
- **mapa de pontos**, no sistema de coordenadas da primeira câmera;
- **vetores para rastreamento** de pontos.

A arquitetura quase não tem geometria embutida. São 1,2 bilhão de parâmetros, com o DINO na entrada e 24 pares de camadas que se alternam:

- **atenção no quadro**: cada imagem conversa consigo mesma;
- **atenção global**: todas as imagens conversam entre si.

!!! tip "Uma redundância que ajuda"
    Profundidade mais câmera já determinam o mapa de pontos, então prever os três parece desperdício. No treino, porém, pedir tudo junto melhora cada um. No uso, juntar profundidade e câmera dá pontos melhores que a saída direta de pontos.

A geometria clássica não ficou inútil. Usar a saída do VGGT como ponto de partida para o bundle adjustment melhora o resultado: no RealEstate10K, a AUC a 30° vai de 85,3 para 93,5, e o tempo, de 0,2 para 1,8 segundo. A rede dá um bom chute, e a otimização dá o acabamento.

## VGGT-Ω: o que mudou

A atenção global é cara. Com 100 quadros de $384 \times 640$:

| | Tokens por quadro | Tokens no total | Pares comparados |
|---|---|---|---|
| Dentro do quadro | 977 | 97.700 | 95 milhões |
| Global | 977 | 97.700 | 9,5 bilhões |
| Só registradores e câmera | 17 | 1.700 | 2,9 milhões |

Os 977 são 960 patches, 1 token de câmera e 16 registradores.

![Três matrizes de atenção para quatro quadros: dentro do quadro ocupa só a diagonal, global ocupa tudo e só registradores ocupa pequenos blocos](imagens/tres-tipos-de-atencao.webp)

*Quem conversa com quem, em um exemplo reduzido com 4 quadros de 8 tokens, dos quais 2 são registradores.*

O VGGT-Ω (Wang et al., CVPR 2026) troca uma parte das camadas globais por **atenção entre registradores**. Os 16 registradores de cada quadro juntam o que importa ali, trocam entre si o que descobriram e devolvem aos patches na camada seguinte, dentro do quadro. Funcionam como representantes de turma em uma reunião.

Trocar 25% das camadas quase não custa precisão. O erro de ponto vai de 0,071 para 0,073. Trocar **todas** derruba o custo a 6%, mas a qualidade volta ao nível do VGGT original.

As outras mudanças:

- **Uma cabeça densa em vez de várias.** O modelo prevê só câmera e profundidade. Pontos e correspondências continuam cobrados no treino, mas pela função de perda.
- **Sem as convoluções caras de alta resolução.** Com as três mudanças, o treino usa cerca de 70% menos memória de GPU que o VGGT.
- **15 vezes mais dados com supervisão**: cerca de 4 milhões de cenas. Uma parte foi filtrada de uns 40 milhões de vídeos da internet, e perto de um terço dessas tem movimento.
- **18 milhões de vídeos sem rótulo**, em uma etapa no estilo aluno e professor. O ganho foi pequeno: de 0,073 para 0,070.

O resultado central é que **a qualidade cresce de forma previsível com o tamanho**, como nos modelos de linguagem. O erro de ponto cai de 0,275 para 0,073 conforme dados e modelo crescem.

| Câmera no Sintel (cenas com movimento) | AUC a 3° | AUC a 30° |
|---|---|---|
| DA3 | 16,2 | 52,7 |
| MegaSaM | 22,5 | 58,3 |
| VGGT-Ω, 10 bilhões de parâmetros | **40,0** | **79,1** |

!!! warning "Limites declarados pelos autores"
    Borrão de movimento forte, mudança brusca de campo de visão e lentes muito distorcidas ainda atrapalham. Quando as condições são boas, o bundle adjustment continua mais preciso.

    Outro cuidado: o artigo do [CoWTracker2](cowtracker2.md) relata números diferentes para os mesmos métodos no Sintel. Compare só dentro da mesma tabela.

## DPT: de tokens para pixels

O Transformer devolve um vetor a cada 16 pixels. Para prever algo por pixel, é preciso recuperar a resolução. O **DPT** (Ranftl et al., 2021) faz isso em três passos:

1. pega os tokens de quatro profundidades da rede, por exemplo as camadas 5, 12, 18 e 24;
2. remonta cada conjunto como uma imagem, com as camadas rasas em resolução maior e as profundas em resolução menor;
3. funde tudo aos poucos com convoluções, da mais grosseira para a mais fina.

As camadas rasas trazem detalhe e as profundas trazem significado. É a mesma ideia da [U-Net](segmentacao.md).

## Usar o modelo sem usar a resposta

Um modelo que aprendeu a prever câmera e profundidade carrega, nos seus vetores internos, o que distingue "a câmera andou" de "o objeto andou". Dá para jogar fora as respostas finais e aproveitar só esses vetores. O próprio artigo do VGGT já fazia isso para melhorar um rastreador, e o [CoWTracker2](cowtracker2.md) leva a ideia adiante. A mesma lógica vale para o DINO, que serve de base para segmentar, estimar profundidade e casar pontos sem ser retreinado.

## Fontes

- [ViT](https://arxiv.org/abs/2010.11929), [DINO](https://arxiv.org/abs/2104.14294), [DINOv2](https://arxiv.org/abs/2304.07193), [DINOv3](https://arxiv.org/abs/2508.10104) e [registradores](https://arxiv.org/abs/2309.16588).
- [DUSt3R](https://arxiv.org/abs/2312.14132), [VGGT](https://arxiv.org/abs/2503.11651), [VGGT-Ω](https://arxiv.org/abs/2605.15195) e [DPT](https://arxiv.org/abs/2103.13413).
- A contagem de tokens vem do código do VGGT-Ω incluído no [repositório do CoWTracker2](https://github.com/facebookresearch/cowtracker2). Nele, 5 das 24 camadas entre quadros usam só registradores e câmera. O artigo arredonda para 25%.

**Próxima:** [movimento: fluxo óptico e rastreamento](movimento.md).
