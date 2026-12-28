# MODELOS DE LINGUAGEM E NLP

Um **modelo de linguagem** é uma distribuição de probabilidade sobre sequências de palavras. A tarefa fundamental é estimar a probabilidade de um próximo termo $w_t$ dado o histórico de termos anteriores: $P(w_t \mid w_1, \ldots, w_{t-1})$. O modelo aprende padrões de coocorrência — por exemplo, na frase "O gato subiu no", ele atribui alta probabilidade à palavra "telhado" e baixa a "carro", baseando-se em estatísticas extraídas de corpora textuais.

!!! note "Por que a linguagem é difícil de modelar"
    Dados sequenciais (como linguagem) violam a suposição *i.i.d.* (independente e identicamente distribuído), comum em modelos estatísticos simples. Por isso, modelos de linguagem precisam capturar correlações entre observações próximas **e** distantes na sequência.

## Estratégias de treinamento

Para treinar modelos robustos, usam-se tarefas que forçam o aprendizado de contexto semântico e sintático sem exigir dados rotulados manualmente — ou seja, aprendizado auto-supervisionado.

**Masked Language Modeling (MLM)**: diferente da modelagem tradicional, que prevê a próxima palavra de forma unidirecional, o MLM permite aprendizado **bidirecional**. Oculta-se uma palavra da frase com um token especial `[MASK]`, e o objetivo é prever a palavra original observando todo o contexto — à esquerda e à direita — simultaneamente. Por exemplo, a partir da entrada "O gato `[MASK]` no telhado.", o alvo a prever é "subiu".

??? note "Imagem de referência (exemplo de entrada e alvo do MLM)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20198.webp)

O modelo utiliza informações de "O gato" e "no telhado" para inferir a ação, criando uma representação muito mais rica do que apenas olhar para o passado.

**Next Sentence Prediction (NSP)**: ensina o modelo a entender relacionamentos de longo prazo e coerência entre sentenças, essencial para tarefas como perguntas e respostas. O modelo recebe um par de frases (A, B) e deve classificar a relação como `IsNext` (B segue logicamente A) ou `NotNext` (B é uma frase aleatória, sem conexão com A). Exemplo: A: "O gato dormiu." → B: "Ele estava cansado." (`IsNext`); A: "O gato dormiu." → B: "O presidente viajou." (`NotNext`).

??? note "Imagem de referência (exemplos de pares IsNext / NotNext)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20199.webp)

## Evolução das arquiteturas neurais para texto

| Arquitetura | Como processa o texto | Limitação principal |
|---|---|---|
| **RNNs/LSTMs** | Processam palavras sequencialmente, usando feedback para manter um "estado interno" (memória) | Sofrem com desaparecimento do gradiente em sequências longas |
| **CNNs para texto** | Exploram janelas locais de palavras, capturando padrões semelhantes a n-gramas | Capturam contexto limitado à janela do filtro |
| **Transformers** | Usam mecanismos de atenção para modelar relações globais entre todas as palavras simultaneamente | Custo computacional quadrático no tamanho da sequência |

Transformers são a arquitetura atual de ponta (base do BERT e do GPT), permitindo paralelização massiva e a captura de dependências de longo alcance.

## Word Embeddings (Representações Vetoriais)

A base para o funcionamento dessas redes é transformar palavras (símbolos discretos) em vetores contínuos $v \in \mathbb{R}^d$.

### Word2Vec

Técnica pioneira que aprende embeddings a partir da **hipótese distribucional**: palavras que aparecem em contextos similares possuem significados similares. As palavras são mapeadas em um espaço vetorial onde a proximidade geométrica reflete proximidade semântica, de forma que operações algébricas vetoriais passam a revelar analogias entre conceitos.

**Arquitetura**: é uma rede neural rasa (*shallow*), composta por:

- **Camada de entrada**: representação one-hot da palavra (vetor esparso).
- **Camada oculta (linear)**: não possui função de ativação não linear; a matriz de pesos $W \in \mathbb{R}^{V \times N}$ desta camada contém os próprios embeddings que queremos aprender.
- **Camada de saída (softmax)**: produz uma distribuição de probabilidade sobre todo o vocabulário:

    $$y_k = \frac{\exp(a_k)}{\sum_j \exp(a_j)}$$

    ??? note "Imagem de referência (fórmula do softmax na camada de saída)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20200.webp)

**Variantes de treinamento**: existem duas formas principais de treinar o Word2Vec.

- **CBOW (Continuous Bag of Words)**: tenta prever a palavra central a partir das palavras de contexto (vizinhas).
- **Skip-gram**: faz o inverso — dada a palavra central, tenta prever as palavras do contexto. Tende a funcionar melhor para palavras raras.

### BERT

O Word2Vec tem uma grande limitação: gera embeddings **estáticos**. Por exemplo, a palavra "banco" terá o mesmo vetor na frase "sentei no banco" e em "fui ao banco sacar dinheiro" — mesmo que o significado seja completamente diferente. Modelos de linguagem modernos como o BERT geram embeddings **contextuais**, onde a representação vetorial de "banco" muda dinamicamente dependendo das palavras ao seu redor. O BERT é baseado na arquitetura Transformer.

**Mecanismo de Self-Attention**: é o coração do BERT e do Transformer, permitindo que cada palavra pondere a importância de todas as outras palavras na frase para construir sua própria representação. Para cada palavra $x_i$, o modelo aprende três projeções lineares (matrizes de pesos), gerando três vetores:

- **Query (Q)**: o que a palavra está procurando.
- **Key (K)**: o que a palavra oferece como conteúdo.
- **Value (V)**: o conteúdo informacional da palavra.

**Cálculo da atenção**:

1. **Similaridade**: calcula-se o produto escalar entre $Q_i$ e $K_j$ — um valor alto indica alta relevância (atenção) entre as palavras $i$ e $j$.
2. **Escalonamento e normalização**: o produto é dividido por $\sqrt{d_k}$ para estabilidade dos gradientes, e então passa por uma função Softmax, gerando pesos que somam 1.
3. **Soma ponderada**: o vetor de saída é a soma dos vetores *Value* ($V_j$) ponderados pelos pesos de atenção calculados ($\alpha_{ij}$).

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

Equivalentemente, por palavra: $\text{Output}_i = \sum_j \alpha_{ij}V_j$, onde o peso de atenção é $\alpha_{ij} = \text{softmax}\left(\frac{Q_i\cdot K_j}{\sqrt{d_k}}\right) = \dfrac{\exp(Q_i\cdot K_j/\sqrt{d_k})}{\sum_k \exp(Q_i\cdot K_k/\sqrt{d_k})}$.

??? note "Imagem de referência (fórmulas equivalentes da atenção por palavra)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20201.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20202.webp)

!!! example "Exemplo"
    Na frase "O cliente foi ao banco sacar dinheiro", ao processar "banco", o mecanismo de atenção atribuirá um peso $\alpha$ alto para as palavras "sacar" e "dinheiro", injetando o contexto financeiro na representação final de "banco".
