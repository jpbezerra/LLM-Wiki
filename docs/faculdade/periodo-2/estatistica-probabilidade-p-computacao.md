# ESTATÍSTICA E PROBABILIDADE P/ COMPUTAÇÃO

Referências da disciplina:

- [cin.ufpe.br/~et586cc](https://www.cin.ufpe.br/~et586cc/)
- [Tabelas estatísticas (IN1119)](https://sites.google.com/a/cin.ufpe.br/in1119/tabelas?authuser=0)

## Probabilidade

### Conceitos de probabilidade

Existem diferentes formas de interpretar o que significa "probabilidade":

- **Clássico** — baseado em espaços amostrais com resultados igualmente prováveis.

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled.webp)

- **Frequentista** — baseado na frequência relativa observada em repetições do experimento.

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%201.webp)

- **Subjetivo** — baseado no grau de crença pessoal sobre a ocorrência de um evento.

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%202.webp)

- **Formal (axiomático)** — baseado nos axiomas de Kolmogorov, que fundamentam matematicamente a probabilidade independentemente de interpretação.

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%203.webp)

### Experimento aleatório

Um **experimento aleatório** é aquele em que há possibilidade de ocorrência de diversos resultados (eventos), sem que se possa prever com certeza qual deles vai ocorrer.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%204.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%205.webp)

### Espaço amostral

O **espaço amostral** ($\Omega$) é o conjunto de todos os resultados possíveis de um experimento. Um resultado do espaço amostral é chamado de **evento**. $\Omega$ pode ser:

- **Quantitativo** — abordagem numérica para a coleta de dados.
    - **Discreto** — resulta de um conjunto finito (ou enumerável) de valores possíveis.

        !!! example
            ??? note "Imagem de referência"
                ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%206.webp)

    - **Contínuo** — resulta de um número infinito de valores possíveis, associados a pontos de uma escala contínua.

        !!! example
            ??? note "Imagem de referência"
                ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%207.webp)

- **Qualitativo** — abordagem não numérica para a coleta de dados.

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%208.webp)

!!! example "Exemplos de espaço amostral"
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%209.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2010.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2011.webp)

### Classe de eventos aleatórios

A **classe de eventos aleatórios** é o conjunto de todos os subconjuntos (eventos) do espaço amostral — ou seja, o conjunto das partes de $\Omega$.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2012.webp)

**Propriedades**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2013.webp)

**Operações sobre eventos**

- **União** ($A \cup B$):

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2014.webp)

- **Interseção** ($A \cap B$):

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2015.webp)

- **Complementação** ($A^c$ ou $\overline{A}$):

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2016.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2017.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2018.webp)

**Propriedades das operações**

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2019.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2020.webp)

**Partição**

Uma **partição** do espaço amostral é uma coleção de eventos mutuamente exclusivos cuja união é o próprio $\Omega$.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2021.webp)

**Eventos mutuamente exclusivos**

Dois eventos são **mutuamente exclusivos** (ou disjuntos) quando não podem ocorrer simultaneamente, isto é, $A \cap B = \emptyset$.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2022.webp)

### Experimentos de contagem

Técnicas de contagem (análise combinatória) são usadas para calcular o número de resultados possíveis em experimentos complexos, essencial para calcular probabilidades no conceito clássico.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2023.webp)

**Combinação** — escolha de $k$ elementos de um conjunto de $n$, **sem** considerar a ordem: $\binom{n}{k} = \dfrac{n!}{k!(n-k)!}$.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2024.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2025.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2026.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2027.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2028.webp)

**Permutação** — arranjo de $n$ elementos **considerando a ordem**: $P_n = n!$ (ou $\dfrac{n!}{(n-k)!}$ para arranjos de $k$ elementos escolhidos entre $n$).

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2029.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2030.webp)

### Teoremas de probabilidade

!!! example "Teorema 1"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2031.webp)

!!! example "Teorema 2"
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2032.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2033.webp)

!!! example "Teorema 3"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2034.webp)

!!! example "Teorema 4"
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2035.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2036.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2037.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2038.webp)

### Probabilidades dos espaços amostrais

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2039.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2040.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2041.webp)

### Exercício

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2042.webp)

| Item | Probabilidade |
|---|---|
| a | $30/55$ |
| b | $27/55$ |
| c | $13/55$ |
| d | $42/55$ |
| e | $13/55$ |
| f | $15/55$ |

## Probabilidade condicional

A **probabilidade condicional** $P(A \mid B)$ mede a probabilidade de $A$ ocorrer, dado que sabemos que $B$ já ocorreu.

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2043.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2044.webp)

!!! example "Exemplo 1 — lançamento de dois dados"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2045.webp)

!!! example "Exemplo 2"
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2046.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2047.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2048.webp)

### Teorema do produto

O **teorema do produto** permite calcular a probabilidade da interseção de dois eventos a partir da probabilidade condicional: $P(A \cap B) = P(A \mid B) \cdot P(B)$.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2049.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2050.webp)

### Independência estatística

Dois eventos $A$ e $B$ são **estatisticamente independentes** quando a ocorrência de um não afeta a probabilidade do outro: $P(A \mid B) = P(A)$, o que equivale a $P(A \cap B) = P(A) \cdot P(B)$.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2051.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2052.webp)

### Teorema de Bayes

O **Teorema de Bayes** permite "inverter" uma probabilidade condicional, relacionando $P(A \mid B)$ com $P(B \mid A)$:

$$P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$$

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2053.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2054.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2055.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2056.webp)

## Variáveis aleatórias

Uma **variável aleatória** é uma variável que assume um único valor numérico, determinado pelo acaso, para cada resultado de um experimento.

- **Discreta** — tem um número finito de valores, ou uma quantidade **enumerável** de valores ("enumerável" significa que, mesmo havendo infinitos valores possíveis, eles podem ser associados a um processo de contagem, como os números naturais).

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2057.webp)

- **Contínua** — tem infinitos valores possíveis, associados a medidas em uma escala contínua, sem "pulos" ou interrupções.

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2058.webp)

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2059.webp)

### Função de probabilidade (distribuição de probabilidade)

É um gráfico, tabela ou fórmula que dá a probabilidade de cada valor possível da variável aleatória — a associação entre a variável aleatória e sua probabilidade.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2060.webp)

**Representações**

- Gráfica:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2061.webp)

- Tabela:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2062.webp)

**Função de uma variável aleatória**

Qualquer função de uma variável aleatória também é, ela mesma, uma variável aleatória.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2063.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2064.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2065.webp)

### Função de distribuição (de repartição)

Seja $X$ uma variável aleatória discreta. A função de distribuição $F(x)$ é definida como a probabilidade de que $X$ assuma um valor menor ou igual a $x$: $F(x) = P(X \leq x)$.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2066.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2067.webp)

**Propriedades**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2068.webp)

### Função de densidade de probabilidade (fdp)

Seja $X$ uma variável aleatória contínua. A função de densidade de probabilidade $f(x)$ satisfaz as seguintes condições (não-negatividade e integral total igual a 1):

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2069.webp)

!!! note
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2070.webp)

!!! example "Exemplos"
    1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2071.webp)

        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2072.webp)

    2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2073.webp)

        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2074.webp)

    3. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2075.webp)

        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2076.webp)

    4. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2077.webp)

        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2078.webp)

        (Utiliza o conceito de esperança matemática, abordado a seguir.)

## Medidas de variáveis aleatórias

### Medidas de posição

#### Esperança matemática (valor esperado ou média)

O **valor esperado** de uma variável aleatória é a soma do produto de cada valor possível pela sua respectiva probabilidade — é um número real, e também pode ser visto como uma **média ponderada**. Notação: $\mu$ ou $\mu_X$.

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2079.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2080.webp)

**Esperança de uma variável discreta**

Seja $X$ uma variável aleatória discreta com valores possíveis $x_1, x_2, \ldots, x_n$, e seja $p(x_i) = P(X = x_i)$, $i = 1, \ldots, n$. O valor esperado de $X$ é:

$$E(X) = \sum_{i=1}^{n} x_i \cdot p(x_i)$$

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2081.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2082.webp)

**Esperança de uma variável contínua**

Seja $X$ uma variável aleatória contínua com função de densidade $f(x)$. O valor esperado de $X$ é:

$$E(X) = \int_{-\infty}^{\infty} x \cdot f(x)\, dx$$

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2083.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2084.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2085.webp)

**Propriedades**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2086.webp)

!!! tip "Interpretação prática"
    Do ponto de vista estatístico, a média pode indicar a "honestidade" de um determinado evento: quando a média tende a um valor menor que o esperado por acaso, isso pode sugerir que o evento não é justo (por exemplo, um jogo manipulado).

#### Mediana

A **mediana** de uma variável aleatória é o valor que divide a distribuição em duas partes iguais, ou seja, $F(M_d) = 0{,}5$, onde $M_d$ é a mediana e $F(X)$ é a função de distribuição.

**Aplicações**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2087.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2088.webp)

#### Moda

- **Definição discreta** — o valor de $X$ com **maior probabilidade**.
- **Definição contínua** — o valor de $X$ com **maior densidade**.

!!! example
    Discreta:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2089.webp)

    Contínua:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2090.webp)

### Medidas de dispersão

#### Variância

A **variância** de uma variável aleatória mede o quanto seus valores se afastam, em média, da esperança:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2091.webp)

- Para $X$ **discreta**:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2092.webp)

    A variância de $X$ é o somatório de $(x_i - E(X))^2$ ponderado pela probabilidade $p(x_i)$.

- Para $X$ **contínua**:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2093.webp)

    A variância de $X$ é a integral, de $-\infty$ a $+\infty$, de $(x - E(X))^2 \cdot f(x)$.

**Propriedades**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2094.webp)

#### Desvio padrão

O **desvio padrão** é a raiz quadrada da variância: $\sigma = \sqrt{\text{Var}(X)}$.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2095.webp)

### Exemplos

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2096.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2097.webp)

3. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2098.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%2099.webp)

4. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20100.webp)

    (Exemplo ainda não totalmente compreendido — revisar com o material da disciplina.)

5. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20101.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20102.webp)

    (Resolução possivelmente contém erro — revisar.)

## Distribuições de probabilidade

### Modelos de distribuição discretas

As distribuições discretas mais comuns compartilham a ideia de "ensaios" (tentativas) com dois ou mais resultados possíveis. A tabela a seguir resume as principais:

| Distribuição | Cenário típico | $E(X)$ | $\text{Var}(X)$ |
|---|---|---|---|
| Bernoulli | Um único ensaio, sucesso/fracasso | $p$ | $pq$ |
| Binomial | $n$ ensaios independentes, com reposição | $np$ | $npq$ |
| Geométrica | Ensaios até o primeiro sucesso | $1/p$ | $q/p^2$ |
| Poisson | Ocorrências em um intervalo de tempo/espaço | $\lambda$ | $\lambda$ |
| Hipergeométrica | Amostragem sem reposição | — | — |

#### Distribuição de Bernoulli

Seja $X$ uma variável aleatória com dois resultados possíveis: fracasso ou sucesso. A probabilidade de sucesso é $P(X=1) = p$, e a de fracasso é $P(X=0) = 1-p = q$.

- Valor esperado: $E(X) = \mu_X = p$.
- Variância: $\text{Var}(X) = \sigma^2 = pq$.

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20103.webp)

#### Distribuição binomial

Modela sucessos ou fracassos **sucessivos e independentes** (como ensaios com reposição), em que a probabilidade $p$ (e $1-p$) é a mesma em cada ensaio.

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20104.webp)

**Função de probabilidade**

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20105.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20106.webp)

Seja $X$ uma variável aleatória binomial com parâmetros $n$ (número de ensaios) e $p$ (probabilidade de sucesso): $X \in \{0, 1, 2, \ldots, n\}$.

- Valor esperado: $E(X) = \mu_X = np$.
- Variância: $\text{Var}(X) = \sigma^2 = npq$.

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20107.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20108.webp)

#### Distribuição geométrica

Modela o número de tentativas sucessivas **até o primeiro sucesso**, com dois resultados possíveis por tentativa, probabilidades constantes ($p$ e $1-p$) e ensaios independentes (com reposição).

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20109.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20110.webp)

**Função de probabilidade**

Considerando uma sequência de ensaios de Bernoulli, a distribuição geométrica dá a probabilidade de que sejam necessários $k$ ensaios até o primeiro sucesso:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20111.webp)

onde $p$ é a probabilidade de sucesso, $(1-p)$ a de fracasso e $k$ o número de ensaios.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20112.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20113.webp)

    (O expoente correto no denominador/contagem de ensaios é $k - 1$, não $k$.)

#### Distribuição de Poisson

Modela o número de ocorrências de um evento em um intervalo específico de tempo ou espaço.

!!! example "Exemplos de aplicação"
    Erros tipográficos por página; defeitos por unidade de área/comprimento em uma peça fabricada; mortes por ataque cardíaco por ano.

**Propriedades**

- A probabilidade de uma ocorrência é a mesma para quaisquer dois intervalos de igual tamanho.
- A ocorrência (ou não) em um intervalo é independente da ocorrência em qualquer outro intervalo.

**Função de probabilidade**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20114.webp)

Onde:

- $X$ é o número de ocorrências (sucessos).
- $P(X)$ é a probabilidade de $X$ ocorrências em um intervalo.
- $\lambda$ é o valor esperado (número médio de ocorrências no intervalo).
- $e$ é o número de Euler ($\approx 2{,}71828$).
- Valor esperado: $E(X) = \lambda$.
- Variância: $\text{Var}(X) = \lambda$.

!!! example "Exemplo 1"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20115.webp)

!!! example "Exemplo 2"
    Numa fita de som, há um defeito a cada 200 pés. Qual é a probabilidade de que:

    **a) em 500 pés não aconteça nenhum defeito?**

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20116.webp)

    **b) em 800 pés ocorram pelo menos 3 defeitos?**

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20117.webp)

#### Distribuição hipergeométrica

Semelhante à binomial, mas composta por $r$ ensaios **sem reposição** — ou seja, os ensaios passam a ser **dependentes**. O conjunto é composto por dois tipos de objetos (dois resultados possíveis).

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20118.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20119.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20120.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20121.webp)

**Função de probabilidade**

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20122.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20123.webp)

#### Exemplos (distribuições discretas)

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20124.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20125.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20126.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20127.webp)

3. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20128.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20129.webp)

### Modelos de distribuição contínuas

#### Distribuição uniforme

Considera um intervalo $[a, b]$ dentro do qual qualquer valor é igualmente provável.

!!! example
    Suponha que o tempo de voo possa ser qualquer valor no intervalo entre 120 e 140 minutos; seja $X$ a variável aleatória que representa o tempo de voo de uma aeronave viajando de Chicago a Nova York.

**Função de probabilidade**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20130.webp)

**Gráfico**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20131.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20132.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20133.webp)

#### Distribuição exponencial

Útil para descrever o tempo necessário para completar uma tarefa.

!!! example "Exemplos de aplicação"
    Tempo entre chegadas de pacotes em um roteador; tempo de vida de aparelhos; tempo de espera em restaurantes ou caixas de banco.

- Parâmetro: $\lambda$ (média ou valor esperado).
- Está intimamente ligada à distribuição de Poisson (o tempo entre eventos de Poisson segue uma exponencial).

**Função de probabilidade**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20134.webp)

O $\lambda$ aqui segue a mesma lógica do $\lambda$ da distribuição de Poisson.

**Gráfico**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20135.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20136.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20137.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20138.webp)

    O resultado final é a soma de uma parte com a outra.

#### Distribuição normal

Usada em uma ampla variedade de aplicações práticas, para variáveis como altura, peso, medições e índices em geral.

- Parâmetros: $\mu$ (média) e $\sigma$ (desvio padrão).

!!! example
    Os salários dos diretores de empresas em São Paulo se distribuem normalmente, com média de R\$ 20.000,00 e desvio padrão de R\$ 500,00.

**Função de probabilidade**

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20139.webp)

**Gráfico**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20140.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20141.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20142.webp)

#### Exemplos (distribuições contínuas)

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20143.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20144.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20145.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20146.webp)

3. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20147.webp)

    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20148.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20149.webp)

    Observação: `0,31` é o Z-Score correspondente a `0,12` na tabela da normal.

### Exemplos gerais sobre distribuições

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20150.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20151.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20152.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20153.webp)

3. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20154.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20155.webp)

4. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20156.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20157.webp)

5. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20158.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20159.webp)

6. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20160.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20161.webp)

7. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20162.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20163.webp)

## Análise exploratória

### Tabela estatística

Toda tabela estatística deve ter: **cabeçalho** (breve descrição do propósito), **corpo** (os registros de dados) e **rodapé** (fonte dos dados).

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20164.webp)

### Séries estatísticas

Uma **série estatística** é qualquer tabela que apresenta a distribuição de um conjunto de dados em função da época (fator temporal), do local (onde o fenômeno ocorre) ou da espécie (o fato/fenômeno em si).

| Tipo | Fator variável | Fatores fixos |
|---|---|---|
| **Temporal (cronológica)** | Época | Local e espécie |
| **Geográfica (histórica)** | Local | Época e espécie |
| **Específica (categórica)** | Espécie | Época e local |

!!! example "Série temporal"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20165.webp)

!!! example "Série geográfica"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20166.webp)

!!! example "Série específica"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20167.webp)

**Distribuições de frequência** — tabela em que os valores da variável não aparecem individualmente, mas agrupados em classes.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20168.webp)

### População e amostra

- **População** — conjunto de elementos que compartilham uma determinada característica. Pode ser finita ou infinita (algumas populações finitas são tratadas como infinitas para fins práticos).
- **Amostra** — qualquer subconjunto **não vazio** da população, com número de elementos menor que o da população.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20169.webp)

A escolha de como selecionar a amostra depende, entre outros fatores, do grau de conhecimento sobre a população e dos recursos disponíveis. O objetivo é que a amostra seja o mais representativa possível da população de origem.

**Tipos de amostragem**

- **Amostragem aleatória** — cada elemento é retirado aleatoriamente de toda a população (com ou sem reposição); toda amostra possível tem a mesma probabilidade de ser selecionada.

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20170.webp)

- **Amostragem estratificada** — subdivide a população em pelo menos dois grupos (estratos) que compartilham alguma característica, e depois coleta uma amostra de cada estrato (tipicamente por amostragem aleatória dentro de cada um).

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20171.webp)

- **Amostragem sistemática** — usada quando os elementos da população já estão ordenados, e a retirada ocorre periodicamente (por exemplo, a cada $k$-ésimo elemento).

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20172.webp)

### Variável (estatística)

Uma **variável** é uma característica observável nos elementos da população, com pelo menos um resultado possível para cada elemento observado.

- **Qualitativa** — o resultado é um atributo ou qualidade.
    - **Ordinal** — admite uma ordenação natural entre as categorias.

        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20173.webp)

    - **Nominal** — não existe ordenação entre as categorias.

        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20174.webp)

- **Quantitativa** — o resultado é um número em uma escala pré-determinada.
    - **Discreta** — resultados possíveis são números inteiros (ex.: número de alunos).
    - **Contínua** — o resultado está em um intervalo dos números reais (ex.: atraso de transmissão de bytes em uma rede).

### Gráficos

Gráficos representam resultados obtidos, permitindo tirar conclusões sobre a evolução de um fenômeno ou sobre como se relacionam os valores de uma série.

- **Gráfico de barras** (barras horizontais):

    ??? note "Imagem de referência"
        ![image.png](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/image.webp)

- **Gráfico de colunas** (barras verticais), útil para mostrar alterações ao longo do tempo ou comparar itens:

    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20175.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20176.webp)

- **Gráfico de setor (pizza)**, útil para mostrar a importância relativa de proporções, trabalhando com porcentagens:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20177.webp)

- **Gráfico de hastes**:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20178.webp)

- **Histogramas** — representação gráfica de uma distribuição de frequências por meio de retângulos justapostos.

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20179.webp)

**Distribuição de frequência**

O método mais útil para descrever os resultados de uma variável é a **distribuição de frequência**: uma tabela em que os valores não aparecem individualmente, mas agrupados em classes.

!!! warning "Cuidado ao escolher o número de classes"
    - Com **muitos** intervalos, corremos o risco de não realçar aspectos relevantes (ruído em excesso).
    - Com **poucos** intervalos, os grupos ficam muito abrangentes, impedindo maior precisão.

**Polígono de frequências** — representação gráfica da distribuição de frequências, usando os pontos médios dos intervalos de classe, conectados por segmentos de linha.

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20180.webp)

**Polígono de frequência acumulada** — cada ponto do gráfico representa a soma de todas as frequências das classes anteriores, mais a frequência da classe correspondente ao ponto.

!!! example
    Tabela:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20181.webp)

    Polígono de frequência acumulada:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20182.webp)

#### Como construir uma tabela de distribuição de frequência

!!! example "Passo a passo"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20183.webp)

    **1º passo — determinar a amplitude total**: maior valor menos menor valor. Nesse caso, $18{,}1 - 4{,}7 = 13{,}4$.

    **2º passo — estimar o número de intervalos.** Dois métodos comuns:

    - Seja $n$ o número de observações: para $n > 25$, $K = \sqrt{n}$; para $n \leq 25$, $K = 5$. Nesse exemplo, $K = \sqrt{50} \approx 7{,}07$.
    - **Fórmula de Sturges**: $K = 1 + 3{,}22 \log n$. Nesse caso, $K = 1 + 3{,}22 \log 50 \approx 7$.

    Dada a importância de escolher um número razoável de intervalos, vamos com $K = 7$.

    **3º passo — estimar a amplitude dos intervalos**: dividimos a amplitude total pelo número de intervalos. Nesse caso, $h = 13{,}4 / 7 = 1{,}914 \approx 1{,}92$.

    **4º passo — esquematizar a tabela** de acordo com as informações anteriores:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20184.webp)

**Diagramas de dispersão** — usados para identificar se existe correlação (forte, fraca, moderada, positiva, negativa) entre duas variáveis.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20185.webp)

**Gráfico de curvas** — usado em processos para acompanhar a evolução de uma variável em relação a um ou mais limites existentes.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20186.webp)

!!! tip "Considerações sobre a escolha do gráfico"
    Gráficos setoriais (pizza) são particularmente úteis para visualizar diferenças entre poucas classes, mas não acomodam bem muitas categorias. Nesse caso, é melhor reagrupar as categorias menos importantes em um grupo "outros", ou usar um gráfico de barras com as categorias separadas.

**Melhores gráficos para cada tipo de dado**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20187.webp)

### Exercício

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20188.webp)

## Medidas estatísticas descritivas

Ferramentas básicas para medir e descrever características de um conjunto de dados.

### Medidas de posição central

Representam um fenômeno pelo seu valor "médio" — o valor em torno do qual os dados tendem a se concentrar.

#### Média

É o valor médio de uma distribuição, calculado segundo uma regra fixada a priori, usado para representar o conjunto de valores. Representada por $\bar{x}$.

=== "Aritmética"
    $$\bar{x} = \frac{1}{n}\sum_{i=1}^n x_i$$

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20189.webp)

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20190.webp)

    **Para dados agrupados:**

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20191.webp)

    !!! example
        ??? note "Imagens de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20192.webp)

            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20193.webp)

=== "Ponderada"
    É uma média aritmética em que cada ocorrência tem um peso específico.

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20194.webp)

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20195.webp)

=== "Harmônica"
    Equivale ao inverso da média aritmética dos inversos de $n$ valores.

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20196.webp)

=== "Geométrica"
    É a raiz de ordem $n$ do produto dos valores da amostra.

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20197.webp)

!!! note "Relação entre as médias"
    As médias geométrica e harmônica são sempre **menores ou, no máximo, iguais** à aritmética. A igualdade só ocorre quando todos os valores da amostra são idênticos. Quanto maior a variabilidade dos dados, maior a diferença entre a média aritmética e as médias harmônica/geométrica.

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20198.webp)

#### Mediana

É o valor que, com os dados ordenados, separa a metade inferior da amostra da metade superior.

- Se $n$ é **ímpar**, a mediana é o valor central:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20199.webp)

- Se $n$ é **par**, a mediana é a média simples dos dois valores centrais:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20200.webp)

**Para dados agrupados**: calcula-se $n/2$, identifica-se em qual classe esse valor se encontra (a partir das frequências acumuladas), e aplica-se a fórmula:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20201.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20202.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20203.webp)

#### Moda

É o valor que ocorre com maior frequência; numa amostra, a moda pode não existir, ou pode ser múltipla (amostra **multimodal**).

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20204.webp)

**Moda para dados agrupados** — usa-se a **fórmula de King**:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20205.webp)

Onde:

- $l$ — limite inferior da classe modal.
- $\Delta_1$ — diferença entre a frequência da classe modal e a da classe anterior.
- $\Delta_2$ — diferença entre a frequência da classe modal e a da classe posterior.
- $h$ — amplitude da classe modal.

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20206.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20207.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20208.webp)

### Medidas de dispersão

Quantificam o quanto os valores da amostra estão afastados (dispersos) em relação à média amostral.

**Amplitude total** — diferença entre o maior e o menor valor do conjunto de dados.

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20209.webp)

**Desvio padrão** — mede a dispersão dos valores em torno da média. Representado por $s$ (amostral) e $\sigma$ (populacional).

- Para uma população de $N$ indivíduos:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20210.webp)

- Para uma amostra de $n$ observações:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20211.webp)

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20212.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20213.webp)

**Dados agrupados** — usa-se a mesma fórmula, mas cada termo do somatório é ponderado pela frequência absoluta da classe, e $x_i$ passa a ser o ponto médio (a "média") da classe.

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20214.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20215.webp)

**Coeficiente de variação** — para um conjunto de dados amostrais ou populacionais, expresso como percentual, descreve o desvio padrão relativo à média:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20216.webp)

É uma medida **adimensional**, útil para comparar a dispersão de amostras/populações em unidades diferentes. Desvantagem: perde utilidade quando a média está próxima de zero.

**Variância** — medida de dispersão igual ao quadrado do desvio padrão:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20217.webp)

!!! warning
    A variância não é expressa nas mesmas unidades dos dados originais (é o quadrado da unidade original), o que dificulta sua interpretação direta.

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20218.webp)

**Amplitude interquartílica** — amplitude do intervalo entre o primeiro e o terceiro quartil, representada por $IQ$ (ou $Q$):

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20219.webp)

É uma medida de variabilidade robusta, pouco afetada por dados atípicos (*outliers*); tem relação com o desvio padrão:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20220.webp)

### Medidas de posição (separatrizes)

Dividem a área de uma distribuição de frequência em regiões de áreas iguais.

**Quartil** — qualquer um dos três valores que divide o conjunto ordenado de dados em 4 partes iguais; cada parte representa $1/4$ da amostra ou população.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20221.webp)

**Para dados agrupados:**

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20222.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20223.webp)

**Percentil** — divide o conjunto ordenado de dados em 100 partes iguais, cada parte representando $1/100$ da amostra. O $k$-ésimo percentil $P_k$ corresponde à frequência cumulativa de $N \cdot k/100$, onde $N$ é o tamanho amostral.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20224.webp)

**Para dados agrupados:**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20225.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20226.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20227.webp)

**Relações entre quartil e percentil**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20228.webp)

### Medida de assimetria

Permite analisar uma distribuição a partir das relações entre moda, média e mediana — graficamente, ou apenas pelos valores numéricos. Uma distribuição é dita **simétrica** quando moda, média e mediana coincidem; caso contrário, é **assimétrica**.

Para calcular a assimetria, usa-se o **coeficiente de assimetria de Pearson**:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20229.webp)

Onde $\bar{x}$ é a média aritmética, $M_o$ é a moda e $s$ é o desvio padrão. O coeficiente assume valores entre $-1$ e $+1$.

!!! example "Curvas assimétricas"
    - Coeficiente $> 0$ (assimetria positiva, cauda à direita):

        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20230.webp)

    - Coeficiente $< 0$ (assimetria negativa, cauda à esquerda):

        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20231.webp)

### Curtose

Mede o grau de "achatamento" de uma distribuição em relação a uma curva normal de referência. Para calcular, usa-se o **coeficiente de Pearson**:

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20232.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20233.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20234.webp)

### Exercícios

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20235.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20236.webp)

3. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20237.webp)

4. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20238.webp)

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20239.webp)

5. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20240.webp)

    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20241.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20242.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20243.webp)

6. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20244.webp)

    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20245.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20246.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20247.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20248.webp)

### Exemplos adicionais

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20249.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20250.webp)

3. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20251.webp)

## Estimação

### Estatística descritiva vs. inferência estatística

A **estatística descritiva** tem por objetivo resumir ou descrever características importantes de dados populacionais ou amostrais já conhecidos. Já a **inferência estatística** é o processo de tirar conclusões (ou generalizações) sobre uma população, usando apenas informações de uma amostra dela.

### Estimativa

Um **estimador** é uma estatística usada para obter uma aproximação de um parâmetro populacional.

**Estimativa pontual** — um único valor usado para aproximar o parâmetro. A média amostral é a melhor estimativa pontual para a média populacional; a variância amostral, para a variância populacional.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20252.webp)

**Estimativa intervalar** — um intervalo de valores que contém a média da população com uma determinada probabilidade de acerto. O **intervalo de confiança** está associado a um **grau de confiança**, que mede o quão certos estamos de que o intervalo de fato contém o parâmetro populacional.

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20253.webp)

**Variância conhecida** (usa-se a distribuição normal):

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20254.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20255.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20256.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20257.webp)

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20258.webp)

**Variância desconhecida** (usa-se a distribuição t-Student):

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20259.webp)

**Grau de liberdade** — o número de valores amostrais que podem variar livremente, depois que certas restrições são impostas aos dados.

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20260.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20261.webp)

Com isso, o intervalo de confiança é $\bar{x} - E \leq \mu \leq \bar{x} + E$, onde $E$ é a margem de erro calculada pela fórmula do t-Student acima.

**Intervalo de confiança (resumo)**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20262.webp)

!!! example
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20263.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20264.webp)

### Exemplos

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20265.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20266.webp)

## Teste de hipótese

### Definição

Uma **hipótese estatística** é uma afirmação acerca dos parâmetros de uma ou mais populações, ou acerca da distribuição da população — é uma afirmação sobre a **população**, não sobre a amostra.

Normalmente, formulam-se duas hipóteses:

- $H_0$ — **hipótese nula**, a hipótese que, a princípio, não queremos rejeitar sem evidência suficiente.
- $H_a$ — **hipótese alternativa**, aceita quando não é possível sustentar $H_0$ como verdadeira.

!!! example
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20267.webp)

### Formas de hipótese

- **Bilateral**:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20268.webp)

- **Unilateral à direita**:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20269.webp)

- **Unilateral à esquerda**:

    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20270.webp)

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20271.webp)

### Erros de decisão

| | $H_0$ verdadeira | $H_0$ falsa |
|---|---|---|
| **Rejeitar $H_0$** | Erro Tipo I ($\alpha$) | Decisão correta |
| **Não rejeitar $H_0$** | Decisão correta | Erro Tipo II ($\beta$) |

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20272.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20273.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20274.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20275.webp)

### Como realizar testes de hipótese

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20276.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20277.webp)

!!! note
    Usa-se a distribuição t-Student quando a variância é desconhecida, com $n - 1$ graus de liberdade.

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20278.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20279.webp)

### Testes de hipótese em diferentes formas

=== "Bilateral"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20280.webp)

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20281.webp)

=== "Unilateral à direita"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20282.webp)

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20283.webp)

=== "Unilateral à esquerda"
    ??? note "Imagem de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20284.webp)

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20285.webp)

### Exemplos

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20286.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20287.webp)

### Teste de hipóteses para duas médias

**Variâncias desconhecidas** — usa-se a distribuição t-Student. A estatística do teste é:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20288.webp)

Onde $\bar{x}_1$ e $\bar{x}_2$ são as médias amostrais, $n_1$ e $n_2$ os tamanhos das amostras, e $S_1^2$ e $S_2^2$ as variâncias amostrais das duas populações.

O valor $t$ calculado é comparado a um valor crítico da tabela t-Student, com $\min\{n_1 - 1, n_2 - 1\}$ graus de liberdade (em R, usa-se `qt(1 - nível_de_significância, min(n1 - 1, n2 - 1))`).

**Variâncias conhecidas**:

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20289.webp)

**Formas**

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20290.webp)

=== "Bilateral"
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20291.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20292.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20293.webp)

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20294.webp)

=== "Unilateral à direita"
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20295.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20296.webp)

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20297.webp)

=== "Unilateral à esquerda"
    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20298.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20299.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20300.webp)

    !!! example
        ??? note "Imagem de referência"
            ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20301.webp)

**Exemplos**

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20302.webp)

    ??? note "Imagens de referência"
        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20303.webp)

        ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20304.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20305.webp)

### Procedimento geral para teste de hipótese

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20306.webp)

Para o 5º passo:

??? note "Imagens de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20307.webp)

    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20308.webp)

### Como interpretar um teste de hipótese

??? note "Imagem de referência"
    ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20309.webp)

### Exemplos finais

1. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20310.webp)

2. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20311.webp)

3. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20312.webp)

4. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20313.webp)

5. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20314.webp)

6. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20315.webp)

7. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20316.webp)

8. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20317.webp)

9. ![Untitled](../../assets/faculdade/periodo2/estatistica-probabilidade-p-computacao/Untitled%20318.webp)

---

Ver também: [Assunções da regressão linear](estatistica-probabilidade-p-computacao/assuncoes-da-regressao-linear.md)
