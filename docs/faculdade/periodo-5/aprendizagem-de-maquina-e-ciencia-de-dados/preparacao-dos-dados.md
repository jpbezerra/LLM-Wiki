# PREPARAÇÃO DOS DADOS E TUNAGEM

## CRISP-DM

O **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*) é um framework estruturado para projetos de ciência de dados, mais relevante em empresas tradicionais e indústrias reguladas do que em tech companies e startups (que costumam adotar processos mais ágeis e menos formais).

1. **Business Understanding (Entendimento do Negócio)**: traduzir o problema de negócio para um problema técnico de ML, estabelecer métricas de sucesso (ex: "reduzir churn usando classificação binária com F1-score > 0.8") e identificar stakeholders e restrições.
2. **Data Understanding (Entendimento dos Dados)**: realizar a coleta inicial e descrição dos dados, analisar sua qualidade e completude, e identificar padrões preliminares. Entregáveis típicos incluem um dicionário de dados e um relatório de qualidade.
3. **Data Preparation (Preparação dos Dados)**: a fase que mais consome tempo no projeto — estimada entre 60% e 80% do total. Inclui limpeza (tratar valores ausentes, outliers, inconsistências), transformação (normalização, encoding), engenharia de features e integração de múltiplas fontes.
4. **Modeling (Modelagem)**: seleção dos algoritmos apropriados, ajuste (*tuning*) de hiperparâmetros, uso de validação cruzada para garantir robustez e comparação sistemática entre os modelos testados.
5. **Evaluation (Avaliação)**: avaliar a performance com métricas técnicas, medir o impacto real no negócio (*business value*), verificar a robustez em cenários adversos e analisar interpretabilidade e *fairness* (ausência de bias).
6. **Deployment (Implantação)**: definir a infraestrutura de produção, implementar monitoramento (para *drift* e degradação do modelo), estabelecer um processo de manutenção e retreinamento, e ter estratégias de contingência (*rollback*).

## Análise Exploratória de Dados (EDA)

A EDA é o processo de investigar, visualizar e compreender os dados sistematicamente antes de aplicar qualquer algoritmo de ML. Seus princípios centrais são deixar as hipóteses emergirem dos próprios dados, usar visualização extensivamente e manter um ceticismo saudável sobre o que se observa.

Ela se organiza em quatro frentes complementares:

- **Análise estrutural**: entender a "anatomia" dos dados — dimensionalidade (número de observações e variáveis), tipos de dados, valores ausentes e duplicatas.
- **Análise distribucional**: como os dados se comportam — distribuições univariadas, assimetria (*skewness*), outliers e variabilidade.
- **Análise relacional**: como as variáveis se conectam — correlações, dependências, interações e clusters.
- **Detecção de anomalias**: identificar o que está "estranho" — outliers (que podem ser erros ou valores legítimos) e inconsistências.

### Técnicas de EDA por número de variáveis

| Abordagem | Tipo de variável | Técnicas estatísticas | Visualizações |
|---|---|---|---|
| **Univariada** | Quantitativa | Tendência central (média, mediana, moda), dispersão (variância, desvio padrão), forma (assimetria, curtose) | Histograma, box plot, density plot |
| **Univariada** | Qualitativa | Análise de frequência (absoluta, relativa, acumulada) | Gráfico de barras, gráfico de pizza, gráfico de Pareto |
| **Bivariada** | Quantitativa × Quantitativa | Correlação (Pearson, Spearman) | Scatter plot, heatmap de correlação |
| **Bivariada** | Categórica × Quantitativa | ANOVA | Box plot por grupo, violin plot |
| **Bivariada** | Categórica × Categórica | Tabela de contingência, teste qui-quadrado | Heatmap de contingência, stacked bar chart |
| **Multivariada** | Múltiplas | Matriz de correlação | Heatmap, frequentemente com dendrograma |

## Pré-processamento de dados

O pré-processamento transforma dados brutos em um formato adequado para ML, seguindo o princípio de que "*garbage in, garbage out*": a qualidade da saída de um modelo nunca supera a qualidade dos dados que o alimentam.

### Tratamento de valores ausentes (Missing Values)

Algoritmos podem falhar diante de valores `NaN`, e um tratamento inadequado pode introduzir *bias* sistemático no modelo. A estratégia correta depende do **mecanismo de ausência** dos dados:

- **MCAR (Missing Completely At Random)**: a ausência é totalmente aleatória (ex: falha de computador). Não introduz bias; pode-se deletar as linhas ou imputar (ex: pela média) sem maiores preocupações.
- **MAR (Missing At Random)**: a ausência depende de outras variáveis observadas (ex: homens respondem menos sobre peso, mas sabemos quem é homem). Deletar valores aqui introduz bias; a imputação deve considerar as outras variáveis (ex: imputação por regressão).
- **MNAR (Missing Not At Random)**: a ausência depende do próprio valor que está faltando (ex: pessoas de alta renda não revelam o salário). É o caso mais complexo e causa bias severo — imputação simples ou deleção não resolvem; a única saída correta é modelar o próprio mecanismo de ausência.

### Tratamento de outliers

Outliers são observações significativamente diferentes do restante do conjunto. Nem todo outlier deve ser removido — é preciso distinguir três tipos:

- **Outliers estatísticos**: valores extremos, mas válidos e legítimos (ex: salário do CEO, altura de um jogador de basquete). Não devem ser deletados; o tratamento envolve transformações (ex: log) ou o uso de modelos robustos a extremos.
- **Outliers de domínio**: valores que violam regras de negócio ou lógicas (ex: idade de 150 anos, desconto de 120%). Devem ser investigados e corrigidos se possível, ou deletados se comprovadamente impossíveis.
- **Erros de dados**: valores incorretos por falha de coleta ou entrada (ex: valores padrão como 999, encodings quebrados como "S?o Paulo"). Devem ser corrigidos na fonte, ou deletados.

### Tratamento de duplicatas

Registros que representam a mesma entidade podem causar overfitting e introduzir bias na avaliação do modelo.

- **Duplicatas exatas**: linhas idênticas. Tratamento: remover, mantendo apenas a primeira ocorrência.
- **Duplicatas aproximadas**: mesma entidade com pequenas diferenças (ex: "João Silva" vs. "Joao Silva"). Tratamento: padronização (ex: lowercase) e similaridade de strings (ex: distância de Levenshtein).
- **Resolução de entidades**: registros diferentes que representam a mesma entidade real (ex: Cliente A com um endereço e Cliente B com o mesmo endereço abreviado). Requer técnicas sofisticadas de *matching* (probabilístico, baseado em ML).

### Feature Scaling

É necessário porque atributos em escalas muito diferentes (ex: salário vs. idade) podem dominar algoritmos baseados em distância (como KNN) ou em gradiente.

- **Standardization (Z-score)**: transforma os dados para média 0 e desvio padrão 1, preservando a forma da distribuição original.

$$z = \frac{x - \mu}{\sigma}$$

- **Min-Max Scaling**: reescala os dados para um intervalo fixo, geralmente $[0, 1]$.

$$z = \frac{x - \min(x)}{\max(x) - \min(x)}$$

!!! warning "Ponto crítico"
    Os valores usados para o escalonamento (média, desvio padrão, mínimo, máximo) devem ser calculados **apenas** no conjunto de treino, e só então aplicados para transformar os conjuntos de validação e teste. Calcular esses valores sobre o dataset completo é uma forma de *data leakage*.

### Encoding de variáveis categóricas

Algoritmos de ML exigem números, não texto, e a técnica de encoding adequada depende do tipo de variável — nominal, ordinal, ou de alta cardinalidade.

| Técnica | Como funciona | Quando usar |
|---|---|---|
| **Label Encoding** | Mapeia categorias para inteiros (ex: P=0, M=1, G=2) | Apenas variáveis ordinais |
| **One-Hot Encoding** | Cria $k$ colunas binárias para $k$ categorias | Não introduz ordem artificial, mas pode causar maldição da dimensionalidade |
| **Dummy Encoding** | Similar ao One-Hot, mas usa $k-1$ colunas | Remove multicolinearidade; a categoria removida é a referência |
| **Target Encoding** | Substitui a categoria por uma estatística do alvo (ex: média do alvo para aquela categoria) | Boa para alta cardinalidade; captura a relação com o alvo |
| **Frequency Encoding** | Substitui a categoria por sua frequência no dataset | Alta cardinalidade, sem relação direta com o alvo |
| **Binary Encoding** | Converte os rótulos em inteiros e divide seus bits em colunas | Reduz a dimensionalidade para $\log_2(k)$ colunas |
| **Hash Encoding** | Usa uma função hash para mapear categorias a um número fixo de dimensões | Não depende do número de categorias, mas pode causar colisões |

### Redução de dimensionalidade

É uma etapa crucial do pré-processamento: à medida que a dimensionalidade aumenta, o volume do espaço cresce exponencialmente e os dados se tornam esparsos. Para manter a mesma densidade de dados necessária para um aprendizado estatístico confiável, a quantidade de dados de treinamento necessária cresceria exponencialmente com a dimensão. Além disso, em métodos baseados em instância, muitos atributos irrelevantes podem dominar a métrica de distância, tornando-a inútil ou até perigosa.

Existem duas abordagens para reduzir atributos:

#### Feature Extraction

Cria novos atributos a partir da combinação dos originais, projetando os dados em um novo espaço de features — muitas vezes de menor dimensão — que retém a maior parte da informação relevante. A técnica clássica é o **PCA**.

!!! example "PCA (Principal Component Analysis)"
    O PCA realiza uma projeção ortogonal dos dados em um espaço linear de menor dimensão, de forma que a variância dos dados projetados seja maximizada. Cada nova dimensão (componente principal) é uma combinação linear das variáveis originais, e os componentes são ordenados de forma decrescente pela quantidade de variância que explicam.

    Matematicamente, o PCA envolve a decomposição em autovalores (*eigendecomposition*) da matriz de covariância dos dados: os autovetores definem as direções de maior variância (os componentes principais) e os autovalores indicam a magnitude dessa variância.

    É uma técnica de aprendizado **não supervisionado** — não usa os rótulos das classes para encontrar as projeções. Também é conhecido como transformada de Karhunen-Loève.

#### Feature Selection

Diferente da extração, a seleção mantém os atributos originais, apenas descartando os irrelevantes ou redundantes.

**Filters**: avaliam atributos com base em propriedades gerais dos dados, independentemente do algoritmo de aprendizado que será usado depois. Os atributos são ranqueados por métricas estatísticas de relevância e redundância, e os $K$ melhores são selecionados.

- *InfoGain* (Ganho de Informação): mede a redução de entropia causada pelo particionamento dos dados segundo um atributo.
- *GainRatio*: usado em árvores de decisão.
- *Correlação*: entre o atributo e a classe alvo.

Filters são computacionalmente leves e rápidos, mas têm duas dificuldades práticas: o limiar de corte (quantos atributos descartar) precisa ser definido por tentativa e erro, e eles ignoram a interação dos atributos com o viés do algoritmo de aprendizado específico que será usado depois.

**Wrappers**: realizam uma busca no espaço de subconjuntos de atributos, utilizando o próprio algoritmo de aprendizado para avaliar a qualidade de cada subconjunto. Consideram o viés indutivo do algoritmo específico, tendendo a encontrar subconjuntos que maximizam a performance daquele modelo em particular. Como testar todos os subconjuntos possíveis é inviável ($2^K$), usam-se buscas gulosas:

- **Forward Selection**: começa com um conjunto vazio e adiciona atributos um a um, escolhendo sempre aquele que mais melhora a performance, até que não haja melhora significativa. Tende a produzir conjuntos menores e elimina bem a redundância.
- **Backward Elimination**: começa com todos os atributos e remove um a um o que menos prejudica (ou mais melhora) a performance. Geralmente produz melhores resultados de precisão, por capturar melhor as interações entre atributos, mas é computacionalmente muito mais pesado.

Ambas as estratégias podem ficar presas em mínimos locais (não encontram a solução ótima global) e têm alto custo computacional, pois treinam o modelo repetidas vezes.

!!! tip "RankSearch: uma abordagem híbrida"
    Para lidar com o alto custo computacional dos Wrappers, o RankSearch usa uma métrica de filtro (como o InfoGain) para ordenar os atributos inicialmente, e então avalia subconjuntos inserindo gradualmente os atributos na ordem gerada pelo filtro, avaliando-os com o classificador real (como um Wrapper simplificado). Isso evita a busca combinatória completa de $2^K$.

### Divisão dos dados

É crucial dividir os dados corretamente para evitar uma ilusão de performance — o objetivo é medir a capacidade de generalização do modelo para dados nunca vistos, e essa divisão deve ocorrer **antes** das etapas de pré-processamento (como scaling e imputação), para evitar *data leakage*.

- **Treino**: onde o modelo aprende os padrões (60–80%).
- **Validação**: usado para tuning de hiperparâmetros e seleção de modelos (10–20%).
- **Teste**: usado uma única vez, no final, para uma avaliação final e não enviesada (10–20%) — é o que fornece a estimativa honesta da performance em produção.

Estratégias de divisão:

- **Random Split**: pode criar conjuntos desbalanceados ou não representativos.
- **Stratified Split**: garante que a mesma proporção de classes do dataset original seja mantida em todos os conjuntos (treino, validação, teste). É a abordagem preferida para problemas de classificação.
- **Time Series Split**: os dados devem ser ordenados por data — nunca se deve usar dados futuros para prever o passado. O treino é feito com os dados mais antigos (ex: primeiros 80%) e o teste com os mais recentes (ex: últimos 20%).

### K-Fold Cross-Validation

É uma técnica para avaliar o desempenho de um modelo, particularmente útil em conjuntos de dados pequenos, onde reservar um conjunto de validação fixo "desperdiçaria" dados valiosos.

O dataset de treino é dividido em $k$ partes (*folds*). O modelo é treinado $k$ vezes: em cada uma, $k-1$ partes são usadas para treino e 1 parte para validação. A performance final é a média das $k$ avaliações, fornecendo uma estimativa mais robusta do que uma única divisão. O **Stratified K-Fold** garante que as proporções de classe sejam mantidas em cada fold.

No exemplo clássico com $k=10$: a 1ª iteração usa o último fold como teste (gerando o erro $E_1$) e os 9 primeiros como treino; a 2ª iteração usa o penúltimo fold como teste ($E_2$); e assim por diante até a 10ª iteração. O erro final é a média dos $k$ erros:

$$E = \frac{1}{10}\sum_{i=1}^{10} E_i$$

??? note "Imagem de referência (diagrama das 10 iterações do K-Fold)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%2031.webp)

## Tunagem de Hiperparâmetros

Hiperparâmetros são configurações do algoritmo definidas **antes** do processo de aprendizado. Eles têm impacto crítico na performance, e as configurações ideais variam para cada conjunto de dados.

A metodologia geral envolve três etapas:

1. **Preparação dos dados**: dividir os dados e só então pré-processar, evitando *data leakage*.
2. **Definição do espaço de busca**: identificar os hiperparâmetros críticos e estabelecer os ranges de variação a testar.
3. **Escolha da estratégia de busca**:
    - *Manual Tuning*: testar valores manualmente, um por vez.
    - *Grid Search*: testa todas as combinações possíveis de hiperparâmetros dentro do range definido.
    - *Random Search*: amostra aleatoriamente combinações do espaço de hiperparâmetros.
