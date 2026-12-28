# EXPLICABILIDADE DE MODELOS (XAI)

A explicabilidade (ou interpretabilidade) tornou-se um requisito não funcional crítico no desenvolvimento de sistemas de IA. Em domínios onde decisões automatizadas afetam a vida humana — crédito, justiça criminal, diagnósticos médicos —, leis como o GDPR europeu exigem o "direito à explicação". Modelos complexos ("caixas-pretas") precisam ser auditados para garantir que não discriminam grupos minoritários ou operam com base em correlações espúrias. Além disso, para que especialistas (ex: médicos) adotem uma ferramenta de IA, eles precisam confiar que o raciocínio do modelo é sólido e alinhado com o conhecimento do domínio.

## Taxonomias dos métodos de interpretabilidade

**Quanto ao momento de aplicação:**

- **Métodos intrínsecos (*ante-hoc*)**: a interpretabilidade é obtida restringindo a complexidade do modelo **antes** do treinamento. Exemplos: Regressão Linear (os pesos indicam a relação direta), Árvores de Decisão (o caminho da raiz à folha é a própria explicação), Sistemas Baseados em Regras. O trade-off é que, embora árvores sejam legíveis por humanos, podem sofrer overfitting se crescerem demais, e frequentemente há perda de acurácia preditiva ao optar por modelos intrinsecamente simples em vez de modelos complexos como redes neurais profundas.
- **Métodos post-hoc**: aplicam-se técnicas de análise **após** o treinamento de um modelo complexo, mantendo sua alta performance como "caixa-preta" e extraindo explicações sobre seu comportamento.

**Quanto à dependência do modelo:**

- **Agnósticos (*model-agnostic*)**: podem ser aplicados a qualquer algoritmo de ML, tratando o modelo como uma função $f(x)$ desconhecida e analisando apenas a relação entre entradas e saídas — vantajoso por separar a explicação da implementação do modelo.
- **Não-agnósticos (*model-specific*)**: exploram estruturas internas específicas, como os pesos em uma Regressão Linear, a impureza de Gini em Árvores de Decisão, ou os gradientes e ativações de filtros em CNNs.

**Quanto ao escopo:**

- **Global**: tenta explicar o comportamento do modelo como um todo, respondendo "como o modelo toma decisões em média?" — por exemplo, a importância global de atributos. O desafio é que, para modelos não lineares com muitas variáveis, uma explicação global pode ser uma simplificação excessiva da realidade.
- **Local**: foca em explicar uma previsão específica para uma única instância, respondendo "por que o modelo negou crédito para o cliente X?". Em muitos casos, o comportamento local de uma função complexa pode ser aproximado linearmente, tornando a explicação local mais fiel do que a global. Existe também a interpretação para grupos de instâncias, focada em *fairness* e no comportamento do modelo em subpopulações (ex: gênero, raça).

## Métodos agnósticos globais

**Permutation Feature Importance**: mede o aumento no erro de predição do modelo após permutar (embaralhar) os valores de um atributo. O procedimento é: calcular o erro original do modelo; para cada atributo $j$, gerar uma nova matriz de dados em que a coluna $j$ foi permutada aleatoriamente (quebrando a relação entre o atributo e o alvo); calcular o erro na base permutada; e comparar a diferença (ou razão) entre o erro permutado e o original. Se o erro aumentar muito, o atributo era importante; caso contrário, era irrelevante.

??? note "Imagem de referência (gráfico de barras de importância por permutação, ex: dataset de doença cardíaca)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20203.webp)

**Partial Dependence Plots (PDP)**: mostram o efeito marginal de um ou dois atributos no resultado previsto pelo modelo. Para calcular a dependência parcial de um atributo $x_s$, marginaliza-se sobre os valores de todos os outros atributos $x_c$: na prática, fixa-se um valor para $x_s$ e calcula-se a média das previsões do modelo para todos os exemplos do dataset, mantendo os outros atributos inalterados.

??? note "Imagem de referência (PDPs de temperatura, umidade e velocidade do vento sobre o número previsto de bicicletas alugadas)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20204.webp)

## Métodos agnósticos locais

**Individual Conditional Expectation (ICE)**: é o equivalente "local" do PDP. Enquanto o PDP mostra a média das predições, o ICE plota uma linha para cada instância do dataset, revelando interações heterogêneas que o PDP pode esconder. Por exemplo, se um atributo aumenta a predição para metade dos dados e diminui para a outra metade, o PDP mostraria uma linha reta (efeito médio zero), enquanto o ICE revelaria o comportamento divergente das curvas individuais.

??? note "Imagem de referência (curvas ICE individuais e curva média (PDP) em amarelo, risco de câncer por idade)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20205.webp)

**Local Surrogate (LIME)**: o *Local Interpretable Model-agnostic Explanations* baseia-se na premissa de que modelos complexos são linearmente separáveis em uma vizinhança local muito pequena. O procedimento é:

1. Escolher a instância de interesse $x$ a ser explicada.
2. Gerar um novo conjunto de dados artificial perturbando $x$ (amostrando pontos ao redor dela).
3. Obter as predições do modelo "caixa-preta" para esses pontos artificiais.
4. Ponderar os pontos pela proximidade com $x$ (pontos mais próximos pesam mais).
5. Treinar um modelo simples e interpretável (como Regressão Linear ou Árvore de Decisão) com esses dados ponderados.

Os pesos desse modelo simples servem como explicação para a decisão do modelo complexo naquela instância específica (ex: a palavra "channel" teve peso alto para classificar um comentário como spam).

??? note "Imagem de referência (processo visual do LIME: fronteira de decisão complexa, amostragem, ponderação por proximidade e modelo local linear em torno do ponto amarelo)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20206.webp)

**Shapley Values (SHAP)**: baseado na Teoria dos Jogos, atribui a cada atributo um valor de "payout" (contribuição) para a predição final. O valor de Shapley de um atributo é a média da contribuição marginal desse atributo através de todas as combinações (coalizões) possíveis de atributos. É o único método de atribuição que satisfaz propriedades matemáticas de eficiência, simetria e aditividade, explicando a diferença entre a predição atual e a predição média do modelo.

??? note "Imagem de referência (gráfico de contribuição de cada atributo via Shapley Values)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20207.webp)

## Explicações baseadas em exemplos

Em vez de usar pesos ou gráficos, esses métodos explicam o modelo selecionando instâncias de dados:

- **Contrafactuais**: descrevem a menor mudança necessária na entrada para alterar a predição (ex: "se você aumentasse sua renda em R$ 500, seu empréstimo seria aprovado").
- **Exemplos adversariais**: entradas criadas intencionalmente para enganar o modelo, revelando fragilidades na fronteira de decisão.
- **Protótipos**: seleção de instâncias representativas de uma classe para justificar a classificação de um novo exemplo.
- **Instâncias influentes**: identificam quais exemplos de treinamento mais impactaram a decisão do modelo ou a formação dos parâmetros.

## Propriedades de uma boa explicação

Para avaliar a qualidade das explicações geradas, consideram-se diversas métricas qualitativas e quantitativas:

| Propriedade | O que avalia |
|---|---|
| **Acurácia** | Quão bem a explicação prevê dados não vistos |
| **Fidelidade** | Quão bem a explicação aproxima o comportamento do modelo caixa-preta (pode ter alta fidelidade local, mas baixa fidelidade global) |
| **Consistência** | Modelos diferentes com performance similar devem gerar explicações similares |
| **Estabilidade** | Pequenas mudanças na entrada não devem causar mudanças drásticas na explicação |
| **Inteligibilidade** | O grau em que a explicação é compreensível para um humano (ex: uma árvore com 5 nós é mais inteligível que uma com 500) |
| **Certeza** | A explicação deve refletir a incerteza do modelo |
| **Grau de importância** | A explicação deve refletir a real importância das variáveis |
| **Novidade** | Capacidade de indicar se a instância é um outlier ou está longe da distribuição de treino |
| **Representatividade** | Quantas instâncias a explicação cobre |
