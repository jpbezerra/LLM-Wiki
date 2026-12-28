# FUNDAMENTOS DE MACHINE LEARNING

## Da lógica baseada em regras ao aprendizado orientado a dados

Historicamente, sistemas automatizados de decisão eram construídos de forma **rule-based** (baseada em regras): um especialista escrevia manualmente um conjunto de regras que, dado um texto ou objeto de entrada, devolvia um rótulo.

??? note "Imagem de referência (fluxo Text + Rules → Program → Label)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%207.webp)

Essa abordagem tem um problema estrutural: ela não escala nem generaliza bem. Manter as regras dá muito trabalho, o sistema é frágil a exceções que o especialista não previu, depende fortemente do conhecimento de quem o escreveu e quebra sempre que o domínio do problema muda.

!!! tip "A inversão de lógica do Machine Learning"
    Para resolver essa dor, o Machine Learning inverte a lógica do problema: em vez de fornecer regras e esperar rótulos, fornecemos **dados rotulados** (entrada + rótulo correto) e deixamos que o programa **aprenda as regras automaticamente**. Isso é o que chamamos de aprendizado supervisionado. A vantagem é que as regras emergem dos próprios dados, o que faz o modelo se adaptar melhor, generalizar para casos novos e reduzir drasticamente a engenharia manual.

Formalmente, **Machine Learning é o campo de estudo que dá ao computador a habilidade de aprender sem ser explicitamente programado** para a tarefa em questão.

## Dados

Dados são informações relevantes sobre um determinado objeto que podem ser usadas para fins de interpretação. Na prática, eles são representados como vetores de informação, no formato $x = [x_1, x_2, x_3, \ldots, x_n]$.

Exemplo — representação de um cliente para um modelo de segmentação:

```python
# Customer Segmentation
x = [
  28,     # Age
  65000,  # Annual income
  3,      # Years as customer
  15,     # Number of purchases last year
  850.50, # Average order value
  1,      # Has premium membership
  0,      # Gender (0=Female, 1=Male)
  2,      # City (encoded: 0=NYC, 1=LA, 2=Chicago)
  0.75    # Customer satisfaction score
]
```

??? note "Imagem de referência (exemplo de vetor de features)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%208.webp)

Eles se dividem em dois grandes tipos:

| Tipo | Características | Aplicações |
|---|---|---|
| **Estruturado** | Organizado em um esquema rígido e predefinido (linhas e colunas); pode ser qualitativo ou quantitativo | ML clássico, análise quantitativa |
| **Não estruturado** | Imagens, texto, áudio, vídeo; sem esquema fixo ou formato predefinido, flexível e dinâmico, mais complexo de analisar | NLP, visão computacional, IA generativa |

## Como o Machine Learning funciona

O processo de aprendizado se apoia em dados de exemplo (o conjunto de treinamento), compostos por:

- **Entradas (X)**: o que o modelo observa.
- **Saídas/Rótulos (y)**: o que queremos que o modelo preveja.

O algoritmo de aprendizagem, por sua vez, envolve três escolhas centrais:

1. **Um modelo**: uma forma matemática com parâmetros ajustáveis.
2. **Uma função de perda**: mede o erro entre a previsão do modelo e o rótulo verdadeiro.
3. **Um otimizador**: algoritmo que ajusta os parâmetros do modelo de forma a minimizar essa perda.

### Etapas do treinamento

1. **Pré-processamento / featurização**: limpar dados nulos, padronizar escalas e criar novas features a partir das existentes, deixando os dados prontos para serem consumidos por um modelo de ML.
2. **Divisão dos dados**: uma vez limpos, os dados são divididos em treino (para o modelo aprender, 70–80%), validação (para escolher hiperparâmetros, 10–15%) e teste (para medir desempenho final e generalização, 10–15%).
3. **Épocas (epochs)**: o modelo vê lotes de exemplos (*batches*), calcula a perda, computa o gradiente (o quanto cada parâmetro contribuiu para o erro) e dá um passo que reduz essa perda. O treinamento para quando a perda de validação deixa de melhorar, ou após um número pré-definido de épocas.

### Parâmetros vs. hiperparâmetros

É fundamental distinguir essas duas categorias de valores que um modelo possui:

- **Parâmetros**: são **aprendidos pelo modelo durante o treinamento**. Representam o conhecimento adquirido ao analisar o conjunto de dados, e a qualidade dos dados de treino afeta diretamente a qualidade dos parâmetros aprendidos.
- **Hiperparâmetros**: são **definidos manualmente antes do treinamento** — configurações externas que controlam o comportamento do algoritmo de aprendizado (ex: taxa de aprendizado, número de árvores). A busca pela melhor combinação de hiperparâmetros é chamada de *Hyperparameter Tuning*, e costuma usar o conjunto de validação para decidir qual combinação gera o melhor modelo.

Ao final do treinamento, obtemos um **modelo treinado**: basicamente o conhecimento e os padrões que o algoritmo conseguiu extrair dos dados, avaliado através de métricas calculadas sobre o conjunto de teste. Esse modelo é então usado para gerar predições sobre dados novos (nunca vistos), aplicando os padrões aprendidos durante o treinamento.

??? note "Imagem de referência (fluxo dados → algoritmo → modelo treinado → predições)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%209.webp)

!!! note "Resumo do fluxo"
    O processo de funcionamento do Machine Learning começa na coleta de dados, passa pelo uso de um algoritmo de aprendizado para encontrar padrões nesses dados, gera um modelo treinado e, por fim, usa esse modelo para fazer previsões sobre dados novos.

## Machine Learning vs. Deep Learning

A diferença central entre as duas abordagens está no tipo de dado com que trabalham bem e em como extraem features:

- Algoritmos clássicos de Machine Learning funcionam bem com dados **estruturados**. Eles também conseguem, tecnicamente, processar dados não estruturados, mas costumam ter desempenho ruim, pois não conseguem extrair valor desses dados em seu formato bruto — exigindo um processo manual de **Engenharia de Features**.
- Deep Learning funciona bem tanto com dados estruturados quanto não estruturados, pois as próprias redes neurais profundas aprendem a extrair as features relevantes automaticamente.

**Engenharia de Features** é o processo de criar, modificar, combinar e selecionar features de forma que fiquem mais fáceis para um algoritmo entender e usar nas suas previsões, com o objetivo principal de aumentar o poder preditivo do modelo. Uma das técnicas usadas é a **Feature Extraction**, que transforma dados brutos e complexos em um conjunto menor e mais gerenciável de features — geralmente de forma automatizada, muito comum com dados não estruturados, e com o objetivo de reduzir a dimensionalidade sem perder informação essencial.

No Machine Learning clássico, a Feature Extraction é feita de forma manual; no Deep Learning, ela é feita via redes neurais profundas, de forma automatizada — as primeiras camadas da rede aprendem a extrair features automaticamente como subproduto do próprio processo de treinamento. No ML clássico, a etapa de "feature extraction" é separada da etapa de "classification"; no Deep Learning, a rede neural faz as duas coisas de ponta a ponta. Essa capacidade de lidar melhor com dados não estruturados, porém, tem um custo: redes profundas demandam muito mais dados para treinar bem — métodos tradicionais de ML tendem a estagnar em desempenho (*performance*) conforme a quantidade de dados cresce, enquanto métodos de aprendizagem profunda continuam melhorando.

??? note "Imagem de referência (ML vs. DL; desempenho vs. quantidade de dados)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2010.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2011.webp)

## Taxonomias do Machine Learning

Um mesmo algoritmo de ML pode ser classificado segundo diversos eixos independentes: o **tipo de supervisão** disponível nos dados, a **tarefa** a ser resolvida, o **paradigma** (estratégia de aprendizado), a **estratégia temporal** (quando o aprendizado ocorre) e a **estratégia de modelagem** (o que o modelo representa matematicamente).

### Tipos de supervisão

Este eixo classifica a natureza dos dados de treinamento disponíveis.

#### Aprendizado Supervisionado

É, em essência, um problema de **inferência indutiva**: a partir de um conjunto finito de dados rotulados, buscamos criar uma regra geral que se aplique a todos os casos possíveis, incluindo os não observados. Na notação usual: $x$ é o padrão/entrada, $y$ é o rótulo/saída desejada, o par $(x_i, y_i)$ é um exemplo de treino, e o algoritmo de aprendizagem produz um modelo/hipótese $h$ tal que, para uma nova entrada $x_{novo}$, a predição é $y = h(x)$. Classificação é o caso em que $y$ é uma classe/categoria conhecida; regressão é o caso em que $y$ é um valor real.

??? note "Imagem de referência (diagrama do fluxo de aprendizado supervisionado)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2012.webp)

Dentro do aprendizado supervisionado, duas grandes famílias de tarefas se destacam: classificação e regressão.

**Classificação** é o problema de identificar a qual de um conjunto de categorias uma nova observação pertence, com base em um treinamento realizado sobre dados cujas categorias já são conhecidas. Os algoritmos de classificação tentam encontrar a **fronteira de decisão** — uma hipersuperfície que separa as diferentes classes no espaço de features — e o aprendizado consiste em ajustar a forma e a posição dessa fronteira para minimizar os erros de classificação nos dados de treinamento.

- **Classificação binária**: apenas duas classes, frequentemente rotuladas como positiva (1) e negativa (0).
- **Classificação multiclasse**: mais de duas classes, cada instância pertencendo a exatamente uma (as classes são mutuamente exclusivas).
- **Classificação multirrótulo**: uma única instância pode ser associada a múltiplos rótulos simultaneamente, sem exclusividade mútua.

**Regressão** modela a relação entre um conjunto de features (variáveis independentes) e uma variável dependente contínua, buscando encontrar a curva que melhor se ajusta à dispersão dos pontos de dados.

- **Regressão Linear**: relaciona features e saída de forma linear.
- **Regressão Polinomial**: captura relações não lineares criando novas features que são potências ou interações das features originais.
- **Regressões linearizadas com regularização**: somam um termo de penalidade ao custo do modelo linear para combater overfitting e multicolinearidade (features altamente correlacionadas).
    - **Ridge**: adiciona uma penalidade proporcional ao quadrado da magnitude dos coeficientes, forçando-os a serem pequenos — mas não zerando nenhum.
    - **Lasso**: adiciona uma penalidade proporcional ao valor absoluto dos coeficientes, podendo zerar alguns deles — funcionando como um método de seleção automática de features.
- **Modelos baseados em árvores**:
    - *Árvore de Decisão para Regressão*: particiona o espaço de features recursivamente, mas em vez de buscar a pureza de classe em cada folha, busca minimizar a variância dos valores de y. A predição para uma nova instância é a média dos valores de y de todas as amostras de treino que caem naquela folha.
    - *Random Forest e Gradient Boosting*: combinam múltiplas árvores de decisão para criar modelos extremamente poderosos e robustos, que frequentemente representam o estado da arte para dados tabulares.

#### Aprendizado Não Supervisionado

Aqui não há rótulos nem respostas corretas para treinar o modelo — o objetivo é modelar a estrutura subjacente ou a distribuição dos dados, mergulhando neles para descobrir, por conta própria, estrutura, padrões e relações ocultas. Nesse caso, o algoritmo recebe apenas padrões de entrada $(x_0, x_1, \ldots, x_m)$, sem rótulos, e produz como modelo/hipótese $h$ os grupos ou protótipos encontrados — para uma nova entrada $x$, a saída $y = h(x)$ é o grupo/categoria e/ou protótipo ao qual ela pertence (nos casos de *clustering*, $y$ é uma categoria desconhecida a priori; em reconhecimento de padrões, descobrem-se protótipos que resumem os dados).

??? note "Imagem de referência (diagrama do fluxo de aprendizado não supervisionado)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2013.webp)

Duas categorias principais organizam esse campo:

**Clustering**, cujo objetivo é agrupar dados semelhantes em clusters (grupos): os pontos de dados dentro de um mesmo cluster devem ser muito parecidos entre si e muito diferentes dos pontos de outros clusters.

??? note "Imagem de referência (fluxo genérico dados → algoritmo → grupos/modelo)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2014.webp)

A avaliação de clustering é dividida entre métricas que exigem rótulos verdadeiros e métricas que não exigem:

**Métricas externas** (requerem *ground truth*, ou seja, rótulos verdadeiros):

- **Acurácia de clusterização** (varia entre $[0,1]$): primeiro monta-se a matriz de confusão $m$ (clusters encontrados $\times$ classes reais $\hat{y} \times y$); permutam-se as colunas para maximizar o total da diagonal principal; e então calcula-se a acurácia como a razão entre a soma da diagonal (acertos, após a melhor permutação) e o total de pontos:

    $$Acc = \frac{\sum_i m_{ii}}{\sum_i \sum_j^n m_{ij}}$$

    ??? note "Imagem de referência (matriz de confusão e fórmula da acurácia de clusterização)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2015.webp)

- **Pureza**: para cada cluster, identifica-se a classe mais frequente; a pureza é a média ponderada dessas frequências. Ela tende a aumentar com o número de clusters (é igual a 1 se cada ponto for seu próprio cluster).

    $$P = \frac{1}{n} \sum_i \max_j \sum_j \mathbb{1}\{\hat{y}_i = y_j\}$$

    ??? note "Imagem de referência (fórmula da pureza)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2016.webp)

- **Informação Mútua Normalizada (NMI)**, variando entre $[0,1]$: baseada em entropia, mede a informação compartilhada entre as atribuições de clusters e os rótulos reais, normalizada para estar entre 0 e 1. Penaliza subdivisões excessivas que não adicionam informação real.

    $$NMI(y, \hat{y}) = \frac{2 \times I(y; \hat{y})}{[H(y) + H(\hat{y})]}$$

    Onde $H(\cdot)$ é a entropia, $H(y) = -\sum_i p(y=y_i)\log(p(y=y_i))$, e $I(y;\hat{y})$ é a informação mútua, $I(y;\hat{y}) = H(y) - H(y\mid\hat{y})$.

    ??? note "Imagem de referência (fórmulas de NMI, entropia e informação mútua)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2017.webp)

**Métricas internas** (usadas na prática, quando não há rótulos disponíveis):

- **Coeficiente de Silhueta**: combina coesão (quão perto um ponto está dos membros do seu próprio cluster) e separação (quão longe está dos clusters vizinhos). Define-se $a(i)$ como a distância média de um ponto $i$ aos outros pontos do mesmo cluster (coesão), e $b(i)$ como a distância média aos pontos do cluster vizinho mais próximo (separação). Para cada ponto $i$, calcula-se:

    $$S(i) = \frac{b(i) - a(i)}{\max\{a(i), b(i)\}}$$

    ??? note "Imagem de referência (definições de a(i), b(i) e fórmula do coeficiente de silhueta)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2018.webp)

    O valor varia de $-1$ a $+1$: valores próximos de $+1$ indicam ponto bem agrupado e longe de clusters vizinhos; valores próximos de $0$ indicam fronteiras sobrepostas; valores negativos indicam atribuição provavelmente errada.

**Redução de Dimensionalidade**, cujo objetivo é reduzir o número de features preservando o máximo de informação relevante possível. Grandes quantidades de dimensões (features) podem tornar o treinamento de modelos lento, ineficiente e suscetível à *maldição da dimensionalidade* — os dados se tornam muito esparsos no espaço de alta dimensão.

A maior dificuldade do aprendizado não supervisionado, em geral, é justamente avaliar o resultado do modelo, por causa da ausência de rótulos de referência.

#### Aprendizado Semi-Supervisionado

É uma abordagem híbrida que combina o melhor dos dois mundos: utiliza um grande volume de dados **não rotulados** para melhorar a performance de um modelo treinado sobre um pequeno volume de dados **rotulados**, extraindo o máximo de valor de dados baratos e abundantes (já que dados rotulados são caros e difíceis de obter).

O funcionamento se apoia em três suposições fundamentais:

- **Suposição de continuidade (*smoothness*)**: pontos próximos no espaço de features têm alta probabilidade de compartilhar o mesmo rótulo, portanto a informação do rótulo pode ser suavizada através da vizinhança dos dados.
- **Suposição de cluster**: os dados tendem a formar clusters distintos, logo pontos dentro do mesmo cluster têm alta probabilidade de ter o mesmo rótulo — e a fronteira de decisão entre classes deve passar por regiões de baixa densidade.
- **Suposição de variedade (*manifold*)**: embora os dados possam viver em um espaço de alta dimensão, eles na verdade residem em uma estrutura de dimensão muito menor (um *manifold*), que o algoritmo pode explorar para generalizar melhor.

As principais técnicas são:

- **Self-Training**: treina-se um modelo com o pequeno conjunto rotulado, usa-se esse modelo para prever rótulos no conjunto não rotulado, seleciona-se as previsões em que ele está mais confiante e adicionam-se esses pares (dado, pseudo-rótulo) ao conjunto de treinamento, repetindo o retreinamento.
- **Modelos Generativos**: tentam aprender a estrutura subjacente dos dados usando todos os dados (rotulados e não rotulados), modelando $p(x)$ ou $p(x, y)$, e só depois usam os poucos dados rotulados para associar essa estrutura aos rótulos — é como primeiro aprender o mapa do território e depois usar os poucos pontos rotulados como legendas desse mapa.
- **Graph-Based Methods**: representam todo o conjunto de dados como um grafo, onde nós são pontos de dados (rotulados e não rotulados) e arestas conectam pontos semelhantes, permitindo técnicas como *Label Propagation* para difundir os rótulos conhecidos pelo grafo.

#### Aprendizado Auto-Supervisionado (SSL)

Essa técnica permitiu à IA aprender a partir da escala massiva de dados brutos disponíveis no mundo, movendo o campo de modelos especializados para modelos generalistas com uma compreensão profunda e flexível de seus domínios. A ideia central é que o aprendizado não supervisionado "finge" ser supervisionado: os próprios dados fornecem sua própria supervisão, resolvendo o gargalo da rotulagem manual.

O mecanismo se divide em duas etapas:

- **Tarefa Pretexto (*Pretext Task*)**: etapa de auto-supervisão em que um enorme volume de dados não rotulados é coletado e uma tarefa artificial é inventada, cuja resposta já está contida nos próprios dados. O objetivo não é que o modelo se torne bom na tarefa pretexto em si, mas que, ao tentar resolvê-la, aprenda representações ricas e úteis sobre os dados.
- **Tarefa Fim (*Downstream Task*)**: depois que o modelo foi pré-treinado na tarefa pretexto com bilhões de exemplos, ele desenvolveu um entendimento profundo de linguagem ou imagens. Esse modelo pré-treinado é então adaptado para uma tarefa real usando um pequeno conjunto rotulado — o chamado **Fine-Tuning** (ajuste fino).

Essa abordagem quebra a dependência de dados rotulados por humanos, tornando-se infinitamente escalável e permitindo a criação de modelos gigantes e de propósito geral.

#### Aprendizado por Reforço

Aprender através da experiência e da interação com um ambiente — a forma mais próxima de como os humanos aprendem a tomar decisões no mundo real, por tentativa e erro.

Seus componentes centrais são:

- **Agente**: a entidade que aprende e toma decisões.
- **Ambiente**: o mundo com o qual o agente interage.
- **Estado (S)**: uma "fotografia" do ambiente em um determinado momento.
- **Ação (A)**: uma das possíveis jogadas/movimentos que o agente pode realizar em um estado.
- **Recompensa (R)**: o feedback numérico que o agente recebe do ambiente após tomar uma ação.

O ciclo de funcionamento segue três passos: o agente **observa** o estado atual, decide uma **ação** com base nesse estado, e o ambiente reage com um **feedback**, transitando para um novo estado e devolvendo um sinal que pode ser recompensa (número positivo, se a ação aproximou o agente do objetivo), punição (número negativo, se a ação foi ruim) ou neutro (zero, se não houve consequência imediata).

!!! note "O objetivo não é a recompensa imediata"
    O objetivo do agente não é obter a maior recompensa no passo atual, mas sim **maximizar a recompensa cumulativa total ao longo do tempo**. Isso força o agente a pensar estrategicamente, aceitando ações que podem não ser as melhores no curto prazo, mas que levam a um resultado muito melhor no futuro.

Essa dinâmica cria uma tensão fundamental entre duas abordagens:

- **Explotação**: o agente escolhe a ação que já sabe, por experiência passada, que lhe dará boa recompensa.
- **Exploração**: o agente tenta uma ação nova, nunca testada antes, para descobrir o que acontece — a recompensa é incerta, mas pode revelar uma estratégia ainda melhor.

Um bom agente de RL precisa equilibrar de forma inteligente a exploração (para descobrir novas e melhores estratégias) com a explotação (para usar o conhecimento já adquirido e garantir boas recompensas). O ciclo descrito acima é geralmente notado como: o **agente aprendiz** observa o **estado** $S_t$ do **ambiente**, realiza a **ação** $A_t$, e o ambiente retorna o próximo estado junto com o **sinal de reforço** $R_{t+1}$.

??? note "Imagem de referência (ciclo agente–ambiente com notação S_t, A_t, R_t+1)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2019.webp)

### Tarefa

Refere-se ao tipo do problema que se deseja resolver (classificação, regressão, clustering, etc.) — um eixo ortogonal ao tipo de supervisão.

### Paradigma (estratégia de aprendizado)

O paradigma descreve a estratégia de aprendizado do modelo. O conceito central aqui é o de **update**: o momento em que o modelo ajusta seus parâmetros internos ("conhecimento") com base em novas informações, para melhorar seu desempenho. A forma como essa atualização ocorre é o que diferencia fundamentalmente os paradigmas a seguir.

| Paradigma | Como ocorre o update | Características |
|---|---|---|
| **Batch Learning (Offline)** | Treina sobre todo o conjunto de dados de uma vez; update exige retreinamento completo | Estável, mas não se adapta a novos dados |
| **Online Learning** | Treina com uma instância por vez; update contínuo e incremental | Adapta-se rapidamente a novos dados (evita *concept drift*), mas é menos estável e corre risco de treinar com dados classificados incorretamente |
| **Transfer Learning** | Reutiliza o aprendizado de uma tarefa relacionada | Em vez de treinar do zero para a tarefa X, reutiliza-se um modelo já treinado na tarefa Y |
| **Few-Shot Learning** | Lida com poucos exemplos por classe (caso extremo de Transfer Learning) | Envolve treinar o modelo em uma grande variedade de classes para que ele "aprenda a aprender" a extrair características discriminativas e generalizar rapidamente a partir de um punhado de exemplos |
| **Multi-Task Learning** | Lida com múltiplas tarefas simultaneamente | O modelo tem uma "espinha dorsal" (*shared layers*) com representações úteis para todas as tarefas, e "cabeças" específicas (*task-specific layers*) para cada uma; o sinal de uma tarefa ajuda na generalização das outras |
| **Eager Learning** | Aprendizado ocorre na fase de treinamento | Gera um modelo explícito; predição rápida, mas requer retreinamento para incorporar novos dados |
| **Lazy Learning** | Aprendizado ocorre na fase de predição | Não há modelo treinado, apenas instâncias armazenadas; predição lenta, mas facilmente adaptável a novos dados |

**Instance-based Learning** é um paradigma particular em que as predições são feitas com base na similaridade com instâncias armazenadas do conjunto de treinamento. Ele reúne várias das características acima: é *Lazy* (não constrói modelo explícito), *Memory-Based* (armazena todas ou parte das instâncias de treino), *Local* (as decisões se baseiam na vizinhança da nova consulta) e *Non-parametric* (não assume uma forma específica para a função objetivo). Sua hipótese central é que "instâncias próximas no espaço de características tendem a ter rótulos similares".

### Estratégia Temporal

Descreve simplesmente **quando** o aprendizado ocorre — eixo relacionado, mas não idêntico, à distinção entre Batch/Online/Eager/Lazy descrita acima.

### Estratégia de Modelagem

Esse eixo descreve **o que**, matematicamente, o modelo aprende a representar.

- **Modelos Discriminativos**: aprendem fronteiras de decisão ou funções de mapeamento que discriminam entre diferentes classes. Formalmente, aprendem a modelar a probabilidade da variável de saída $y$ (rótulo) condicionada pela variável de entrada $x$ (features), ou seja, $p(\mathbf{y} \mid \mathbf{x}; \theta)$ — predizem o rótulo dadas as features.

    ??? note "Imagem de referência (fórmula de modelo discriminativo)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2020.webp)

- **Modelos Generativos**: aprendem a distribuição conjunta de probabilidade dos dados, podendo gerar novos exemplos similares aos de treinamento. Modelam a probabilidade da entrada $x$ condicionada pela saída $y$, ou seja, $p(\mathbf{x} \mid \mathbf{y}; \theta)$ — estimam as features dado o rótulo.

    ??? note "Imagem de referência (fórmula de modelo generativo)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2021.webp)

## Métricas de Avaliação

Para qualquer problema de classificação, o ponto de partida da avaliação é a **matriz de confusão**, que organiza as previsões do modelo contra os rótulos reais. Exemplo (classificar "gato" vs. "não é gato"):

| | Classe esperada: Gato | Classe esperada: Não é gato |
| --- | --- | --- |
| **Classe prevista: Gato** | 25 — Verdadeiro Positivo | 10 — Falso Positivo |
| **Classe prevista: Não é gato** | 25 — Falso Negativo | 40 — Verdadeiro Negativo |

??? note "Imagem de referência (matriz de confusão do exemplo gato/não-gato)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2022.webp)

- Positivos reais: $TP + FN$
- Negativos reais: $TN + FP$

A partir dessa matriz derivam-se as principais métricas:

**Acurácia** mede a performance geral do modelo: a proporção de previsões corretas em relação ao total de previsões feitas.

$$\text{Acurácia} = \frac{TP + TN}{TP + TN + FP + FN}$$

??? note "Imagem de referência (fórmula da acurácia)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2023.webp)

É útil quando as classes do dataset estão bem balanceadas; com classes desbalanceadas, pode ser enganosamente alta.

**Precisão** mede o quão confiável é o modelo ao dizer "sim": a proporção entre os acertos de classe positiva e o total de previsões feitas para a classe positiva.

$$\text{Precision} = \frac{TP}{TP + FP}$$

??? note "Imagem de referência (fórmula da precisão)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2024.webp)

É útil quando o custo de um **falso positivo** é alto.

**Recall** (também chamado de *Sensitivity*) mede quantos dos casos positivos existentes de fato foram encontrados pelo modelo.

$$\text{Sensitivity} = \frac{TP}{TP + FN}$$

??? note "Imagem de referência (fórmula do recall/sensitivity)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2025.webp)

É útil quando o custo de um **falso negativo** é muito alto.

**F1-Score** é a média harmônica entre precisão e recall, balanceando confiança e cobertura — ideal quando é preciso de um bom desempenho tanto em evitar alarmes falsos quanto em encontrar todos os casos positivos.

$$\text{F1 score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

??? note "Imagem de referência (fórmula do F1-score)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2026.webp)

| Métrica | Pergunta que responde | Quando priorizar |
|---|---|---|
| Acurácia | Quantas previsões, no geral, estão corretas? | Classes balanceadas |
| Precisão | Das vezes que previ "positivo", quantas estavam certas? | Custo de falso positivo alto |
| Recall | Dos positivos reais, quantos eu encontrei? | Custo de falso negativo alto |
| F1-Score | Equilíbrio entre precisão e recall | Quando ambos os erros importam |

### Curva ROC e AUC

A **Curva ROC** (*Receiver Operating Characteristic*) é um gráfico que ilustra o desempenho de classificação em todos os limiares de classificação possíveis, mostrando o quão bem o modelo distingue entre as classes positiva e negativa.

- **Eixo X** — taxa de falsos positivos (FPR): $FPR = FP / (FP + TN)$. Quanto mais próximo de 0, melhor.
- **Eixo Y** — taxa de verdadeiros positivos (TPR): é o próprio recall; quanto mais próximo de 1, melhor.

A diagonal tracejada representa um classificador aleatório; quanto mais a curva se aproxima do canto superior esquerdo (um classificador perfeito ficaria no ponto `(0, 1)`), melhor o modelo.

??? note "Imagem de referência (gráfico da curva ROC)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2027.webp)

A **AUC** (*Area Under the Curve*) mede a área sob a curva ROC — equivalente à probabilidade de que o modelo classifique um exemplo positivo aleatório com uma pontuação mais alta do que um exemplo negativo aleatório. Em outras palavras, mede o quão bem o modelo consegue separar as duas classes. Faixas de referência: **AUC = 1.0** é um classificador perfeito; **AUC entre 0.7 e 1.0** é geralmente considerado um modelo bom a excelente; **AUC = 0.5** é desempenho aleatório (a área sob a linha tracejada); **AUC < 0.5** significa que o modelo é pior que aleatório.

??? note "Imagem de referência (faixas de interpretação da AUC)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2028.webp)

**Escolha do limiar (*threshold*)**: é o ponto de corte usado para converter a saída de probabilidade do modelo em uma decisão final de sim/não — por exemplo, com threshold de 0.5, probabilidade acima disso é "sim", abaixo é "não". Duas estratégias comuns para escolher esse limiar:

- **Índice de Youden**: o ponto na curva ROC mais distante verticalmente da diagonal, que maximiza $TPR - FPR$. É, de forma geral, a escolha ótima, pois busca o ponto de maior poder discriminatório do modelo.
- **Equal Error Rate (EER)**: o ponto na curva onde a taxa de falsos positivos é igual à taxa de falsos negativos ($FPR = 1 - TPR$). Útil em problemas onde os dois tipos de erro têm custos semelhantes.

## Overfitting vs. Underfitting

- **Underfitting**: ocorre quando o modelo aprende de menos — é simples demais para capturar os padrões reais dos dados, apresentando mau desempenho tanto no treino quanto em dados novos.
- **Overfitting**: ocorre quando o modelo se especializa demais nos dados de treino, memorizando ruído em vez de padrões gerais, e perde capacidade de generalização para dados novos.

Visualmente, numa fronteira de decisão entre duas classes: *underfitting* é uma fronteira simples demais (ex: uma reta) que não explica bem a variância dos dados; o ajuste apropriado captura a forma real da separação entre classes; e *overfitting* é uma fronteira excessivamente complexa, que se contorce para acertar cada ponto de treino individualmente ("boa demais para ser verdade").

??? note "Imagem de referência (fronteiras de decisão: underfitting, ajuste apropriado, overfitting)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2029.webp)

Ao longo das épocas de treino, a perda (*loss*) de treino tende a cair continuamente, mas a perda de validação cai até certo ponto e depois volta a subir — esse ponto de inflexão marca a transição de *underfitting* para *overfitting*, e é onde se aplica o **early stopping** (parar o treino antes que o modelo comece a decorar o ruído dos dados de treino).

??? note "Imagem de referência (curvas de loss de treino/validação e ponto de early stopping)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2030.webp)
