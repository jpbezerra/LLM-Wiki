# MODELOS NÃO SUPERVISIONADOS

## K-Means

O K-Means é um dos algoritmos de clustering mais populares, devido à sua simplicidade e eficiência computacional. O objetivo é particionar o conjunto de dados em $K$ grupos, onde $K$ é um parâmetro pré-definido, minimizando uma função de custo — a medida de distorção $J$ — que é a soma dos quadrados das distâncias de cada ponto ao seu centróide atribuído.

??? note "Imagem de referência (exemplo de fronteira de decisão do K-Means em uma iteração)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20145.webp)

**Passos do algoritmo:**

1. **Inicialização**: escolher $K$ centróides iniciais $\mu_k$ aleatoriamente ou a partir de uma subamostra dos dados.
2. **Iterar até a convergência**:
    - *Fase de Associação (Passo E)*: atribuir cada ponto $x_n$ ao cluster cujo centróide $\mu_k$ é o mais próximo (geralmente por distância euclidiana), definindo variáveis indicadoras binárias $r_{nk} \in \{0, 1\}$.
    - *Fase de Atualização (Passo M)*: recalcular os centróides $\mu_k$ como a média de todos os pontos atualmente atribuídos ao cluster $k$.

### Propriedades e limitações

O algoritmo garante convergência para um **mínimo local** da função de distorção $J$ em um número finito de iterações, pois cada passo reduz o valor de $J$. Suas limitações críticas são:

- **Escolha de $K$**: o número de clusters precisa ser definido *a priori*.
- **Mínimos locais**: a solução final depende fortemente da inicialização — é comum rodar o algoritmo várias vezes com inicializações diferentes e escolher o resultado de menor erro.
- **Sensibilidade a outliers**: como utiliza a média quadrática, outliers podem deslocar significativamente os centróides. O **K-Medoids** é uma alternativa mais robusta, que usa pontos de dados reais (medóides) como centros em vez da média.
- **Forma dos clusters**: ao usar distância euclidiana, o K-Means pressupõe implicitamente que os clusters são esféricos e de tamanhos similares — falhando em detectar clusters alongados ou com formas complexas.

## Gaussian Mixture Models (GMM)

Enquanto o K-Means faz uma "atribuição rígida" (um ponto pertence a apenas um cluster), modelos probabilísticos como o GMM permitem "atribuições suaves" (probabilidades de pertencimento). O GMM assume que os dados são gerados por uma combinação linear de $K$ distribuições gaussianas, com a densidade probabilística dada por:

$$p(x) = \sum_{k=1}^{K}\pi_k \mathcal{N}(x \mid \mu_k, \Sigma_k)$$

??? note "Imagem de referência (fórmula da densidade do GMM)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20146.webp)

Onde $\pi_k$ são os coeficientes de mistura (probabilidades *a priori*), $\mu_k$ são as médias e $\Sigma_k$ são as matrizes de covariância de cada componente.

### Algoritmo Expectation-Maximization (EM)

Para treinar um GMM, utiliza-se o algoritmo EM, que generaliza a lógica do K-Means para encontrar os parâmetros que maximizam a verossimilhança dos dados.

- **Passo E (Expectativa)**: calcula a responsabilidade $\gamma(z_{nk})$ — a probabilidade *a posteriori* de que o componente $k$ gerou o ponto $n$, usando os parâmetros atuais:

    $$\gamma(z_{nk}) = \frac{\pi_k \mathcal{N}(x_n \mid \mu_k, \Sigma_k)}{\sum_j \pi_j \mathcal{N}(x_n \mid \mu_j, \Sigma_j)}$$

    ??? note "Imagem de referência (fórmula da responsabilidade no Passo E)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20147.webp)

- **Passo M (Maximização)**: reestima os parâmetros ($\mu_k$, $\Sigma_k$, $\pi_k$) usando as responsabilidades calculadas — por exemplo, a nova média $\mu_k$ é a média ponderada de todos os dados, onde o peso é a responsabilidade do cluster $k$ para aquele ponto.

### Relação com o K-Means

O K-Means é um **caso limite** do GMM: se considerarmos um GMM em que todas as matrizes de covariância são proporcionais à identidade ($\epsilon I$) e fizermos a variância $\epsilon \to 0$, as responsabilidades se tornam binárias (0 ou 1), resultando exatamente na atribuição rígida do K-Means.

## Mapas Auto-Organizáveis (SOM — Mapas de Kohonen)

Os SOM são redes neurais inspiradas na organização topológica do córtex cerebral. Diferente do K-Means e do GMM, o SOM foca na preservação da topologia e na visualização de dados.

??? note "Imagem de referência (arquitetura do SOM: camada de entrada conectada a um grid/output layer de nodos, com nodo vencedor destacado)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20148.webp)

A rede aprende a mapear dados de entrada de alta dimensão em um grid (reticulado) de neurônios, geralmente 2D, preservando as relações de vizinhança. Seu funcionamento se baseia em três princípios:

- **Competição**: os neurônios competem para ser ativados por um padrão de entrada; apenas um (o vencedor, ou *Best Matching Unit* — BMU) "ganha".
- **Cooperação**: o vencedor ativa seus vizinhos no reticulado através de conexões laterais, com magnitude definida por uma função de vizinhança topológica $h_{j,i}$ (geralmente uma Gaussiana centrada no vencedor).
- **Adaptação**: os pesos sinápticos do vencedor e de seus vizinhos são ajustados para se tornarem mais parecidos com o vetor de entrada.

**Algoritmo:**

1. **Inicialização**: os pesos sinápticos $w_j$ são inicializados com valores pequenos aleatórios.
2. **Amostragem**: um vetor de entrada $x$ é escolhido do conjunto de dados.
3. **Correspondência (*Matching*)**: encontra-se o neurônio vencedor $i(x)$, cujo vetor de pesos é mais próximo de $x$ (menor distância euclidiana):

    $$i(x) = \arg\min_j \lVert x - w_j \rVert$$

    ??? note "Imagem de referência (fórmula do neurônio vencedor)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20149.webp)

4. **Atualização**: ajustam-se os pesos de todos os neurônios $j$ usando a regra de atualização:

    $$w_j(n+1) = w_j(n) + \eta(n)\, h_{j,i(x)}(n)\, \left(x - w_j(n)\right)$$

    ??? note "Imagem de referência (regra de atualização dos pesos do SOM)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20150.webp)

    Onde $\eta(n)$ é a taxa de aprendizado e $h_{j,i}(x)$ é a função de vizinhança, ambas decaindo com o tempo $n$.

5. **Continuação**: repete-se até a convergência.

O aprendizado ocorre em duas fases distintas: na **fase de ordenação**, a taxa de aprendizado e a vizinhança são grandes, e ocorre a ordenação topológica global dos vetores de peso; na **fase de convergência**, ambas são pequenas, e ocorre o ajuste fino dos pesos para melhor representar a densidade dos dados (quantização vetorial).
