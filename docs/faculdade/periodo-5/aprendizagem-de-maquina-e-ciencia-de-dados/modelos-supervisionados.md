# MODELOS SUPERVISIONADOS

## Regressão Linear

Formalmente, dado um conjunto de dados $\{(\mathbf{x}_i, y_i)\}_{i=1}^n$, com preditores $\mathbf{x}_i \in \mathbb{R}^p$ e um atributo-alvo $y_i \in \mathbb{R}$, o objetivo é encontrar uma função $f: \mathbb{R}^p \to \mathbb{R}$ que minimize:

$$\min_{f \in \mathcal{F}} \sum_{i=1}^n L(y_i, f(\mathbf{x}_i))$$

onde $\mathcal{F}$ é o conjunto de funções candidatas, e $L$ é uma função de perda (*loss*) que mede o erro de predição (ex: erro quadrado).

??? note "Imagem de referência (formulação geral do problema de regressão)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2032.webp)

A Regressão Linear é uma técnica estatística que modela o relacionamento entre uma variável dependente e uma ou mais variáveis independentes, assumindo que esse relacionamento é aproximadamente linear. É usada tanto para predição quanto para entender a influência dos preditores sobre a variável resposta.

!!! tip "Por que começar por aqui?"
    - **Simples e interpretável**: fácil de entender e explicar — os coeficientes refletem diretamente a importância dos preditores.
    - **Rápida e eficiente**: treina rapidamente, mesmo em conjuntos de dados grandes.
    - **Bom baseline**: ponto de partida natural para comparar modelos mais complexos.
    - **Extensível**: pode incorporar termos polinomiais, interações e regularização.
    - **Suporta inferência estatística**: permite construir intervalos de confiança e outras análises formais.

O atributo-alvo $y$ é modelado como uma função linear de $p$ variáveis de entrada:

$$y_i = \beta_0 + \beta_1 x_{i1} + \beta_2 x_{i2} + \cdots + \beta_p x_{ip} + \varepsilon_i, \quad i = 1, 2, \ldots, n$$

onde $y_i$ é o valor-alvo da observação $i$, $x_{ij}$ é o valor do preditor $j$ na observação $i$, $\beta_0$ é o intercepto, $\beta_1, \ldots, \beta_p$ são os coeficientes do modelo, e $\varepsilon_i$ é o termo de erro.

??? note "Imagem de referência (equação da regressão linear múltipla)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2033.webp)

Em notação matricial: a matriz $X \in \mathbb{R}^{n \times p}$ (onde $n$ é o número de observações e $p$ o número de preditores, incluindo o intercepto), o vetor-alvo $y \in \mathbb{R}^n$ e o vetor de coeficientes $\beta \in \mathbb{R}^p$ compõem o modelo linear:

$$y = X\beta + \varepsilon$$

onde $\varepsilon$ é o termo de erros, e $X\beta$ é a saída predita.

??? note "Imagem de referência (formulação matricial do modelo linear)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2034.webp)

Onde $X$ é a matriz de preditores. O objetivo é encontrar o vetor de coeficientes $\beta$ que minimiza a **soma dos resíduos quadrados** (*Residual Sum of Squares* — RSS), a medida estatística da diferença entre os valores reais (observados) e os previstos pelo modelo.

$$RSS(\beta) = \|y - X\beta\|^2 = (y - X\beta)^\top (y - X\beta)$$

??? note "Imagem de referência (fórmula do RSS)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2035.webp)

### OLS (Ordinary Least Squares)

O objetivo do OLS é encontrar o vetor $\beta$ que minimiza o RSS. Ele possui uma solução **analítica** (fechada), o que evita iterações e o torna eficiente para conjuntos pequenos a médios. Em contrapartida, é sensível a outliers, requer a inversão da matriz $X^TX$ — custosa computacionalmente e potencialmente instável, especialmente com atributos correlacionados — e não escala bem para big data.

A derivação da solução fechada segue quatro passos:

**Passo 1 — Expandir a função objetivo:**

$$RSS(\beta) = (y-X\beta)^\top(y-X\beta) = y^\top y - 2\beta^\top X^\top y + \beta^\top X^\top X \beta$$

**Passo 2 — Derivar com respeito a $\beta$:**

$$\frac{d}{d\beta}RSS(\beta) = -2X^\top y + 2X^\top X \beta$$

??? note "Imagem de referência (passos 1 e 2 da derivação do OLS)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2036.webp)

**Passo 3 — Igualar a derivada a zero e resolver:**

$$-2X^\top y + 2X^\top X\beta = 0 \;\Rightarrow\; X^\top X \beta = X^\top y$$

**Passo 4 (solução final) — Resolver para $\hat\beta$:**

$$\hat\beta = (X^\top X)^{-1} X^\top y$$

??? note "Imagem de referência (passos 3 e 4 — solução fechada do OLS)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2037.webp)

??? note "Imagem de referência (exemplo de regressão linear com ruído, ajustada via scikit-learn)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2038.webp)

#### Regularização

O OLS pode apresentar desempenho insatisfatório quando os preditores são altamente correlacionados (multicolinearidade), quando o número de variáveis $p$ está próximo de ou é maior que o número de observações $n$, e quando ocorre overfitting em contextos de alta dimensionalidade. A regularização resolve esses problemas adicionando um termo de penalidade à função de perda.

- **Ridge Regression (regularização L2)**: adiciona uma penalidade L2, reduzindo os coeficientes para melhorar a capacidade de generalização. Indicada quando há multicolinearidade ou quando se espera que todas as variáveis tenham alguma influência. Melhora a estabilidade e introduz viés para reduzir a variância, mas nunca zera os coeficientes exatamente.

    Na regressão linear padrão, minimiza-se a soma dos erros quadrados:

    $$\min_\beta \sum_{i=1}^n \left(y_i - \beta_0 - \sum_{j=1}^p \beta_j x_{ij}\right)^2$$

    A regressão Ridge modifica a função, adicionando um termo de regularização (com $\lambda \geq 0$ o parâmetro de regularização):

    $$\min_\beta \sum_{i=1}^n \left(y_i - \beta_0 - \sum_{j=1}^p \beta_j x_{ij}\right)^2 + \lambda \sum_{j=1}^p \beta_j^2$$

    ??? note "Imagem de referência (função objetivo do OLS vs. Ridge)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2039.webp)

    A fórmula fechada da solução Ridge é (onde $I$ é a matriz identidade $p \times p$; se $\lambda = 0$, a solução se reduz ao OLS):

    $$\hat\beta^{\text{ridge}} = (X^\top X + \lambda I)^{-1} X^\top y$$

    ??? note "Imagem de referência (solução fechada da regressão Ridge)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2040.webp)

- **Lasso Regression (regularização L1)**: adiciona uma penalidade L1, que — diferente do L2 — pode zerar alguns coeficientes exatamente, funcionando como um método de seleção de variáveis. O Lasso (*Least Absolute Shrinkage and Selection Operator*) resolve o problema de otimização:

    $$\hat\beta, \hat\beta_0 = \arg\min_{\beta,\beta_0} \left\{ \frac{1}{2n}\sum_{i=1}^n \left(y_i - \beta_0 - \mathbf{x}_i^\top \beta\right)^2 + \lambda \sum_{j=1}^p |\beta_j| \right\}$$

    Isto consiste em um termo de ajuste aos dados (erro quadrático médio) somado a um termo de regularização L1 que incentiva a esparsidade em $\beta$.

    ??? note "Imagem de referência (função objetivo do Lasso)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2041.webp)

- **Elastic Net (L1 + L2)**: combina ambos os métodos, útil quando os preditores são altamente correlacionados.

    $$\hat\beta, \hat\beta_0 = \arg\min_{\beta,\beta_0} \left\{ \frac{1}{2n}\sum_{i=1}^n \left(y_i - \beta_0 - \mathbf{x}_i^\top \beta\right)^2 + \lambda\left(\alpha\sum_{j=1}^p |\beta_j| + \frac{1-\alpha}{2}\sum_{j=1}^p \beta_j^2\right) \right\}$$

    ??? note "Imagem de referência (função objetivo do Elastic Net)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2042.webp)

### Gradient Descent (GD)

É um método **iterativo** para encontrar os parâmetros que minimizam o erro de predição, útil para conjuntos de alta dimensão. Diferente do OLS, não requer inversão de matrizes, é flexível e estável para regularização de parâmetros — quando a matriz de atributos cresce demais, usar o OLS se torna computacionalmente inviável, e o GD passa a ser a alternativa natural. Em contrapartida, requer a definição ou ajuste de uma taxa de aprendizado $\eta$, pode convergir lentamente e pode ficar preso em mínimos locais.

Na prática, o GD ajusta os parâmetros por meio de derivadas sucessivas, buscando se aproximar ao máximo de zero — o ponto de inflexão onde a função de erro atinge seu valor mais baixo, que é onde queremos chegar. O GD minimiza a função de *mean squared error* (MSE) para $n$ exemplos (o fator $\frac{1}{2}$ é incluído para simplificar as derivadas):

$$J(\beta) = \frac{1}{2n}\sum_{i=1}^n (y_i - \hat y_i)^2$$

??? note "Imagem de referência (função de custo MSE do GD)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2043.webp)

Para minimizar $J(\beta)$, os parâmetros são atualizados iterativamente usando o gradiente (onde $\eta > 0$ é a taxa de aprendizagem):

$$\beta_j^{(t+1)} = \beta_j^{(t)} - \eta \cdot \frac{\partial J}{\partial \beta_j}, \qquad \frac{\partial J}{\partial \beta_j} = -\frac{1}{n}\sum_{i=1}^n (y_i - \hat y_i)x_{ij}$$

??? note "Imagem de referência (regra de atualização e gradiente de J)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2044.webp)

Substituindo o gradiente, a regra de ajuste se torna, repetida até convergência:

$$\beta_j^{(t+1)} = \beta_j^{(t)} + \eta \cdot \frac{1}{n}\sum_{i=1}^n (y_i - \hat y_i)x_{ij}$$

??? note "Imagem de referência (regra de ajuste final)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2045.webp)

**Variantes do Gradient Descent:**

- **Batch Gradient Descent**: usa todos os $n$ exemplos em cada passo de ajuste.
- **Stochastic Gradient Descent (SGD)**: ajusta os parâmetros usando um exemplo por vez.
- **Mini-batch Gradient Descent**: usa uma amostra de exemplos por ajuste — o meio-termo mais usado na prática.

Comparação entre OLS e GD:

| Aspecto | OLS | GD |
|---|---|---|
| Tipo de solução | Exata, solução em forma fechada | Aproximada, solução iterativa |
| Computação | Resolve $(X^\top X)^{-1}X^\top y$ | Atualizações repetidas usando o gradiente da função de perda |
| Velocidade (dados pequenos) | Muito rápida | Mais lenta devido às iterações |
| Escalabilidade (dados grandes) | Limitada (requer inversão de matriz) | Escala bem com dados grandes ou em fluxo |
| Uso de memória | Alto (precisa do conjunto de dados inteiro na memória) | Menor (pode usar mini-batches ou atualizações online) |
| Escalonamento de atributos | Não requerido | Tipicamente necessário para convergência estável |
| Hiperparâmetros | Nenhum | Requer ajuste (taxa de aprendizado, número de iterações, etc.) |
| Aprendizado incremental | Não suportado | Suportado (ex: via gradiente descendente estocástico) |
| Estabilidade numérica | Sensível à multicolinearidade (mas SVD ajuda) | Mais robusto em alta dimensão |
| Determinismo | Determinístico (sem aleatoriedade) | Não determinístico (inicialização aleatória, embaralhamento) |

??? note "Imagem de referência (tabela comparativa OLS vs. GD)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2046.webp)

## Regressão Logística

É um modelo linear projetado para problemas de **classificação binária**, embora possa ser estendido para multiclasse. Ela modela a probabilidade de que uma entrada pertença a uma classe usando a função logística (sigmoide), que mapeia qualquer valor real para uma saída entre 0 e 1. Essa saída é interpretada como uma probabilidade, e a classificação final é obtida aplicando-se um limiar de corte. Por exemplo, modelando a probabilidade de passar num exame em função das horas estudadas, obtém-se uma curva em "S" (sigmoide) que se ajusta aos pontos observados:

$$P(y=1 \mid x) = \frac{1}{1 + e^{-(-4.1 + 1.5x)}}$$

??? note "Imagem de referência (exemplo: probabilidade de passar no exame vs. horas estudando)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2047.webp)

Formalmente, dado um conjunto de dados com $n$ exemplos rotulados $\{(x_1,y_1), (x_2,y_2), \ldots, (x_n,y_n)\}$, com $x_i \in \mathbb{R}^p$ e $y_i \in \mathcal{Y}$, o objetivo da classificação é aprender uma função $f: \mathbb{R}^p \to \mathcal{Y}$ para predizer o rótulo $y$ a partir da entrada $x$. Na **classificação binária**, $\mathcal{Y} = \{0,1\}$ ou $\{-1,+1\}$; na **classificação multiclasse**, $\mathcal{Y} = \{1,2,\ldots,K\}$ para $K>2$. A função aprendida $f$ é tipicamente obtida minimizando uma função de perda adequada sobre os dados de treinamento.

??? note "Imagem de referência (formalização do problema de classificação)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2048.webp)

A regressão logística modela a probabilidade de que uma entrada $x_i \in \mathbb{R}^p$ pertença à classe $y_i \in \{0, 1\}$ usando a função sigmoide, denotada por $\sigma$:

$$P(y_i = 1 \mid x_i) = \sigma(\mathbf{w}^\top x_i) = \frac{1}{1 + e^{-\mathbf{w}^\top x_i}}$$

??? note "Imagem de referência (fórmula da probabilidade via sigmoide)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2049.webp)

A função sigmoide mapeia a saída linear $w^Tx$ para uma probabilidade no intervalo $(0, 1)$: $P(y=1\mid x) = \hat p(x)$. Em vez de modelar $\hat p(x)$ diretamente, a regressão logística modela as **razões de chances logarítmicas** (*logit*) como uma função linear:

$$\log\left(\frac{\hat p(x)}{1 - \hat p(x)}\right) = \mathbf{w}^\top x$$

??? note "Imagem de referência (probabilidade e logit da regressão logística)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2050.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2051.webp)

Para encontrar os parâmetros $w$ ideais, minimizamos a função **log-loss** (entropia cruzada) sobre o conjunto de dados — uma função derivada da log-verossimilhança dos dados:

$$\mathcal{L}(\mathbf{w}) = -\sum_{i=1}^n \Big[y_i \log(\sigma(\mathbf{w}^\top x_i)) + (1-y_i)\log(1-\sigma(\mathbf{w}^\top x_i))\Big]$$

??? note "Imagem de referência (fórmula da log-loss)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2052.webp)

Derivação de $\hat p(x)$ a partir do logit — exponenciando ambos os lados e resolvendo:

$$\frac{\hat p(x)}{1-\hat p(x)} = e^{\mathbf{w}^\top x} \;\Rightarrow\; \hat p(x) = \frac{e^{\mathbf{w}^\top x}}{1+e^{\mathbf{w}^\top x}} = \frac{1}{1+e^{-\mathbf{w}^\top x}}$$

Conclusão: a função sigmoide é usada para mapear a saída linear $\mathbf{w}^\top x$ em uma probabilidade no intervalo $(0,1)$.

??? note "Imagem de referência (derivação da sigmoide a partir do logit)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2053.webp)

**O problema da minimização**: não existe uma solução em forma fechada para minimizar a função de perda logística — é necessário recorrer a métodos de otimização numérica, que exigem o cálculo do gradiente da função de perda:

$$\nabla \mathcal{L}(\mathbf{w}) = \sum_{i=1}^n \big(\sigma(\mathbf{w}^\top x_i) - y_i\big)x_i$$

??? note "Imagem de referência (gradiente da função de perda logística)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2054.webp)

Os métodos mais comuns são:

- **Gradiente Descendente**: atualiza os pesos iterativamente usando o gradiente calculado sobre todos os dados.

    $$\mathbf{w}^{(t+1)} = \mathbf{w}^{(t)} - \eta \cdot \nabla \mathcal{L}(\mathbf{w}^{(t)})$$

    ??? note "Imagem de referência (regra de atualização dos pesos)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2055.webp)

- **Gradiente Descendente Estocástico (SGD)**: atualiza os pesos usando apenas uma ou poucas amostras a cada passo.

### Regressão Logística Multiclasse

Para problemas com $K > 2$ classes, o modelo utiliza um vetor de pesos $w_k$ separado para cada classe $k$. A função sigmoide é substituída pela **função Softmax** para calcular a probabilidade de cada classe:

$$P(y=k \mid x) = \hat p_k(x) = \frac{e^{\mathbf{w}_k^\top x}}{\sum_{j=1}^K e^{\mathbf{w}_j^\top x}}$$

??? note "Imagem de referência (fórmula da função Softmax)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2056.webp)

A função de perda utilizada é a entropia cruzada generalizada (onde $y_{ik}=1$ se $y_i=k$, e 0 caso contrário):

$$\mathcal{L}(\mathbf{W}) = -\sum_{i=1}^n \sum_{k=1}^K y_{ik}\log(\hat p_k(x_i))$$

??? note "Imagem de referência (fórmula da entropia cruzada generalizada)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2057.webp)

E o gradiente em relação a $w_k$:

$$\nabla_{\mathbf{w}_k}\mathcal{L} = \sum_{i=1}^n \big(\hat p_k(x_i) - y_{ik}\big)x_i$$

??? note "Imagem de referência (gradiente em relação a w_k)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2058.webp)

### Vantagens e desvantagens

| Vantagens | Desvantagens |
|---|---|
| Simples e interpretável — os coeficientes $w$ podem ser lidos em termos do seu efeito nas log-odds | Assume que a relação entre $x$ e as log-odds é linear, o que pode não ser verdade |
| Computacionalmente eficiente, converge rapidamente mesmo em grandes conjuntos | Expressividade limitada — não captura relações complexas e não lineares por conta própria |
| Saída probabilística real, útil para avaliação de risco e tomada de decisão | Desempenho depende muito de boa engenharia de atributos |
| Bem estabelecida, com fundamentos estatísticos sólidos e amplamente confiável | — |

### Regularização na Regressão Logística

A regularização adiciona um termo de penalização à log-loss para evitar overfitting e melhorar a generalização — o mesmo princípio da Regressão Linear, aplicado aqui.

- **Ridge (L2)**: incentiva pesos pequenos, mantendo todas as variáveis.

    $$\mathcal{L}_{\text{ridge}}(\mathbf{w}) = -\sum_{i=1}^n \big[y_i\log(\hat p_i) + (1-y_i)\log(1-\hat p_i)\big] + \lambda\|\mathbf{w}\|_2^2$$

    ??? note "Imagem de referência (log-loss com penalidade Ridge)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2059.webp)

- **Lasso (L1)**: incentiva esparsidade, realizando seleção de variáveis.

    $$\mathcal{L}_{\text{lasso}}(\mathbf{w}) = -\sum_{i=1}^n \big[y_i\log(\hat p_i) + (1-y_i)\log(1-\hat p_i)\big] + \lambda\|\mathbf{w}\|_1$$

    ??? note "Imagem de referência (log-loss com penalidade Lasso)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2060.webp)

- **Elastic Net (L1 + L2)**: combina os benefícios do Ridge e do Lasso.

    $$\mathcal{L}_{\text{EN}}(\mathbf{w}) = -\sum_{i=1}^n \big[y_i\log(\hat p_i) + (1-y_i)\log(1-\hat p_i)\big] + \lambda_1\|\mathbf{w}\|_1 + \lambda_2\|\mathbf{w}\|_2^2$$

    ??? note "Imagem de referência (log-loss com penalidade Elastic Net)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2061.webp)

## K-Nearest Neighbors (KNN)

O KNN é o principal exemplo de aprendizagem por instâncias: ele armazena os dados de treinamento e, para cada novo padrão de consulta, constrói uma aproximação da função objetivo agregando os $K$ vizinhos mais próximos.

**KNN para classificação** — processo para classificar um novo dado:

1. Calcular a distância entre o novo dado e todos os dados de treinamento.
2. Atribuir o novo dado à classe majoritária entre os $K$ vizinhos mais próximos, o que pode ser feito de duas formas: voto simples (cada um dos $K$ vizinhos tem um voto) ou voto ponderado por distância (vizinhos mais próximos pesam mais).

A escolha de $K$ é decisiva: num exemplo com pontos vermelhos e azuis, com $K=1$ o ponto de teste $x_{test}$ é classificado como vermelho (vizinho mais próximo é vermelho); com $K=3$, os 3 vizinhos mais próximos são {vermelho, azul, azul}, logo $x_{test}$ é classificado como azul; com $K=4$, os vizinhos são {vermelho, vermelho, azul, azul} — um empate, caso em que a classificação não fica bem definida.

??? note "Imagem de referência (classificação KNN para k=1, 3 e 4)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2062.webp)

**KNN para regressão** — processo para prever o valor de um novo dado:

1. Calcular a distância entre o novo dado e todos os dados de treinamento.
2. Atribuir como rótulo um valor baseado nos $K$ vizinhos mais próximos: média simples (média dos rótulos dos $K$ vizinhos) ou média ponderada por distância (vizinhos mais próximos pesam mais).

??? note "Imagem de referência (exemplo de KNN Regression com 15 vizinhos)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2063.webp)

### Hiperparâmetros do KNN

O KNN possui dois hiperparâmetros centrais:

- **Quantidade de vizinhos ($K$)**: com $K = 1$ o modelo fica muito sujeito a ruídos nos dados; com $K$ muito grande, o modelo pode perder o significado de proximidade e simplesmente classificar pela classe majoritária de todo o conjunto.
- **Métrica de distância**:
    - *Distância Euclidiana (L2)*: a mais comumente adotada, funciona bem com features contínuas; principal desvantagem é ser sensível a outliers e a diferenças de escala entre features. Para $N$ dimensões $\mathbf{x} = (x_1, x_2, \ldots, x_d)$:

        $$d(\mathbf{x}, \mathbf{y}) = \sqrt{\sum_{i=1}^d (x_i - y_i)^2}$$

        ??? note "Imagem de referência (distância euclidiana — exemplo com Idade × Número de nodos malignos)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2064.webp)

    - *Distância Manhattan (L1)*: mais robusta a outliers, boa para features em escalas diferentes. $d = |\Delta Nodes| + |\Delta Age|$ (soma das diferenças absolutas em cada eixo, em vez da hipotenusa).

        ??? note "Imagem de referência (distância Manhattan no mesmo exemplo)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2065.webp)

    - Ao usar qualquer medida de distância, a escala dos atributos é crucial — daí a importância do Feature Scaling discutido anteriormente. Exemplo: classificar um novo padrão $x = [70; 1{,}63]$ (peso; altura) como "Jóquei" ou "Halterofilista", com base num conjunto de treino de 4 jóqueis e 5 halterofilistas. Calculando a distância euclidiana de $x$ a cada ponto de treino, o vizinho mais próximo ($K=1$) é `j4 = [62; 1,62]`, com $d(x,j4) = 8$ — logo $f(x) = \text{Jóquei}$.

        ??? note "Imagem de referência (exemplo completo: classificação jóquei vs. halterofilista)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2066.webp)

        Nesse mesmo exemplo, ao comparar `j2 = [53; 1,65]` e `h5 = [87; 1,73]` com `x = [70; 1,63]`, ambos resultam quase na mesma distância ($d(x,j2) \approx d(x,h5) \approx 17{,}000$) — porque a diferença de peso (ordem de dezenas) domina completamente a diferença de altura (ordem de centésimos) no cálculo. Isso mostra que, sem normalização, a altura acaba tendo influência desprezível. A escala é importante para medidas de distância; uma alternativa é normalizar os dados, por exemplo por min-max ou por z-score:

        $$x_{norm} = a \times \frac{x - x_{min}}{x_{max}-x_{min}} + b \qquad \text{ou} \qquad x_{norm} = \frac{x - \bar x}{\sigma_x}$$

        ??? note "Imagem de referência (efeito da falta de normalização e fórmulas de normalização)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2067.webp)

O KNN é fácil de implementar, não requer etapa de treinamento, e é ideal para conjuntos de dados pequenos ou médios. Por outro lado, é sensível à presença de atributos irrelevantes e/ou redundantes, e seu custo computacional e de armazenamento pode ser impraticável em alguns contextos.

## Classificadores Bayesianos

Modelos de classificação probabilística que aplicam o teorema de Bayes para estimar a probabilidade de cada classe dado os atributos observados:

$$P(c_k \mid \mathbf{x}) = \frac{P(\mathbf{x} \mid c_k)\,P(c_k)}{P(\mathbf{x})}$$

??? note "Imagem de referência (Teorema de Bayes aplicado à classificação)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2068.webp)

- $P(c_k \mid x)$ — probabilidade *a posteriori*: a probabilidade da classe $c_k$ dado que observamos $x$.
- $P(x \mid c_k)$ — a verossimilhança (*likelihood*): a probabilidade de observar $x$ se a classe for $c_k$.
- $P(c_k)$ — a probabilidade *a priori*: a probabilidade da classe $c_k$ em geral.
- $P(x)$ — a evidência: a probabilidade de observar $x$.

O objetivo é atribuir a classe que tiver a maior probabilidade *a posteriori*. Tipos comuns incluem Naïve Bayes, Semi-naïve e Redes Bayesianas completas.

!!! example "Por que o teorema de Bayes importa: o exemplo do exame médico"
    Um exame médico detecta uma doença rara: apenas 1% das pessoas têm a doença, e o exame é 95% preciso (se a pessoa tem a doença, o teste é positivo em 95% dos casos; se não tem, o teste é negativo em 95% dos casos). Em notação: $P(D)=0.01$, $P(\neg D)=0.99$, $P(+|D)=0.95$, $P(+|\neg D)=0.05$. Pergunta: dado um teste positivo, qual a probabilidade real de ter a doença, $P(D|+)$?

    Aplicando Bayes:

    $$P(D|+) = \frac{P(+|D)P(D)}{P(+|D)P(D) + P(+|\neg D)P(\neg D)}$$

    Substituindo os valores:

    $$P(D|+) = \frac{0.95 \cdot 0.01}{0.95 \cdot 0.01 + 0.05 \cdot 0.99} = \frac{0.0095}{0.0095 + 0.0495} \approx 0.161 \;(16{,}1\%)$$

    Mesmo com o teste positivo, a chance real de ter a doença é de apenas 16% — porque a doença é muito rara (o *prior* baixo domina o resultado). Esse é o efeito contraintuitivo central do teorema de Bayes.

    ??? note "Imagem de referência (exemplo do exame médico, passo a passo)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2069.webp)

        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2070.webp)

        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2071.webp)

        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2072.webp)

### Naïve Bayes

É uma aplicação direta do Teorema de Bayes para classificação. Dado um vetor de atributos $\mathbf{x} = (x_1,\ldots,x_p)$ e classes $\mathcal{Y}=\{c_1,\ldots,c_K\}$, o objetivo é prever a classe $y$. Como $P(\mathbf{x})$ é constante entre as classes, a regra de Bayes se simplifica para uma proporcionalidade:

$$P(y=c_k \mid \mathbf{x}) = \frac{P(\mathbf{x}\mid y=c_k)P(y=c_k)}{P(\mathbf{x})} \;\propto\; P(\mathbf{x}\mid y=c_k)P(y=c_k)$$

??? note "Imagem de referência (Teorema de Bayes aplicado ao Naïve Bayes)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2073.webp)

**Suposição ingênua (*Naïve Assumption*)**: calcular $P(x \mid y = c_k)$ diretamente (a probabilidade de uma combinação específica de atributos) é complexo. O Naïve Bayes assume que os atributos são **condicionalmente independentes dada a classe**, o que permite dividir a verossimilhança em um produto de probabilidades individuais:

$$P(\mathbf{x}\mid y=c_k) = \prod_{j=1}^p P(x_j \mid y=c_k)$$

??? note "Imagem de referência (fórmula da suposição de independência condicional)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2074.webp)

**Regra de classificação final**: a classe prevista $\hat{y}$ é aquela que maximiza o produto da *prior* com as *likelihoods* individuais:

$$\hat y = \arg\max_{c_k \in \mathcal{Y}} P(y=c_k) \prod_{j=1}^p P(x_j \mid y=c_k)$$

??? note "Imagem de referência (regra de classificação final do Naïve Bayes)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2075.webp)

**Estimação de parâmetros**: para usar o Naïve Bayes, o modelo primeiro "aprende" as probabilidades a partir dos dados de treinamento — os *priors* $P(y=c_k)$ a partir das frequências das classes, e as verossimilhanças $P(x_j \mid y=c_k)$ a partir das frequências de atributos por classe (para atributos contínuos, ajusta-se uma distribuição, tipicamente Gaussiana):

$$P(x_j \mid y=c_k) = \frac{1}{\sqrt{2\pi\sigma_{jk}^2}}\exp\left(-\frac{(x_j-\mu_{jk})^2}{2\sigma_{jk}^2}\right)$$

??? note "Imagem de referência (estimação de priors, verossimilhanças e distribuição Gaussiana)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2076.webp)

O Naïve Bayes é simples, rápido para treinar e prever, funciona bem com dados de alta dimensionalidade e lida bem com atributos contínuos e categóricos. Por outro lado, a suposição de independência frequentemente não é realista — a acurácia pode cair se os atributos forem altamente correlacionados — e o método requer boas estimativas de probabilidade para eventos raros.

!!! example "Exemplo — Weather Dataset"
    Dataset de treino com atributos `Outlook`, `Temperature`, `Humidity`, `Windy` e o rótulo `Play` (14 exemplos, 9 "Yes" e 5 "No"):

    | Outlook | Temperature | Humidity | Windy | Play |
    |---|---|---|---|---|
    | Sunny | Hot | High | False | No |
    | Sunny | Hot | High | True | No |
    | Overcast | Hot | High | False | Yes |
    | Rain | Mild | High | False | Yes |
    | Rain | Cool | Normal | False | Yes |
    | Rain | Cool | Normal | True | No |
    | Overcast | Cool | Normal | True | Yes |
    | Sunny | Mild | High | False | No |
    | Sunny | Cool | Normal | False | Yes |
    | Rain | Mild | Normal | False | Yes |
    | Sunny | Mild | Normal | True | Yes |
    | Overcast | Mild | High | True | Yes |
    | Overcast | Hot | Normal | False | Yes |
    | Rain | Mild | High | True | No |

    ??? note "Imagem de referência (tabela do Weather Dataset)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2077.webp)

    *Priors*: $P(\text{Play}=\text{Yes}) = 9/14$, $P(\text{Play}=\text{No}) = 5/14$.

    Probabilidades condicionais $P(\cdot \mid \text{Yes})$ e $P(\cdot \mid \text{No})$ para cada valor de atributo (ex: $P(\text{Outlook}=\text{Sunny}\mid\text{Yes}) = 2/9 \approx 0.2222$, $P(\text{Outlook}=\text{Sunny}\mid\text{No}) = 3/5 = 0.6$, e assim por diante para Temperature, Humidity e Windy).

    ??? note "Imagem de referência (tabela de priors e probabilidades condicionais)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2078.webp)

    Probabilidade *a posteriori* para $\mathbf{x} = (\text{Sunny}, \text{Cool}, \text{High}, \text{True})$:

    $$\tilde P(\text{Yes}\mid\mathbf{x}) = P(\text{Yes})\prod_i P(x_i\mid\text{Yes}) = \frac{9}{14}\times\left(\frac{2}{9}\right)\left(\frac{3}{9}\right)\left(\frac{3}{9}\right)\left(\frac{3}{9}\right) = 0.0052910053 \text{ (não normalizado)}$$

    $$\tilde P(\text{No}\mid\mathbf{x}) = \frac{5}{14}\times(0.6)(0.2)(0.8)(0.6) = 0.0205714286$$

    Normalizando: $P(\text{Yes}\mid\mathbf{x}) = \dfrac{0.005291}{0.005291+0.020571} \approx 0.205$, $P(\text{No}\mid\mathbf{x}) \approx 0.795$ — o modelo prevê **No**.

    ??? note "Imagem de referência (cálculo da probabilidade a posteriori)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2079.webp)

**Suavização de Laplace**: adiciona um pequeno valor $\alpha$ (geralmente $\alpha = 1$) a *cada* contagem, evitando probabilidades zero — útil nos casos em que um valor de atributo nunca aparece para uma determinada classe nos dados de treinamento. A estimativa padrão é $P(x_i\mid\text{classe}) = \text{count}(x_i,\text{classe})/\text{count}(\text{classe})$; com suavização de Laplace, ela se torna:

$$P_{\text{suavizada}}(x_i \mid \text{classe}) = \frac{\text{count}(x_i,\text{classe}) + \alpha}{\text{count}(\text{classe}) + \alpha \cdot k}$$

onde $k$ é o número de categorias possíveis para o atributo, e $\alpha = 1$ é a suavização de Laplace padrão.

??? note "Imagem de referência (fórmula da suavização de Laplace)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2080.webp)

!!! example "Exemplo com suavização de Laplace"
    Reaplicando o exemplo anterior com Laplace smoothing (número de categorias: Outlook=3, Temperature=3, Humidity=2, Windy=2), cada condicional passa a ser $P_{\text{smoothed}} = (n_{val\mid class}+1)/(n_{class}+k)$. A probabilidade a posteriori suavizada dá $\tilde P_{sm}(\text{Yes}\mid\mathbf{x}) \approx 0.007084$ e $\tilde P_{sm}(\text{No}\mid\mathbf{x}) \approx 0.018222$; normalizando, $P_{sm}(\text{Yes}\mid\mathbf{x}) \approx 0.280$ e $P_{sm}(\text{No}\mid\mathbf{x}) \approx 0.720$ — a conclusão (**No**) se mantém, mas as probabilidades ficam menos extremas.

    ??? note "Imagem de referência (cálculo com suavização de Laplace)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2081.webp)

## Árvores de Decisão

Algoritmo de aprendizado supervisionado que cria um modelo em forma de árvore para fazer predições, imitando o processo de decisão humana através de uma série de perguntas até chegar a uma conclusão. Podem ser usadas tanto para classificação quanto para regressão.

Exemplo de árvore para decidir se deve "jogar" (`Play`) com base no clima: o nó raiz testa `Outlook`; se `Sunny`, testa-se `Windy` (`High` → `Play=No`, `Low` → `Play=Yes`); se `Overcast`, a resposta é direta (`Play=Yes`); se `Rainy`, testa-se `Humidity` (`High` → `Play=No`, `Low` → `Play=Yes`).

??? note "Imagem de referência (exemplo de árvore de decisão para Play)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2082.webp)

### Componentes

- **Root Node (nó raiz)**: ponto de partida da árvore; contém todo o dataset e representa a primeira pergunta/decisão.
- **Decision Nodes (nós de decisão)**: representam testes/condições sobre características, dividindo os dados em subconjuntos; cada nó tem um ou mais filhos.
- **Leaf Nodes (folhas)**: pontos finais da árvore, contêm as predições finais e não têm mais divisões.
- **Branches (ramos)**: conectam os nós, representando os resultados dos testes; o caminho da raiz até a folha constitui uma regra de decisão.

### Construção da árvore

1. Calcular a impureza inicial (entropia ou índice de Gini) do dataset.
    - **Entropia** (mede a "bagunça" dos dados), onde $S$ é o conjunto de dados, $c$ o número de classes e $p(c_i)$ a proporção da classe $i$:

        $$H(S) = -\sum_{i=1}^c p(c_i) \times \log_2(p(c_i))$$

        Interpretação: 0 bits é perfeito (todas as amostras da mesma classe); 1 bit é o máximo caos (50/50 para classes binárias); por exemplo, 0.940 bits indica um conjunto bastante "bagunçado". O "bit" é a menor unidade de informação, correspondente à escolha entre duas possibilidades igualmente prováveis (0 ou 1).

        ??? note "Imagem de referência (fórmula da entropia e sua interpretação)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2083.webp)

            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2084.webp)

    - **Gini** (probabilidade de erro):

        $$Gini(S) = 1 - \sum_{i=1}^c p(c_i)^2$$

        Interpretação: 0 é perfeito (nó puro); 0.5 é o máximo para classificação binária; por exemplo, 0.459 indica impureza moderada.

        ??? note "Imagem de referência (fórmula do Gini e sua interpretação)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2085.webp)

            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2086.webp)

2. Para cada feature disponível, calcular o **ganho de informação** que ela proporcionaria se fosse usada para dividir os dados — se categórica, testa-se cada valor; se contínua, busca-se o melhor *threshold*. Onde $S$ é o dataset atual, $A$ a feature candidata, $S_v$ o subconjunto onde $A$ tem valor $v$ e $|S_v|$ o tamanho desse subconjunto:

    $$IG(S, A) = H(S) - \sum_v \frac{|S_v|}{|S|} \times H(S_v)$$

    ??? note "Imagem de referência (fórmula do ganho de informação)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2087.webp)

3. Escolher a feature com maior ganho.
4. Dividir os dados com base na feature escolhida.
5. Para cada subconjunto resultante, verificar os critérios de parada. Os principais critérios são: **(1) Nó puro** (pureza perfeita) — todas as amostras têm a mesma classe, entropia = 0 ou Gini = 0 → cria folha com essa classe (ex: nó com 100% "Spam"); **(2) Amostras insuficientes** — parâmetros como `min_samples_split` (mínimo para dividir, ex: 20) e `min_samples_leaf` (mínimo por folha, ex: 10) evitam overfitting em amostras pequenas, criando folha com a classe majoritária; **(3) Profundidade máxima** — `max_depth` (ex: 5) controla a complexidade da árvore, parando o crescimento e criando folha; **(4) Ganho insuficiente** — `min_impurity_decrease` (ganho mínimo, ex: 0.01): se a melhor divisão der um ganho muito baixo, a divisão não vale a complexidade adicional; **(5) Features esgotadas** — quando já se usou todas as features disponíveis (só ocorre no ID3 original; algoritmos modernos reutilizam features), cria-se folha com a classe majoritária.

    ??? note "Imagem de referência (critérios de parada detalhados)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2088.webp)

!!! example "Exemplo passo a passo"
    Dados de treino — "Jogar Tênis":

    | Dia | Tempo | Temperatura | Umidade | Vento | Jogar? |
    |---|---|---|---|---|---|
    | 1 | Ensolarado | Quente | Alta | Fraco | Não |
    | 2 | Ensolarado | Quente | Alta | Forte | Não |
    | 3 | Nublado | Quente | Alta | Fraco | Sim |
    | 4 | Chuvoso | Moderada | Alta | Fraco | Sim |
    | 5 | Chuvoso | Fria | Normal | Fraco | Sim |
    | 6 | Chuvoso | Fria | Normal | Forte | Não |
    | 7 | Nublado | Fria | Normal | Forte | Sim |
    | 8 | Ensolarado | Moderada | Alta | Fraco | Não |
    | 9 | Ensolarado | Fria | Normal | Fraco | Sim |
    | 10 | Chuvoso | Moderada | Normal | Fraco | Sim |
    | 11 | Ensolarado | Moderada | Normal | Forte | Sim |
    | 12 | Nublado | Moderada | Alta | Forte | Sim |
    | 13 | Nublado | Quente | Normal | Fraco | Sim |
    | 14 | Chuvoso | Moderada | Alta | Forte | Não |

    ??? note "Imagem de referência (tabela dos dados de treino)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2089.webp)

    Tarefa: classificar se é adequado ou não jogar tênis em determinado dia. Vetor de entrada $\mathbf{x} = [x_1, x_2, x_3, x_4]$, onde $x_1$ é o tempo ($\in$ {Ensolarado, Nublado, Chuvoso}), $x_2$ é a temperatura ($\in$ {Quente, Moderada, Fria}), $x_3$ é a umidade ($\in$ {Alta, Normal}) e $x_4$ é o vento ($\in$ {Fraco, Forte}). Vetor de saída $y \in \{\text{Sim}, \text{Não}\}$.

    ??? note "Imagem de referência (formalização do vetor de entrada e saída)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2090.webp)

    **Passo 1 — Entropia inicial do dataset.** Total: 14 exemplos; classe "Sim": 9 exemplos ($p(\text{Sim})=9/14=0.643$); classe "Não": 5 exemplos ($p(\text{Não})=5/14=0.357$).

    $$H(S) = -(0.643\times\log_2 0.643) - (0.357\times\log_2 0.357) = 0.410 + 0.530 = 0.940 \text{ bits}$$

    (e, para referência, $Gini(S) = 1-(0.643^2+0.357^2) = 1-0.541 = 0.459$.)

    ??? note "Imagem de referência (cálculo de H(S) e Gini(S) do dataset inicial)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2091.webp)

        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2092.webp)

    **Passo 2 — Testando a feature "Tempo".** Dividindo por valor: Ensolarado (dias 1,2,8,9,11 — 2 "Sim", 3 "Não"), Nublado (dias 3,7,12,13 — 4 "Sim", 0 "Não"), Chuvoso (dias 4,5,6,10,14 — 3 "Sim", 2 "Não").

    ??? note "Imagem de referência (divisão do dataset por Tempo e contagem de classes)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2093.webp)

    **Passo 3 — Entropia de cada subconjunto:** $H(\text{Ensolarado}) = 0.971$ bits; $H(\text{Nublado}) = 0$ bits (perfeito — todas "Sim"); $H(\text{Chuvoso}) = 0.971$ bits.

    ??? note "Imagem de referência (cálculo da entropia de cada subconjunto de Tempo)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2094.webp)

    **Passo 4 — Entropia ponderada após a divisão:**

    $$H(S\mid\text{Tempo}) = \tfrac{5}{14}(0.971) + \tfrac{4}{14}(0) + \tfrac{5}{14}(0.971) = 0.347+0+0.347 = 0.694 \text{ bits}$$

    ??? note "Imagem de referência (entropia ponderada após divisão por Tempo)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2095.webp)

    **Passo 5 — Ganho de informação de "Tempo":**

    $$IG(S,\text{Tempo}) = H(S) - H(S\mid\text{Tempo}) = 0.940 - 0.694 = 0.246 \text{ bits}$$

    ??? note "Imagem de referência (cálculo do IG de Tempo)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2096.webp)

    Repetindo o processo para as demais features: para "Umidade" (Alta: 7 dias, 3 Sim/4 Não; Normal: 7 dias, 6 Sim/1 Não), $H(S\mid\text{Umidade}) = 0.788$ e $IG(S,\text{Umidade}) = 0.940-0.788 = 0.152$ bits. Para "Vento" (Fraco: 8 dias, 6 Sim/2 Não; Forte: 6 dias, 3 Sim/3 Não), $H(S\mid\text{Vento}) = 0.892$ e $IG(S,\text{Vento}) = 0.940-0.892 = 0.048$ bits.

    ??? note "Imagem de referência (IG de Umidade e de Vento)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2097.webp)

    Comparando todas as features testadas:

    | Feature | Ganho de Informação |
    |---|---|
    | **Tempo** | **0.246 ← MELHOR** |
    | Umidade | 0.152 |
    | Vento | 0.048 |
    | Temperatura | 0.029 (calculado separadamente) |

    A feature **Tempo** é selecionada como nó raiz.

    ??? note "Imagem de referência (tabela comparativa de ganho de informação)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2098.webp)

    **Iteração 1 (nó raiz)**: dataset de 14 exemplos (9 Sim, 5 Não), entropia 0.940 bits. A melhor feature é Tempo (IG=0.246), criando o nó raiz "Tempo = ?". Resultado: ramo Ensolarado (5 exemplos, 2 Sim/3 Não), ramo Nublado (4 exemplos, 4 Sim/0 Não — **puro!**, decisão imediata: Nublado → folha "SIM"), ramo Chuvoso (5 exemplos, 3 Sim/2 Não) — Ensolarado e Chuvoso ainda precisam de mais divisões.

    ??? note "Imagem de referência (iteração 1: nó raiz)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2099.webp)

    **Iteração 2a (ramo Ensolarado)**: dataset de 5 exemplos (2 Sim, 3 Não), entropia 0.971 bits, features restantes [Temperatura, Umidade, Vento]. Testando "Umidade" no subconjunto Ensolarado (dias 1,2,8,9,11): Umidade Alta → dias 1,2,8 (0 Sim, 3 Não — **puro!**); Umidade Normal → dias 9,11 (2 Sim, 0 Não — **puro!**). $IG(\text{Ensolarado},\text{Umidade}) = 0.971-0=0.971$ bits (separação perfeita) — logo Ensolarado + Alta → NÃO JOGAR, Ensolarado + Normal → JOGAR.

    ??? note "Imagem de referência (iteração 2a: ramo Ensolarado)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20100.webp)

    **Iteração 2b (ramo Chuvoso)**: dataset de 5 exemplos (3 Sim, 2 Não), entropia 0.971 bits, features restantes [Temperatura, Umidade, Vento]. Testando "Vento" no subconjunto Chuvoso (dias 4,5,6,10,14): Vento Fraco → dias 4,5,10 (3 Sim, 0 Não — **puro!**); Vento Forte → dias 6,14 (0 Sim, 2 Não — **puro!**). $IG(\text{Chuvoso},\text{Vento}) = 0.971-0=0.971$ bits (separação perfeita) — logo Chuvoso + Vento Fraco → JOGAR, Chuvoso + Vento Forte → NÃO JOGAR.

    ??? note "Imagem de referência (iteração 2b: ramo Chuvoso)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20101.webp)

    **Árvore final construída**: profundidade de 2 níveis, 3 nós internos (Tempo, Umidade, Vento), 5 folhas (todas puras!), acurácia no treino de 100% (14/14):

    ```text
    Tempo = ?
    ├── Ensolarado → Umidade = ?
    │   ├── Alta → NÃO JOGAR (0 Sim, 3 Não)
    │   └── Normal → JOGAR (2 Sim, 0 Não)
    ├── Nublado → JOGAR (4 Sim, 0 Não)
    └── Chuvoso → Vento = ?
        ├── Fraco → JOGAR (3 Sim, 0 Não)
        └── Forte → NÃO JOGAR (0 Sim, 2 Não)
    ```

    ??? note "Imagem de referência (árvore final construída)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20102.webp)

### Árvores de Decisão para Regressão

A estrutura é a mesma (nós de decisão), mas as folhas contêm um valor numérico (ex: a média dos valores naquele subconjunto). O critério de divisão não é a pureza, mas a redução do erro de predição, usando métricas como o Erro Quadrático Médio (MSE) ou o Erro Absoluto Médio (MAE).

Árvores de decisão são facilmente implementadas com `if`/`else` ou até em hardware com portas lógicas — um processo sistemático e interpretável que, quando bem executado, produz modelos compreensíveis e eficazes para uma ampla gama de problemas. Em contrapartida, possuem alta instabilidade e variância: pequenas mudanças nos dados podem mudar a árvore toda, uma mudança no topo afeta toda a estrutura abaixo, há tendência ao overfitting e a generalização costuma ser limitada.

### Pruning (poda)

Para sanar algumas dessas desvantagens, aplica-se o *pruning*: o processo de remover ramos/subárvores de uma árvore de decisão, com o objetivo de reduzir o overfitting e melhorar a generalização — um trade-off entre simplicidade e precisão no treino. Um exemplo clássico: uma árvore não podada pode continuar dividindo por "Registro Criminal?" mesmo quando essa divisão já não muda a decisão final (`No Loan` nos dois ramos), enquanto a versão podada remove esse nó desnecessário sem alterar as predições.

??? note "Imagem de referência (árvore não podada vs. árvore podada)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20103.webp)

- **Pre-Pruning (Early Stopping)**: ocorre durante a construção da árvore, parando o crescimento antes que o overfitting comece, com base em critérios como:

    - Profundidade Máxima
    - Amostras Mínimas para Dividir (e.g., só divide se tiver ≥20 amostras)
    - Amostras Mínimas por Folha
    - Melhoria Mínima de Impureza
    - Número Máximo de Folhas

    Vantagens e desvantagens do Pre-Pruning:

    | Vantagens | Desvantagens |
    | --- | --- |
    | Eficiência: não constrói partes desnecessárias | Conservador demais: pode parar muito cedo |
    | Simplicidade: fácil de implementar e entender | Horizonte limitado: não vê benefícios futuros de divisões atuais |
    | Velocidade: treinamento mais rápido | Tuning complexo: muitos hiperparâmetros para ajustar |
    | Controle: múltiplos critérios de segurança | Subótimo: pode perder estruturas importantes |

    ??? note "Imagem de referência (critérios e tabela de vantagens/desvantagens do Pre-Pruning)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20104.webp)

        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20105.webp)

- **Post-Pruning**: ocorre após construir a árvore completa, removendo ramos que não melhoram a performance, por meio de técnicas como:

    - **Reduced Error Pruning (REP)**: testa cada nó interno — se virar folha der melhor resultado em conjunto de validação, poda.
    - **Cost-Complexity Pruning (CCP)**: balanceia erro de classificação com complexidade da árvore.
    - **Minimum Error Pruning (MEP)**: usa intervalos de confiança para estimar erros.

    Vantagens e desvantagens do Post-Pruning:

    | Vantagens | Desvantagens |
    | --- | --- |
    | Otimalidade: pode encontrar melhor estrutura | Custo computacional: constrói árvore completa primeiro |
    | Visão global: considera árvore inteira antes de decidir | Complexidade: algoritmos mais sofisticados |
    | Flexibilidade: diferentes critérios de poda | Dados extras: precisa conjunto de validação separado |
    | Validação: usa dados independentes para decidir | Overfitting na validação: pode ajustar demais para validação |

    ??? note "Imagem de referência (técnicas e tabela de vantagens/desvantagens do Post-Pruning)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20106.webp)

        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20107.webp)

## Métodos Ensemble

*Ensemble Learning* é um paradigma de ML que consiste em combinar múltiplos modelos (classificadores ou regressores) para resolver um único problema computacional. A premissa central é que um comitê de especialistas geralmente toma decisões superiores às de um único especialista — o objetivo é reduzir a variância (overfitting), o viés (underfitting) e aumentar a robustez do sistema preditivo.

### Ensembles Heterogêneos

Combinam modelos gerados por diferentes algoritmos de aprendizado (ex: árvore de decisão + SVM), explorando a diversidade algorítmica para capturar diferentes padrões nos dados. Estratégias de combinação:

- **Votação (Voting)**: maioria simples ou ponderada.
- **Stacking (Empilhamento)**: treina-se um "meta-modelo" (segundo nível) que aprende a combinar as previsões dos modelos base (primeiro nível). Os modelos base fazem suas previsões, que se tornam "novas features" de entrada para o meta-modelo, o qual aprende em quais situações confiar em qual modelo base.

### Ensembles Homogêneos

Utilizam o mesmo algoritmo base, mas induzem diversidade alterando os dados de treinamento, a inicialização ou os parâmetros internos — o que permite a especialização e a correção de erros sistemáticos do algoritmo escolhido.

**Bagging (*Bootstrap Aggregating*)**: técnica projetada para melhorar a estabilidade e precisão, focando principalmente na redução da variância. Todo o processo ocorre em paralelo, sem depender da execução anterior:

1. **Amostragem (Bootstrap)**: a partir do conjunto original, geram-se novos conjuntos de dados por amostragem **com reposição**, mantendo o tamanho original — alguns exemplos aparecem repetidos, outros são omitidos.
2. **Treinamento**: um modelo base é treinado independentemente em cada amostra criada.

    ??? note "Imagem de referência (amostragem D1, D2, D3 → Modelo 1, Modelo 2, Modelo 3)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20108.webp)

3. **Agregação**: em classificação, por votação majoritária (rótulo mais frequente vence); em regressão, pela média das previsões individuais.

    ??? note "Imagem de referência (predições individuais agregadas em predição final)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20109.webp)

Se os erros dos modelos individuais fossem não correlacionados, a média do erro seria reduzida por um fator de $M$ (o número de modelos). Na prática, como os modelos são treinados em dados similares, os erros são correlacionados, mas a redução de variância ainda é significativa.

**Random Forest**: um método ensemble que combina múltiplas árvores de decisão para obter uma predição final mais robusta, de forma que os erros individuais das árvores se cancelem.

1. **Bootstrap sampling (Bagging)**: cada árvore é treinada em uma amostra de bootstrap dos dados originais, vendo uma versão ligeiramente diferente dos dados.
2. **Random Feature Selection**: em cada nó de cada árvore, ao decidir a melhor divisão, o algoritmo considera apenas um subconjunto aleatório das features disponíveis — não todas.
3. **Construção individual**: cada árvore é construída até a profundidade máxima ou um critério de parada; geralmente não há poda, pois o overfitting é compensado pela agregação.
4. **Agregação final**: voto majoritário (classificação) ou média aritmética (regressão).

Os principais hiperparâmetros do Random Forest:

- **Número de Árvores (`n_estimators`)**: mais árvores = melhor performance (até estabilizar); trade-off entre performance e tempo computacional.
- **Features por Divisão (`max_features`)**: menos features = mais diversidade, pode reduzir performance.
- **Profundidade Máxima (`max_depth`, poda)**: profundidade menor = menos overfitting individual.
- **Amostras Mínimas**: valores maiores = árvores mais conservadoras.
- **Bootstrap**: bagging ou dataset completo.

??? note "Imagem de referência (hiperparâmetros do Random Forest)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20110.webp)

**Boosting**: treina modelos de forma **sequencial**, combinando *weak learners* para formar um *strong learner*. O foco está na redução do viés e, secundariamente, da variância.

1. Treina-se um modelo inicial.
2. Identificam-se os erros cometidos por esse modelo, calculando o erro ponderado $\varepsilon_t$, que soma os pesos $w_i^{(t)}$ das amostras mal classificadas e normaliza pela soma total dos pesos:

    $$\varepsilon_t = \frac{\sum_{i=1}^n w_i^{(t)} \cdot \mathbf{1}(h_t(x_i) \neq y_i)}{\sum_{i=1}^n w_i^{(t)}}$$

    ??? note "Imagem de referência (fórmula do erro ponderado)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20111.webp)

3. O próximo modelo é treinado focando em corrigir esses erros, por meio de ajuste de pesos e normalização — um processo sequencial de reponderação. O peso de cada amostra ($y_i \in \{+1,-1\}$) é aumentado quando ela é mal classificada:

    $$w_i^{(t+1)} = w_i^{(t)} \cdot e^{-\alpha_t y_i h_t(x_i)}, \qquad \alpha_t = \frac{1}{2}\ln\left(\frac{1-\varepsilon_t}{\varepsilon_t}\right)$$

    e então normalizado:

    $$w_i^{(t+1)} \leftarrow \frac{w_i^{(t+1)}}{\sum_{j=1}^n w_j^{(t+1)}}$$

    ??? note "Imagem de referência (fórmulas de ajuste e normalização de pesos)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20112.webp)

4. Treina-se um novo modelo focando nas amostras mais difíceis, repetindo o processo até atingir o número desejado de modelos.

    ??? note "Imagem de referência (amostragem sequencial D1→D2→D3 com erros realimentados)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20113.webp)

5. Agregação: votação majoritária (classificação) ou média das previsões (regressão), ponderada pela confiança ($\alpha_t$) de cada modelo.

    ??? note "Imagem de referência (votação ponderada dos modelos sequenciais)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20114.webp)

**Gradient Boosting**: foca nos resíduos (diferença entre valor real e predito). Em vez de prever o rótulo $y$ diretamente, cada nova árvore tenta prever o erro ($y - \hat{y}$) da árvore anterior. A predição final $F_m(x)$ é a soma do modelo inicial mais as correções ponderadas pela taxa de aprendizado $\eta$:

$$F_m(x) = F_{m-1}(x) + \eta\, h_m(x)$$

??? note "Imagem de referência (fórmula da predição aditiva do Gradient Boosting)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20115.webp)

Onde $h_m(x)$ é a árvore treinada para prever o resíduo do passo anterior. O algoritmo completo:

1. Inicializar com um modelo simples $F_0(x)$.
2. Calcular os resíduos: $r_m = y - F_{m-1}(x)$.
3. Treinar uma árvore fraca $h_m(x)$ para prever os resíduos.
4. Atualizar a predição: $F_m(x) = F_{m-1}(x) + \eta\, h_m(x)$.
5. Repetir os passos 2–4 até atingir o número desejado de árvores ou convergência.

??? note "Imagem de referência (algoritmo passo a passo do Gradient Boosting)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20116.webp)

### Mixture of Experts

Uma forma mais sofisticada de ensemble, em que a combinação é **dinâmica**: uma *Gating Network* (rede de portão) decide, com base no input atual, qual especialista (modelo) é mais adequado para aquela região específica do espaço de dados — uma estratégia "dividir para conquistar".

### Trade-off viés-variância nos ensembles

- **Ensembles reduzem variância**: ao fazer a média de modelos (como no Bagging), suavizam-se as idiossincrasias de modelos individuais que se ajustaram demais ao ruído (overfitting).
- **Ensembles reduzem viés**: ao combinar modelos simples em sequência (como no Boosting), aumenta-se a complexidade da fronteira de decisão, permitindo aprender padrões que um modelo fraco isolado não conseguiria (underfitting).

Em resumo: ensemble não é "sorte", mas uma estratégia inteligente de combinação — o ganho vem da diversidade entre modelos, e modelos simples somados a uma boa combinação produzem resultados competitivos. A escolha do método depende do tipo de problema e do modelo base, e do trade-off entre tempo de treinamento e desempenho desejado.

??? note "Imagem de referência (síntese sobre ensembles)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20117.webp)

## Support Vector Machine (SVM)

O SVM, em sua forma mais básica, é um classificador que encontra um hiperplano para separar dados em duas classes com a maior margem possível.

!!! note "Hiperplano"
    "Superfície plana" que divide o espaço — em 2D é uma reta, em 3D é um plano. Partindo da equação de uma reta $y = ax + b$, reescrita como $ax + b - y = 0$, definem-se o vetor de features $X = (x_1, x_2, \dots, x_n)$, o vetor de pesos $W = (w_1, w_2, \dots, w_n)$ — perpendicular ao hiperplano, apontando sempre na direção da classe $+1$ — e o bias $b$, um ajuste fino que desloca o hiperplano. A equação geral do hiperplano é então:

    $$W \cdot X + b = 0 \quad\Leftrightarrow\quad w_1x_1 + w_2x_2 + \dots + w_nx_n + b = 0$$

    ??? note "Imagem de referência (derivação da equação do hiperplano e exemplo em 2D)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20118.webp)

Os **vetores de suporte** são os pontos que tocam a margem — os únicos pontos que efetivamente definem a posição do hiperplano ótimo; todos os outros pontos poderiam ser removidos sem alterar o modelo.

Para um conjunto linearmente separável existem infinitos hiperplanos capazes de dividir as classes. O SVM busca o hiperplano **ótimo**: aquele que maximiza a margem de separação entre as duas classes, sendo equidistante de ambas. A margem é uma zona de separação definida por dois hiperplanos paralelos ao hiperplano de decisão, dada por $d = 2/\lVert W \rVert$.

O hiperplano de decisão é $W \cdot X + b = 0$, e os hiperplanos de margem contêm os vetores de suporte: o **hiperplano superior** (fronteira da classe $+1$) é $W \cdot X + b = 1$, e o **hiperplano inferior** é $W \cdot X + b = -1$.

Para derivar a distância $d$ entre esses dois hiperplanos, considera-se um ponto $x_{o1}$ no hiperplano superior e $x_{o2}$ no hiperplano inferior, alcançável a partir de $x_{o1}$ caminhando a distância $d$ na direção oposta a $W$: $x_{o2} = x_{o1} - d \cdot W/\lVert W \rVert$. Substituindo na equação do hiperplano inferior:

$$W \cdot x_{o2} + b = -1 \;\Rightarrow\; W \cdot x_{o1} - d\lVert W \rVert + b = -1 \;\Rightarrow\; W \cdot x_{o1} + b = -1 + d\lVert W \rVert$$

Como $x_{o1}$ também satisfaz a equação do hiperplano superior, $W \cdot x_{o1} + b = 1$. Igualando as duas expressões:

$$1 = -1 + d\lVert W \rVert \;\Rightarrow\; d\lVert W \rVert = 2 \;\Rightarrow\; d = \frac{2}{\lVert W \rVert}$$

??? note "Imagem de referência (derivação geométrica da margem de separação)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20119.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20120.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20121.webp)

### Problema Primal

O treinamento do SVM é um problema de otimização: queremos maximizar a margem $d$, o que equivale matematicamente a minimizar $\lVert W \rVert$ (ou, de forma mais conveniente, $\frac{1}{2}\lVert W \rVert^2$), sujeito à restrição de que todos os pontos devem ser classificados corretamente fora da margem: $y_i(w \cdot x_i + b) \geq 1$.

Para resolver um problema de otimização com restrições de desigualdade, pode-se usar os **Multiplicadores de Lagrange**, que transformam o problema em uma versão sem restrições — permitindo usar técnicas de cálculo diferencial, revelando a dualidade do problema e facilitando a introdução do *kernel trick*.

O **Lagrangiano** é a função que introduz os multiplicadores $\alpha_i$, combinando a função objetivo original com as restrições:

$$L(\mathbf{W}, b, \alpha) = \frac{1}{2}\lVert \mathbf{W} \rVert^2 + \sum_i \alpha_i\left[1 - y_i(\mathbf{W}\cdot\mathbf{X}_i + b)\right]$$

??? note "Imagem de referência (fórmula do Lagrangiano)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20122.webp)

Essa expressão é obtida reescrevendo as restrições no formato padrão ($y_i(w \cdot x_i + b) \geq 1 \Leftrightarrow 1 - y_i(w\cdot x_i + b) \leq 0$) e combinando-as com a função objetivo $\frac{1}{2}\lVert w \rVert^2$, de modo que, expandindo:

$$L(w,b,\alpha) = \frac{1}{2}\lVert w \rVert^2 + \sum_i \alpha_i - \sum_i \alpha_i y_i(w\cdot x_i + b)$$

??? note "Imagem de referência (aplicação dos Multiplicadores de Lagrange ao SVM)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20123.webp)

**Condições de Karush-Kuhn-Tucker (KKT)**: requisitos necessários para encontrar a solução ótima, garantindo que os pesos, viés e multiplicadores de Lagrange encontrados sejam de fato a melhor solução possível.

- **Gradientes nulos**: o gradiente do Lagrangiano em relação às variáveis primais ($w$ e $b$) deve ser zero.
    - Em relação a $w$: isso implica que o vetor de pesos $w$ é uma combinação linear dos vetores de treinamento.

        $$\nabla_w L = \mathbf{w} - \sum_i \alpha_i y_i \mathbf{x}_i = 0 \quad\Rightarrow\quad \mathbf{w} = \sum_i \alpha_i y_i \mathbf{x}_i$$

        ??? note "Imagem de referência (derivação de w via gradiente nulo)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20124.webp)

            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20125.webp)

        Essa condição revela que apenas os pontos com $\alpha_i > 0$ contribuem para a formação de $w$ — esses pontos são exatamente os vetores de suporte.
    - Em relação a $b$: indica que a solução é balanceada entre as classes, sem viés sistemático para uma classe em particular.

        $$\nabla_b L = -\sum_i \alpha_i y_i = 0 \quad\Rightarrow\quad \sum_i \alpha_i y_i = 0$$

        ??? note "Imagem de referência (derivação da condição sobre b)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20126.webp)

- **Restrições primais satisfeitas**: a solução deve respeitar as restrições originais, garantindo que todos os pontos sejam classificados corretamente fora da margem ou sobre ela.

    $$y_i(\mathbf{w} \cdot \mathbf{x}_i + b) \geq 1, \quad \forall i$$

    ??? note "Imagem de referência (restrição primal)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20127.webp)

- **Multiplicadores não negativos**: os multiplicadores de Lagrange $\alpha$ não podem ser negativos.

    $$\alpha_i \geq 0, \quad \forall i$$

    ??? note "Imagem de referência (não-negatividade dos multiplicadores)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20128.webp)

- **Condições de complementaridade**: o produto entre o multiplicador e a restrição deve ser zero.

    $$\alpha_i\left[y_i(\mathbf{w}\cdot\mathbf{x}_i+b) - 1\right] = 0, \quad \forall i$$

    ??? note "Imagem de referência (condição de complementaridade)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20129.webp)

    Essa condição define a esparsidade do modelo (o fato de depender apenas de alguns pontos). Para que o produto seja zero, há duas situações possíveis: $\alpha_i = 0$ (o ponto não é vetor de suporte, e a restrição pode ser diferente de zero — o ponto está longe da margem) ou restrição $= 0$ (o ponto está exatamente sobre a margem, e nesse caso $\alpha_i$ pode ser positivo — são os vetores de suporte).

**Problema Dual Final**: substituindo as equações derivadas no Lagrangiano, chegamos ao problema que o algoritmo de fato resolve na prática.

$$\text{Maximizar: } W(\alpha) = \sum_i \alpha_i - \frac{1}{2}\sum_i\sum_k \alpha_i\alpha_k y_i y_k(\mathbf{X}_i \cdot \mathbf{X}_k)$$

$$\text{Sujeito a: } \sum_i \alpha_i y_i = 0 \text{ e } \alpha_i \geq 0$$

??? note "Imagem de referência (problema dual final do SVM)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20130.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20131.webp)

Resolvendo o sistema, obtemos os valores de $\alpha$, que determinam os vetores de suporte e, a partir deles, $W$ e $b$:

$$\mathbf{W} = \sum_i \alpha_i y_i \mathbf{x}_i$$

onde $\alpha_i$ são os multiplicadores de Lagrange (não-nulos apenas para os vetores de suporte), $y_i$ as labels das amostras ($-1$ ou $+1$) e $\mathbf{x}_i$ os vetores de características dos vetores de suporte. O bias pode ser calculado usando qualquer vetor de suporte ($\alpha_j > 0$) como $b = y_j - \mathbf{W}^T\mathbf{x}_j$, mas para maior estabilidade recomenda-se a média sobre todos eles:

$$b = \frac{1}{N_{SV}}\sum_{j \in SV}\left(y_j - \mathbf{W}^T\mathbf{x}_j\right)$$

??? note "Imagem de referência (cálculo final de W e b a partir dos vetores de suporte)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20132.webp)

**Processo completo**: (1) resolver o problema dual para obter os valores de $\alpha$; (2) identificar os vetores de suporte — pontos onde $\alpha_i > 0$; (3) calcular $W$ usando a expressão encontrada, apenas com os vetores de suporte; (4) calcular $b$ usando qualquer vetor de suporte ou a média deles; (5) verificar que a condição KKT é satisfeita, $\alpha_i(y_i(W^Tx_i+b)-1)=0$; (6) o hiperplano de decisão final será $h(x) = W^Tx + b$.

Na inferência, um ponto $x$ é classificado pelo sinal de $W\cdot X + b$: classe $+1$ se $W\cdot X + b > 0$, classe $-1$ se $W\cdot X + b < 0$. Formalmente, a função de decisão é $f(x) = \text{sign}(W\cdot X + b)$, equivalente a:

$$h(x_i) = \begin{cases} +1 & \text{se } w\cdot x + b \geq 0 \\ -1 & \text{se } w\cdot x + b < 0 \end{cases}$$

??? note "Imagem de referência (processo completo e regra de inferência do SVM)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20133.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20134.webp)

### SVM Não-Linear

Nem sempre os dados são linearmente separáveis. Uma solução possível é **aumentar a dimensionalidade** dos dados, a fim de encontrar um hiperplano separador (baseado no Teorema de Cover). Funções de **Kernel** podem transformar os dados do espaço original para um espaço de maior dimensão, onde eles se tornam linearmente separáveis (ex: pontos vermelhos e verdes misturados em 2D tornam-se separáveis por um plano ao serem elevados para 3D).

??? note "Imagem de referência (transformação pelo kernel para espaço de maior dimensão)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20135.webp)

Mapear explicitamente para dimensões altas é custoso. O **Kernel Trick** permite calcular o produto escalar nesse espaço de alta dimensão **sem fazer o mapeamento explicitamente**, usando uma função kernel $K(\mathbf{x}_i, \mathbf{x}_j) = \phi(\mathbf{x}_i)^T\phi(\mathbf{x}_j)$ — no caso trivial do kernel linear, $K(x_i,x_j) = x_i^Tx_j$:

??? note "Imagem de referência (definição do kernel trick)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20136.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20139.webp)

**Tipos de kernels:**

| Kernel | Fórmula | Características |
|---|---|---|
| **Linear** | $K(x_i,x_j) = x_i^Tx_j$ | Equivalente ao SVM clássico; bom para muitas features e separabilidade linear; mais rápido e interpretável |
| **Polinomial** | $K(x_i,x_j) = (\gamma x_i^Tx_j + r)^d$, onde $\gamma$ é o parâmetro de escala, $r$ o termo independente e $d$ o grau do polinômio | Útil quando há interação entre features; geralmente usa-se grau baixo (2–3) |
| **RBF (Radial Basis Function)** | $K(x_i,x_j) = \exp(-\gamma\lVert x_i-x_j\rVert^2)$ | Mapeia para espaço infinito-dimensional; funciona bem na maioria dos casos |
| **Sigmóide** | $K(x_i,x_j) = \tanh(\gamma x_i^Tx_j + r)$ | Similar a uma rede neural com uma camada oculta |

??? note "Imagem de referência (fórmulas e fronteiras de decisão para kernel linear, polinomial, RBF e sigmóide)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20137.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20138.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20140.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20141.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20142.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20143.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20144.webp)

### Classificação Multi-Classe

O SVM é binário por natureza, com um único hiperplano separador. Para problemas multiclasse, duas estratégias são usadas:

- **One-vs-Rest (OvR) / One-vs-All (OvA)**: treina $k$ classificadores e escolhe o de maior confiança, $f(x) = \text{argmax}\{f_1(x), f_2(x), \ldots, f_n(x)\}$. É mais rápido, mas sofre com classes desbalanceadas.
- **One-vs-One (OvO)**: para $k$ classes, treina $k(k-1)/2$ classificadores (um para cada par de classes); a decisão é por votação majoritária — mais robusto e performático, mas mais lento ($O(k^2)$).

### Support Vector Regression

A ideia é encontrar um hiperplano que se ajuste aos dados de forma que o máximo número de pontos esteja dentro de uma "faixa de erro" ($\epsilon$-insensitive tube) ao redor dele, penalizando apenas os pontos fora dessa faixa. É a versão análoga do SVM para regressão.

### Vantagens e desvantagens do SVM

| Vantagens | Desvantagens |
|---|---|
| Efetivo em alta dimensão, mesmo quando o número de features supera o de amostras | Não fornece probabilidades nativamente — saída é apenas classificação/valor |
| Memória eficiente — usa apenas os vetores de suporte, resultando em modelo final compacto | Sensível à escala dos dados — normalização obrigatória |
| Versátil com diferentes kernels | Seleção complexa de hiperparâmetros |
| Fundamentação matemática sólida | Performance ruim em datasets muito grandes (lento para milhões de amostras) |
| — | Sensível a ruído e outliers, que podem afetar significativamente a margem |

**Use SVM quando**: os dados têm muitas features, o dataset é pequeno/médio, precisão é mais importante que interpretabilidade, há relações não lineares complexas, e o problema é bem definido.

**Evite SVM quando**: o dataset é muito grande (>100k amostras), você precisa de probabilidades nativas, interpretabilidade é crucial, os dados têm muito ruído, ou os recursos computacionais são limitados.
