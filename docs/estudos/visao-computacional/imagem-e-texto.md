# IMAGEM E TEXTO: DO CLIP AOS MODELOS QUE CONVERSAM

Um classificador comum só conhece a lista de categorias do treino. Para acrescentar "capacete amarelo", é preciso juntar fotos, anotar e treinar de novo. Os modelos desta página trocam a lista fixa por **texto livre**.

## A ideia: um espaço só para os dois

São duas redes. Uma transforma a imagem em um vetor, a outra transforma o texto em um vetor do **mesmo tamanho**. O treino faz com que uma foto e a sua legenda caiam perto uma da outra.

```mermaid
flowchart LR
  A[Foto] --> B[Codificador de imagem] --> C[Vetor]
  D[Texto] --> E[Codificador de texto] --> F[Vetor]
  C --> G[Semelhança]
  F --> G
```

A semelhança é o cosseno do ângulo entre os vetores: 1 se apontam para o mesmo lado, 0 se não têm relação.

O **CLIP** (Radford et al., OpenAI, 2021) mostrou que isso funciona em grande escala. O material foram 400 milhões de pares de imagem e texto da internet, sem ninguém anotar categorias.

!!! note "Por que não treinar para escrever a legenda?"
    Os autores tentaram. Prever as palavras exatas é difícil, porque a mesma foto aceita muitas legendas. Perguntar só "qual destes textos combina com esta foto?" é mais fácil. No caminho até ali houve dois ganhos: desistir da ordem das palavras (3 vezes mais rápido) e trocar "escrever" por "escolher" (mais 4 vezes).

## O treino contrastivo

Pega-se um lote com $N$ pares e calcula-se a semelhança de **todas** as fotos com **todos** os textos. Os pares certos ficam na diagonal, e o resto serve de exemplo errado.

![Tabela três por três de semelhanças entre fotos e legendas, com os valores mais altos na diagonal](imagens/clip-matriz.webp)

*Um lote com três pares. Os valores são inventados.*

Com $s_{ij}$ a semelhança entre a foto $i$ e o texto $j$, e $\tau$ a temperatura, a perda por foto é:

$$
L_i = -\log \frac{\exp(s_{ii} / \tau)}{\sum_{j} \exp(s_{ij} / \tau)}
$$

Faz-se o mesmo por coluna (para cada texto, qual é a foto certa?) e tira-se a média.

!!! example "O que a temperatura faz"
    Primeira linha da figura: 0,30, 0,18 e 0,21.

    | | Cachorro | Feijoada | Rua |
    |---|---|---|---|
    | $\tau = 1$ | 36% | 32% | 33% |
    | $\tau = 0{,}01$ | 99,99% | ~0% | 0,01% |

    As semelhanças moram em uma faixa estreita. Sem dividir por um número pequeno, a softmax acha tudo quase igual e o modelo não aprende. O CLIP aprende esse valor durante o treino, com um limite de $1/\tau = 100$.

O lote precisa ser grande, porque é dele que saem os exemplos errados. O CLIP usou 32.768 pares por vez, o que dá mais de 1 bilhão de comparações.

### SigLIP: uma pergunta por par

A softmax obriga cada máquina a conhecer as semelhanças do lote inteiro. O **SigLIP** (Google, 2023) troca a pergunta. Em vez de "qual destes textos é o certo?", pergunta de cada par, separadamente, "combina, sim ou não?":

$$
L = -\frac{1}{N} \sum_{i,j} \log \sigma\big( z_{ij}\,(t\, s_{ij} + b) \big)
$$

$z_{ij}$ vale $+1$ no par certo e $-1$ nos outros. O $b$ começa em $-10$, porque quase todos os pares são errados e o modelo já deve partir dessa suposição.

O treino fica mais leve e depende menos do tamanho do lote. O **SigLIP 2** (2025) somou outras tarefas, como descrever a imagem e adivinhar partes escondidas, para melhorar onde o CLIP é fraco: saber **onde** as coisas estão. Em segmentação, com o modelo congelado, foi de 37,6 para 41,8 de mIoU.

## Classificar sem treinar

Para classificar, escreve-se um texto por categoria e escolhe-se o mais parecido com a foto:

1. "uma foto de um cachorro", "uma foto de um gato", "uma foto de um lobo";
2. cada texto vira um vetor;
3. a foto vira um vetor;
4. vence o texto mais próximo.

Isso se chama *zero-shot*: nenhum exemplo das categorias foi usado para treinar o classificador. O melhor CLIP acertou 76,2% no ImageNet, igual à ResNet-50 original, que foi treinada com 1,28 milhão de fotos anotadas daquele conjunto.

O jeito de escrever importa. Usar "A photo of a {label}." em vez da palavra solta deu +1,3 ponto. Fazer a média de 80 frases deu mais 3,5.

!!! warning "A porcentagem é relativa à lista"
    Uma foto de lobo, com semelhanças inventadas e $1/\tau = 100$:

    | Opções | Cachorro (0,27) | Gato (0,25) | Carro (0,21) | Lobo (0,29) |
    |---|---|---|---|---|
    | Sem "lobo" na lista | **88%** | 12% | 0,2% | — |
    | Com "lobo" | 12% | 2% | ~0% | **87%** |

    O modelo não disse "tenho 88% de certeza de que é um cachorro". Disse "dentre estas três opções, cachorro é a melhor". Se a resposta certa não está na lista, ele escolhe outra com a mesma cara de confiança.

## O que se constrói em cima

| Uso | Como funciona |
|---|---|
| **Buscar foto por texto** | Guarda-se o vetor de cada foto. A pergunta vira um vetor e buscam-se os mais próximos |
| **Achar foto parecida** | O mesmo, com uma foto no lugar da pergunta |
| **Detectar por texto** | O OWL-ViT compara cada *região* com o texto, em vez da imagem inteira |
| **Gerar imagem** | O codificador de texto do CLIP é quem lê o pedido no Stable Diffusion 1 |
| **Conversar sobre a imagem** | O LLaVA entrega os vetores da imagem a um LLM |

A busca é a mesma de um RAG, só que a pergunta é texto e o acervo são imagens.

### Da imagem inteira para as regiões

O CLIP resume a foto em **um** vetor, então sabe que há um cachorro, mas não onde. O **OWL-ViT** (2022) aproveita que, antes do resumo, existe um token por pedaço da imagem:

1. remove-se a etapa que junta tudo em um vetor;
2. de cada token saem uma caixa e um vetor;
3. o vetor é comparado com os textos pedidos.

Ele pede um ajuste fino em dados de detecção, mas depois acha categorias que não estavam nesses dados. Também aceita uma **foto** como pergunta: "ache outros iguais a este". A comparação com os detectores de lista fixa está em [Detecção e YOLO](deteccao-yolo.md), e a versão que devolve o contorno é o [SAM 3](segmentacao.md).

### Da comparação para a conversa

O CLIP só compara: ele não escreve nada. O **LLaVA** (2023) mostrou um jeito simples de ligá-lo a um LLM:

$$
\text{tokens visuais} = W \cdot \text{CLIP}(\text{imagem})
$$

$W$ é uma única camada linear, que traduz cada vetor da imagem para o "idioma" dos vetores de palavra do LLM. Para o LLM, a foto vira mais algumas centenas de palavras no começo da conversa.

O treino tem duas etapas. Na primeira, só $W$ aprende, com cerca de 595 mil pares de foto e legenda. Na segunda, $W$ e o LLM aprendem juntos a seguir instruções. O codificador de imagem fica congelado o tempo todo, então **o que ele não enxerga, o LLM não tem como saber**.

## Onde falha

**Quem fez o quê.** Para o CLIP, "o cavalo come a grama" e "a grama come o cavalo" são quase a mesma coisa. Um estudo de 2022 fez o teste com duas opções, em que chutar dá 50%: ele acertou cerca de 59% nas relações entre objetos e 62% em ligar cada característica ao seu dono. A explicação dos autores é boa: para achar a legenda certa em um lote sorteado, basta saber **quais** coisas aparecem. O treino nunca cobrou a ordem. Colocar legendas embaralhadas de propósito entre os exemplos errados melhorou bastante.

**Contar e distinguir detalhes finos.** O artigo do CLIP admite fraqueza em contar objetos e em separar modelos de carro ou espécies de flor.

**O que não aparece na internet.** Em dígitos escritos à mão (MNIST), o CLIP fez 88%, menos que uma regressão logística sobre os pixels.

**Ler demais.** Colando um papel escrito "iPod" em uma maçã, o modelo respondeu iPod. Quem usa CLIP para filtrar conteúdo precisa saber que texto na imagem engana.

**Vieses.** Os dados da internet vêm sem filtro. Em um teste dos próprios autores com fotos de rostos, em que a lista incluía categorias ofensivas de propósito, 4,9% das fotos caíram em categorias não humanas. Entre pessoas negras, foram cerca de 14%. Acrescentar a categoria "criança" reduziu muito o erro com os mais jovens. Ou seja, **a lista que você escreve também é parte do sistema**.

!!! note "Não compare semelhanças de tipos diferentes"
    Fotos e textos acabam em regiões separadas do espaço, mesmo quando combinam. É a *lacuna entre modalidades*. Na prática, uma semelhança entre foto e texto não se compara com uma entre foto e foto. Cada tipo de busca precisa do seu próprio limiar.

Para ler texto de verdade, e não só reconhecer que há texto, veja [OCR](ocr.md).

## CLIP ou DINO?

Os dois geram vetores a partir de imagens, mas aprenderam coisas diferentes:

| | CLIP e SigLIP | [DINO](modelos-que-enxergam.md) |
|---|---|---|
| Aprendeu com | pares de imagem e texto | só imagens |
| Entende palavras | sim | não, sozinho |
| Bom em | dizer o que é, buscar por texto | dizer onde está, casar partes, profundidade |
| Fraco em | posição e detalhe fino | dar nome às coisas |

Uma legenda diz "cachorro na praia" e nada sobre onde o cachorro termina. Por isso o texto ensina **o quê** melhor do que **onde**.

## Fontes

- Radford et al., [CLIP](https://arxiv.org/abs/2103.00020) (2021).
- Zhai et al., [SigLIP](https://arxiv.org/abs/2303.15343) (2023), e Tschannen et al., [SigLIP 2](https://arxiv.org/abs/2502.14786) (2025).
- Minderer et al., [OWL-ViT](https://arxiv.org/abs/2205.06230) (2022).
- Liu et al., [LLaVA](https://arxiv.org/abs/2304.08485) (2023).
- Yuksekgonul et al., [*When and Why Vision-Language Models Behave like Bags-of-Words*](https://arxiv.org/abs/2210.01936) (2022).
- Liang et al., [*Mind the Gap*](https://arxiv.org/abs/2203.02053) (2022), sobre a lacuna entre modalidades.
- OpenAI, [*Multimodal Neurons*](https://openai.com/index/multimodal-neurons/) (2021), de onde vem o teste da maçã.

**Próxima:** [movimento: fluxo óptico e rastreamento](movimento.md).
