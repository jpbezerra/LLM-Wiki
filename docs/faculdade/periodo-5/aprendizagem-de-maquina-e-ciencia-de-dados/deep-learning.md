# DEEP LEARNING

Deep Learning é um tipo de Machine Learning que usa redes neurais artificiais com muitas camadas (profundas) para imitar o cérebro humano, aprendendo padrões complexos diretamente de grandes volumes de dados, sem precisar de programação explícita para cada tarefa. Isso permite que máquinas identifiquem, classifiquem e prevejam informações de forma autônoma e precisa.

## Redes Neurais

As redes neurais representam um paradigma projetado para emular a capacidade do cérebro humano de adquirir e armazenar conhecimento experimental. Biologicamente, o cérebro opera através de componentes estruturais lentos, mas compensa isso com interconectividade densa e processamento massivamente paralelo.

### Anatomia computacional

A modelagem matemática abstrai a complexidade bioquímica do neurônio biológico em componentes funcionais diretos:

- **Sinapses e pesos ($w_{kj}$)**: no sistema biológico, a sinapse é a junção onde o sinal é transmitido. No modelo artificial, cada conexão de entrada $x_j$ para um neurônio $k$ é multiplicada por um peso $w_{kj}$, cujo valor determina a intensidade e o sinal (excitatório se positivo, inibitório se negativo) da conexão.
- **Soma (agregador linear)**: o corpo celular (soma) biológico integra os sinais recebidos. Matematicamente, isso corresponde à soma ponderada das entradas mais um termo de viés (*bias*):

    $$v_k = \sum_{j=1}^{m} w_{kj}x_j + b_k$$

    ??? note "Imagem de referência (fórmula do agregador linear)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20151.webp)

- **Bias ($b_k$)**: age como um peso conectado a uma entrada fixa de $+1$, permitindo que o hiperplano de decisão seja deslocado da origem, o que aumenta a flexibilidade do modelo.
- **Função de ativação ($\varphi(\cdot)$)**: define a saída do neurônio em resposta ao campo local induzido $v_k$, introduzindo a não linearidade essencial para que a rede possa resolver problemas complexos.

### Evolução dos modelos de neurônio

**Modelo de McCulloch-Pitts**: o primeiro passo formal. É um modelo de limiar binário ("tudo ou nada") — se a soma ponderada excede um limiar $T$ (threshold do neurônio), a saída é 1; caso contrário, é 0:

$$o^{k+1} = \begin{cases} 1 & \text{se } \sum_{i=1}^{n} w_i x_i^k \geq T \\ 0 & \text{se } \sum_{i=1}^{n} w_i x_i^k < T \end{cases}$$

Um exemplo clássico é a "célula de memória": uma entrada excitatória de peso $+1$ e uma inibitória de peso $-1$ conectadas a um neurônio com $T=1$ e uma conexão recorrente de peso $1$, produzindo $o^{k+1} = x^k$ (o neurônio "lembra" a última entrada excitatória, a menos que seja inibida).

??? note "Imagem de referência (fórmula do limiar e diagrama da célula de memória de McCulloch-Pitts)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20152.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20153.webp)

Sua limitação central é não possuir um mecanismo de aprendizado intrínseco: os pesos precisavam ser calculados analiticamente para realizar funções lógicas (AND, OR, NOT). Por exemplo, para $x=[1,1,0,1]$, $w=[1,-1,1,1]$ e $T=0$: $x \cdot w = 1\cdot1 + 1\cdot(-1) + 0\cdot1 + 1\cdot1 = 1 \geq 0 \Rightarrow o=1$.

??? note "Imagem de referência (exemplo numérico e diagrama genérico de $n$ entradas com pesos fixos $\pm1$)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20154.webp)

**Perceptron de Rosenblatt**: introduziu a regra de aprendizado que faltava no modelo anterior. É construído sobre o modelo de McCulloch-Pitts, mas com pesos ajustáveis via treinamento supervisionado, definindo um hiperplano de decisão no espaço $m$-dimensional. O neurônio calcula a soma ponderada das entradas mais o viés $v = \sum_{i=1}^{m} w_i x_i + b$, aplicando em seguida um limitador rígido (*hard limiter*) $\varphi(\cdot)$ para produzir uma saída $+1$ (campo induzido positivo) ou $-1$ (campo induzido negativo), classificando os estímulos em duas classes.

??? note "Imagem de referência (diagrama do perceptron com bias e fórmula de v)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20155.webp)

Existe também um viés, que tem o efeito de deslocar a fronteira de decisão para longe da origem — matematicamente, o bias pode ser tratado como um peso sináptico $w_0 = b$ conectado a uma entrada fixa de valor $+1$, de modo que $v(n) = \sum_{i=0}^{m} w_i(n)x_i(n) = \mathbf{w}^T(n)\mathbf{x}(n)$, com $\mathbf{x}(n) = [+1, x_1(n), \dots, x_m(n)]^T$ e $\mathbf{w}(n) = [b, w_1(n), \dots, w_m(n)]^T$, onde $n$ denota o time-step na aplicação do algoritmo.

??? note "Imagem de referência (notação vetorial com bias incorporado como w0)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20156.webp)

**Interpretação geométrica**: o perceptron define uma região de decisão separada por um hiperplano, definido pela equação $wx + b = 0$ — por exemplo, em 2D, $w_1x_1 + w_2x_2 + b = 0$ separa o plano em duas regiões, Classe $\mathscr{C}_1$ e Classe $\mathscr{C}_2$.

??? note "Imagem de referência (fronteira de decisão linear separando duas classes)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20157.webp)

A fronteira de decisão é o conjunto de pontos onde o perceptron está "indeciso", ou seja, onde $wx + b = 0$. Reorganizando essa equação: $w_2x_2 = -w_1x_1 - b \Rightarrow x_2 = -(w_1/w_2)x_1 - (b/w_2)$, que tem a forma $y = mx + c$ de uma reta, onde $m = -w_1/w_2$ é o coeficiente angular e $c = -b/w_2$ é o coeficiente linear.

??? note "Imagem de referência (reorganização algébrica da fronteira de decisão)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20158.webp)

O vetor de pesos é perpendicular à reta de decisão, o bias controla a distância da reta até a origem, e o lado da reta determina a classe representada por cada região.

**Perceptron Learning Rule**: para que o perceptron classifique corretamente exemplos $x$ como pertencentes a $C_1$ ou $C_2$, é necessário encontrar os pesos sinápticos $w$ e $b$ através de um processo iterativo de correção de erros — a Perceptron Learning Rule, ou Perceptron Convergence Algorithm. Esse procedimento e o próprio perceptron só funcionam corretamente se as classes $C_1$ e $C_2$ forem **linearmente separáveis** — ou seja, separáveis por uma única fronteira reta, diferentemente de um par de padrões não linearmente separáveis, que exigiriam uma fronteira curva ou múltiplas retas.

??? note "Imagem de referência (padrões linearmente separáveis vs. não linearmente separáveis)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20159.webp)

Dados dois conjuntos de vetores de treinamento $H_1$ e $H_2$ (pertencentes a $C_1$ e $C_2$, respectivamente), treina-se o perceptron iterativamente, ajustando os pesos $w$ e $b$ com a Perceptron Learning Rule, até que convirjam e formem um hiperplano de separação tal que $w^Tx \geq 0$ para todo $x \in C_1$ e $w^Tx < 0$ para todo $x \in C_2$. Se os dados forem linearmente separáveis, o algoritmo converge em um número finito de iterações; caso contrário, oscila indefinidamente.

O algoritmo completo é:

1. **Inicialização**: os pesos $\mathbf{w} = [w_1, w_2, \dots, w_n]$ e o bias $b$ são inicializados com valores aleatórios pequenos; a taxa de aprendizado $\eta$ é definida geralmente entre $0.1$ e $1.0$.
2. **Para cada exemplo de treinamento**, calcula-se:
    - a saída do perceptron, $y = \text{sgn}(\mathbf{w}\cdot\mathbf{x} + b)$;
    - o erro (diferença entre o rótulo desejado $d$ e a saída obtida $y$), $e = d - y = d - \text{sgn}(\mathbf{w}\cdot\mathbf{x} + b)$;
    - o ajuste nos pesos: $\mathbf{w}_{k+1} = \mathbf{w}_k + \eta e\mathbf{x}$ e $b_{k+1} = b_k + \eta e x_0$ (com $x_0 = 1$), ou seja, $b_{k+1} = b_k + \eta e$.
3. **Repete-se até a convergência**, isto é, até que todos os exemplos sejam classificados corretamente.

??? note "Imagem de referência (algoritmo completo da Perceptron Learning Rule)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20160.webp)

!!! example "Exemplo"
    Para $\mathbf{x}=[2,3]$, $d=1$, $\mathbf{w}=[0{,}1, -0{,}2]$, $b=0{,}3$ e $\eta=0{,}5$:

    $$y = \text{sgn}(\mathbf{w}\cdot\mathbf{x}+b) = \text{sgn}(0{,}2 - 0{,}6 + 0{,}3) = \text{sgn}(-0{,}1) = -1$$

    O erro é $e = d - y = 1 - (-1) = 2$. Atualizando os pesos:

    $$\mathbf{w}_{k+1} = \mathbf{w}_k + \eta e\mathbf{x} = [0{,}1, -0{,}2] + 0{,}5\cdot2\cdot[2,3] = [2{,}1,\; 2{,}8]$$

    $$b_{k+1} = b_k + \eta e = 0{,}3 + 0{,}5\cdot2 = 1{,}3$$

    Reclassificando com os novos parâmetros: $y = \text{sgn}(2{,}1\cdot2 + 2{,}8\cdot3 + 1{,}3) = \text{sgn}(13{,}9) = +1$ — o exemplo de treino passa a ser classificado corretamente.

    ??? note "Imagem de referência (exemplo numérico passo a passo)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20161.webp)

**Outras regras de aprendizado** propostas na literatura clássica de redes neurais:

- **Hebbian Learning Rule**: o sinal de aprendizado é igual à própria saída do neurônio, em vez da sua diferença em relação à saída esperada: $\mathbf{w}_{k+1} = \mathbf{w}_k + \eta r\mathbf{x}$, onde $r = f(\mathbf{w}\cdot x)$ (ao invés de $e = d - f(\mathbf{w}\cdot x + b)$). Representa um aprendizado não supervisionado puramente *feedforward*.

    ??? note "Imagem de referência (Hebbian Learning Rule)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20162.webp)

- **Delta Learning Rule**: válida apenas para funções de ativação contínuas e no modo de treinamento supervisionado. O sinal de aprendizado, chamado delta, é definido como $r = [d - f(\mathbf{w}\cdot x + b)]f'(\mathbf{w}\cdot x + b)$, onde $f'(\mathbf{w}\cdot x + b)$ é a derivada de $f(\text{net})$.

    ??? note "Imagem de referência (Delta Learning Rule)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20163.webp)

- Widrow-Hoff Learning Rule (LMS — *Least Mean Square*): foca na minimização do MSE e opera sobre a saída linear, antes da função de ativação degrau. A regra define uma superfície de erro parabólica no espaço de pesos, e o ajuste é feito na direção oposta ao gradiente do erro ($\nabla E$), descendo a encosta da superfície de erro em direção ao mínimo global. Aplicável ao treinamento supervisionado, minimiza o erro quadrático entre a saída desejada e o valor de ativação $\mathbf{w}\cdot\mathbf{x}$ do neurônio; o sinal de aprendizado é definido como $r = d - \mathbf{w}\cdot\mathbf{x}$, resultando em $\mathbf{w}_{k+1} = \mathbf{w}_k + \eta r\mathbf{x} = \mathbf{w}_k + \eta(d - \mathbf{w}\cdot\mathbf{x})\mathbf{x}$.

    ??? note "Imagem de referência (Widrow-Hoff / LMS Learning Rule)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20164.webp)

- **Correlation Learning Rule**: caso particular da Hebbian em que o sinal de aprendizado é o próprio rótulo desejado, $r = d$, resultando em $\mathbf{w}_{k+1} = \mathbf{w}_k + \eta r\mathbf{x} = \mathbf{w}_k + \eta d\mathbf{x}$.

    ??? note "Imagem de referência (Correlation Learning Rule)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20165.webp)

- **Winner-Take-All Learning Rule**: exemplo de aprendizado competitivo não supervisionado, tipicamente usado para aprender propriedades estatísticas das entradas. Dado um conjunto de neurônios, aquele com a resposta máxima para uma entrada $\mathbf{x}$ é declarado vencedor, e apenas seu vetor de pesos $\mathbf{w}_m$ é ajustado: $\mathbf{w}_{m,k+1} = \mathbf{w}_{m,k} + \eta(\mathbf{x} - \mathbf{w}_m)$.

    ??? note "Imagem de referência (Winner-Take-All Learning Rule)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20166.webp)

### O problema XOR

Foi provado matematicamente que o perceptron simples (*Single Layer Perceptron*) não consegue resolver problemas que não sejam linearmente separáveis, como o exemplo clássico da função XOR: ela requer duas retas de decisão para separar as classes, o que é impossível para um único neurônio linear. Essa limitação desanimou a pesquisa em redes neurais por anos, contribuindo para o primeiro inverno da IA (ver [História da IA](historia-da-ia.md#desafios-e-o-primeiro-inverno-da-ia)). A solução reside na adição de camadas intermediárias, criando o **Multilayer Perceptron (MLP)**.

## MLP (Multi-Layer Perceptron)

### Arquitetura e capacidades

- **Camadas ocultas**: neurônios entre a entrada e a saída que não têm contato direto com o ambiente externo. Extraem features de ordem superior e constroem representações internas dos dados.
- **Não linearidade**: se os neurônios ocultos fossem lineares, a rede colapsaria matematicamente em um único Perceptron Linear. As funções de ativação não lineares permitem que a rede modele fronteiras de decisão complexas e arbitrárias.
- **Aproximador universal**: uma MLP com apenas uma camada oculta (com número suficiente de neurônios) e funções de ativação sigmoidais pode aproximar qualquer função contínua com precisão arbitrária.

Um exemplo simples de arquitetura: uma camada de entrada com dois nós de entrada ($x_1$, $x_2$) e um nó de bias, uma camada oculta com dois neurônios ($h_1$, $h_2$), e uma camada de saída com um neurônio ($y_k$), conectados por pesos $w_{ij}$.

??? note "Imagem de referência (exemplo de arquitetura MLP com 2 entradas, 1 camada oculta e 1 saída)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20167.webp)

### Backpropagation

É o método padrão para treinar MLPs, resolvendo o problema de como ajustar os pesos das camadas ocultas. O treinamento ocorre em duas fases distintas para cada exemplo:

1. **Fase Forward (Propagação)**: os pesos sinápticos ficam fixos. O sinal de entrada entra na rede e se propaga camada por camada até a saída; cada neurônio calcula seu campo local induzido (soma ponderada mais viés) e aplica a função de ativação não linear, cujo resultado serve de entrada para a próxima camada. Nenhuma alteração nos pesos ocorre aqui — apenas os estados de ativação são calculados.
2. **Fase Backward (Retropropagação)**: é onde o aprendizado ocorre de fato.
    1. Calcula-se o erro, comparando a saída da rede com a resposta desejada.
    2. Propaga-se o erro de trás para frente (da saída para a entrada), calculando o gradiente local de cada neurônio.
    3. Ajustam-se os pesos para minimizar o erro — o cálculo é direto para a camada de saída, mas mais complexo para as camadas ocultas, onde o erro deve ser distribuído recursivamente com base nos pesos e na derivada da função de ativação.

??? note "Imagem de referência (fluxo de sinal entre neurônio oculto j e neurônio de saída k, com erro ek(n) calculado a partir de dk(n))"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20168.webp)

### Modos de aprendizado

A forma como apresentamos os dados e atualizamos os pesos afeta significativamente a convergência e a qualidade da solução.

| Modo | Quando ajusta os pesos | Função de custo | Vantagens | Desvantagens |
|---|---|---|---|---|
| **Batch Learning** | Após apresentar todos os $N$ exemplos (1 época) | Erro médio quadrático sobre toda a época ($E_{av}$) | Estimativa precisa do gradiente (converge para um mínimo local em condições simples); permite paralelização | Requer muito armazenamento; pode ser lento com datasets grandes e redundantes |
| **Online Learning** | Após cada exemplo individual | Erro instantâneo ($E(n)$) | Caráter estocástico torna menos provável ficar presa em mínimos locais; requer menos memória | Caminho ruidoso (ziguezagueante) em direção ao mínimo; difícil de paralelizar |

### Funções de Ativação

Para que o gradiente seja calculado e o backpropagation funcione, a função de ativação precisa ser diferenciável em todos os pontos.

| Função | Faixa de saída | Características |
|---|---|---|
| **Sigmoide (Logística)** | $(0, 1)$ | Historicamente a mais usada; interpretada como taxa de disparo neuronal |
| **Tangente Hiperbólica** | $(-1, 1)$ | Permite valores negativos, podendo acelerar a convergência em relação à sigmoide |
| **ReLU** | $[0, \infty)$ | Computacionalmente eficiente; evita o desaparecimento do gradiente para valores positivos |
| **Leaky ReLU** | $(-\infty, \infty)$ | Permite um pequeno gradiente mesmo quando a unidade não está ativa, evitando neurônios mortos |
| **Linear** | $(-\infty, \infty)$ | Sem transformação não linear; usada na camada de saída para regressão |
| **Softmax** | $(0,1)$, somando 1 | Usada na saída para classificação multiclasse; transforma saídas em distribuição de probabilidade |
| **ELU** | $(-\alpha, \infty)$ | Variação da ReLU que resolve neurônios mortos; para valores negativos usa uma exponencial, mais custosa computacionalmente, mas introduz robustez ao ruído |
| **Maxout** | — | Generaliza ReLU e Leaky ReLU; calcula o máximo entre múltiplas funções lineares, aprendendo a própria forma da ativação |

As fórmulas de cada função de ativação:

$$\text{Sigmoide: } \varphi_j(v_j(n)) = \frac{1}{1+\exp(-av_j(n))}, \quad a>0 \qquad\qquad \text{Tanh: } \varphi_j(v_j(n)) = a\tanh(bv_j(n))$$

$$\text{ReLU: } \varphi(v) = \max(0,v) \qquad\qquad \text{Leaky ReLU: } \varphi(v) = \max(\alpha v, v),\ \alpha \text{ pequeno (ex: 0.01)}$$

$$\text{Linear: } \phi(v) = v \qquad\qquad \text{Softmax: } \varphi_i(v) = \frac{e^{v_i}}{\sum_k e^{v_k}}$$

$$\text{ELU: } \phi(x) = \begin{cases} x & \text{se } x \geq 0 \\ \alpha(e^x-1) & \text{se } x < 0 \end{cases} \qquad\qquad \text{Maxout: } \phi(x) = \max(w_1^Tx+b_1,\ w_2^Tx+b_2)$$

??? note "Imagem de referência (fórmulas e gráficos de cada função de ativação)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20169.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20170.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20171.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20172.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20173.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20174.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20175.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20176.webp)

**Comparação geral:**

??? note "Imagem de referência (gráficos comparativos de sigmoid, tanh, ReLU, Leaky ReLU, Maxout e ELU)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20177.webp)

### Taxa de Aprendizado e Momentum

O algoritmo Backpropagation é uma aplicação do método de Gradient Descent, e sua eficiência depende de como navegamos na superfície de erro.

- **Taxa de aprendizado**: determina o tamanho do passo na direção oposta ao gradiente. Pequena demais, a convergência é suave mas extremamente lenta; grande demais, a rede aprende rápido, mas pode se tornar instável, oscilando em torno do mínimo ou até divergindo.
- **Momentum ($\alpha$)**: para evitar oscilações e acelerar o aprendizado em regiões planas da superfície de erro, modifica-se a regra de atualização adicionando uma fração da alteração de peso anterior — como um objeto com massa descendo uma colina, ganhando inércia:

    $$\Delta w_{ji}(n) = \alpha \Delta w_{ji}(n-1) + \eta\delta_j(n)y_i(n)$$

    ??? note "Imagem de referência (fórmula da regra de atualização com momentum)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20178.webp)

    $\alpha$ é geralmente um número positivo, a constante de momento, que suaviza a trajetória no espaço de pesos.

### Generalização

O objetivo final de uma rede neural não é zerar o erro de treinamento, mas sim ter bom desempenho em dados nunca vistos (generalização).

!!! warning "Overfitting em redes neurais"
    Se a rede for treinada por tempo demais, ela começará a memorizar o ruído dos dados de treinamento: o erro de treino continua caindo, mas o erro no conjunto de validação começa a subir. A técnica de **Early Stopping** monitora o erro de validação durante o treinamento e interrompe o processo assim que ele começa a aumentar, mesmo que o erro de treino continue diminuindo — evitando o overfitting.

**Critérios de parada**: como não há uma regra única, usa-se geralmente uma combinação de: o erro médio quadrático cair abaixo de um limiar pequeno; a norma do vetor gradiente ser suficientemente pequena (indicando um mínimo); ou a taxa de mudança do erro ser muito pequena (estagnação).

## Preparação dos dados para Deep Learning

- **Dados estruturados**: MLPs tradicionais funcionam bem com dados tabulares. É crucial reescalar os atributos para uma escala padrão, evitando que variáveis com magnitudes grandes dominem a função de custo em relação a variáveis pequenas. Técnicas comuns incluem a normalização Min-Max e o Z-Score.
- **Dados não estruturados**: para entradas como pixels de imagens ou sequências de texto, as MLPs falham, pois não capturam a estrutura espacial ou temporal dos dados. O Deep Learning introduz arquiteturas específicas para essas modalidades — CNNs e modelos de sequência, vistas a seguir.

## Redes Neurais Convolucionais (CNNs)

São especializadas no processamento de dados com topologia de grade (como imagens), explorando correlações espaciais locais.

**Operação de convolução**: em vez de pesos fixos para cada entrada, a CNN aprende filtros (ou *kernels*) que deslizam sobre a imagem. Uma convolução é um filtro espacial que opera sobre uma vizinhança $S$ ao redor de um ponto para gerar um valor de saída — matematicamente, para uma imagem $I$ e um kernel $g$, $J(i) = (I * g)(i)$.

Propriedades que tornam as CNNs robustas:

- **Campos receptivos locais**: cada neurônio se conecta apenas a uma pequena região da entrada, capturando características locais.
- **Compartilhamento de pesos**: o mesmo filtro é aplicado a toda a imagem — se ele aprende a detectar uma borda vertical, detectará essa borda em qualquer parte da imagem. Isso reduz drasticamente o número de parâmetros livres.
- **Subamostragem (pooling)**: reduz a dimensionalidade e introduz invariância a pequenas translações.

### Hiperparâmetros e arquitetura

Uma camada convolucional transforma um volume de entrada ($W_i \times H_i \times D_i$) em um volume de saída com base em quatro características:

- **Filtros ($K$)**: número de mapas de características a aprender.
- **Tamanho do kernel ($F$)**: dimensão espacial do filtro.
- **Stride ($S$)**: o passo do deslizamento do filtro; passos maiores reduzem a dimensão espacial da saída.
- **Padding ($P$)**: adição de bordas para manter as dimensões espaciais.

### Pooling (subamostragem)

Geralmente inserido após convoluções para reduzir o custo computacional e controlar overfitting.

- **Max Pooling**: seleciona o valor máximo em uma janela (ex: 2×2) — o mais comum, pois preserva as características mais salientes.
- **Average Pooling**: calcula a média dos valores na janela.

**Arquitetura típica:** alternam-se camadas de convolução (que extraem mapas de características, ex: 6@28×28) e de subamostragem/pooling (que reduzem a dimensão espacial, ex: 6@14×14), repetindo esse padrão (ex: 16@10×10 → 16@5×5) até achatar o resultado em camadas totalmente conectadas (ex: 120 → 84 neurônios) que alimentam a camada de saída (ex: 10 classes) — o exemplo clássico é a LeNet-5 (LeCun et al., 1998), usada para reconhecimento de dígitos manuscritos.

??? note "Imagem de referência (arquitetura LeNet-5: convoluções, subamostragens e camadas totalmente conectadas)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20179.webp)

## Modelos de Sequência

### Redes Neurais Recorrentes (RNNs)

Processam informações sequencialmente, mantendo um estado oculto ($a^{\langle t \rangle}$) que funciona como memória do contexto anterior — o estado atual depende tanto da entrada atual $x^{\langle t \rangle}$ quanto do estado anterior $a^{\langle t-1 \rangle}$. A mesma célula recorrente é reaplicada a cada passo de tempo $t = 1, \dots, T_x$, recebendo $x^{\langle t \rangle}$ e o estado anterior $a^{\langle t-1 \rangle}$ (iniciado por $a^{\langle 0 \rangle}$) e produzindo a saída $\hat{y}^{\langle t \rangle}$ e o novo estado $a^{\langle t \rangle}$, que segue para o próximo passo.

??? note "Imagem de referência (RNN desenrolada no tempo)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20180.webp)

**Backpropagation Through Time**: o treinamento envolve desenrolar a rede no tempo e propagar o erro do final da sequência até o início — equivalente a treinar uma rede muito profunda com pesos compartilhados em cada passo de tempo. RNNs sofrem com o problema do **desaparecimento de gradiente** (*vanishing gradient*), tornando difícil aprender dependências de longo prazo.

### Arquiteturas avançadas

**LSTM (Long Short-Term Memory)**: introduz "portões" (*gates*) que regulam o fluxo de informação, permitindo que a rede aprenda o que esquecer e o que manter na memória por longos períodos. A célula mantém um estado interno $C_t$ (o *cell state*), atualizado por três portões: o **forget gate** ($f_t$) decide o que descartar do estado anterior $C_{t-1}$; o **input gate** ($i_t$, combinado com um candidato $\tilde{C}_t$ gerado por uma $\tanh$) decide o que adicionar ao estado; e o **output gate** ($o_t$) decide, a partir do novo estado $C_t$ passado por uma $\tanh$, o que expor como saída $h_t$.

??? note "Imagem de referência (diagrama da célula LSTM com forget/input/output gates)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20181.webp)

**Transformers e Atenção**: a arquitetura moderna dominante (base do BERT/GPT). Utiliza mecanismos de autoatenção para permitir que cada elemento da entrada interaja com todos os outros, ponderando a importância relativa de cada parte do contexto, independentemente da distância sequencial. A entrada $X$ é projetada em três matrizes — Query ($Q$, via $\theta$), Key ($K$, via $\phi$, transposta) e Value ($V$, via $g$) — e o *attention score* é calculado pelo produto $Q \times K^T$, que então pondera $V$ para formar a saída.

??? note "Imagem de referência (diagrama de self-attention: projeções Q, K, V e cálculo do attention score)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20182.webp)

## Otimização e Regularização Avançada

Redes profundas têm milhões de parâmetros, o que as torna propensas ao overfitting (alta variância). As principais técnicas de regularização são:

- **Dados (Data Augmentation)**: aumentar o dataset é a melhor forma de regularização. A técnica cria novos exemplos artificiais aplicando transformações (rotação, corte, cor) nas imagens originais, ensinando invariâncias à rede — pode ser vista como uma forma de encorajar invariância a transformações conhecidas.
- **Dropout**: durante o treinamento, desativa aleatoriamente uma porcentagem de neurônios (ex: 50%). Isso força a rede a não depender de neurônios específicos, criando um efeito de "ensemble" de muitas sub-redes e melhorando a generalização.
- **Early Stopping**: monitora o erro em um conjunto de validação e para o treinamento quando esse erro começa a subir, prevenindo que a rede "decore" o ruído dos dados de treino.
- **Regularização L1/L2 (Weight Decay)**: adiciona uma penalidade à função de custo proporcional à magnitude dos pesos, forçando a rede a manter pesos pequenos e modelos mais simples.

## Ataques Adversariais

As redes adversariais representam uma área crucial na segurança de sistemas de Machine Learning. Esses ataques exploram vulnerabilidades nos modelos ao criar entradas levemente perturbadas que levam a classificações incorretas, seguindo um roteiro bem definido que explora as fronteiras de decisão dos modelos.

O cerne dos ataques adversariais é a **não robustez** dos modelos de ML — especialmente redes neurais — a pequenas perturbações nos dados de entrada. Um ataque bem-sucedido envolve criar uma amostra adversarial $x'$ adicionando uma pequena perturbação $\delta$ a uma amostra original e legítima $x$:

$$x' = x + \delta$$

O objetivo é que o modelo $f$ classifique incorretamente $x'$ (ou seja, $f(x') \neq f(x)$), enquanto $x'$ permanece visualmente idêntica a $x$ para um observador humano. O problema é formalmente estabelecido como um desafio de otimização que busca a perturbação mínima $\delta$ que garanta a má classificação:

$$\min \lVert x_{adv} - x \rVert \quad \text{sujeito a} \quad f(x_{adv}) \neq f(x)$$

??? note "Imagem de referência (formulação do problema de otimização adversarial)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20183.webp)

A vulnerabilidade reside no fato de que, embora as redes neurais formem fronteiras de decisão complexas e não lineares, a alta dimensionalidade do espaço de entrada (como em imagens) torna essas fronteiras muito próximas dos dados de treinamento. Uma minúscula modificação ($\delta$) pode ser suficiente para mover o ponto de entrada através da superfície de decisão e induzir um erro. O conjunto de técnicas para encontrar essas perturbações e construir amostras adversariais é chamado de **Ataques Adversariais**.

### Taxonomia dos ataques

Os ataques são categorizados segundo três dimensões principais:

**Propósito do ataque** (a intenção final do adversário):

- *Evasão (Evasion)*: criar uma amostra adversarial que o modelo classifique mal durante a inferência (tempo de teste) — a forma mais comum de ataque.
- *Envenenamento (Poisoning)*: inserir amostras maliciosas no conjunto de treinamento para corromper o modelo final, explorando a fase de aprendizado.
- *Trojan/Backdoor*: inserir funcionalidade oculta, ativada por um "gatilho" específico.
- *Inferência de modelo*: tentar roubar a arquitetura ou os parâmetros do modelo original.
- *Inferência de pertencimento de dados (Membership Inference)*: determinar se um dado ponto de dados foi incluído no conjunto de treinamento (uma preocupação de privacidade).

**Alvo do ataque** (o resultado desejado da má classificação):

- *Com alvo (Targeted)*: forçar o modelo a classificar $x'$ como uma classe específica escolhida pelo atacante (ex: fazer um "gato" ser classificado como "cachorro").
- *Sem alvo (Untargeted)*: apenas fazer o modelo classificar $x'$ incorretamente, para qualquer classe errada.

**Conhecimento do atacante** (o nível de informação que o atacante possui sobre o modelo):

- **White-box (caixa branca)**: o atacante tem conhecimento completo do modelo — arquitetura, todos os pesos e a função de perda usada no treinamento. Esses ataques aproveitam a diferenciabilidade dos modelos (especialmente CNNs), usando métodos baseados em gradiente para calcular a perturbação $\delta$ na direção que maximiza o erro (descida do gradiente no espaço de perda do modelo, mas *subida* do gradiente no espaço de entrada $x$).

    - **Fast Gradient Signed Method (FGSM)**: um dos métodos não iterativos mais simples e eficientes; a perturbação é calculada a partir do gradiente da função de perda $J$ em relação à entrada $x$:

        $$x^* = x + \epsilon \cdot \text{sign}(\nabla_x J_\theta(x,l))$$

        Onde $\text{sign}(\cdot)$ é o operador que usa apenas o sinal do gradiente, $\nabla_x J(\theta, x, l)$ é o gradiente da perda em relação à entrada $x$ (com os parâmetros $\theta$ fixos), e $\epsilon$ é o tamanho da perturbação (norma máxima de restrição).

        ??? note "Imagem de referência (fórmula do FGSM e pseudocódigo completo — Algoritmo 1)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20184.webp)

            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20185.webp)

    - **Ataques iterativos**: refinam a perturbação ao longo de múltiplos passos, resultando em perturbações mais fortes e menores.
        - *Basic Iterative Method (BIM)*: aplica o FGSM em pequenos passos $\beta = \epsilon/N$ por $N$ iterações, recortando (*clip*) o resultado a cada passo para a faixa $[x-\beta, x+\beta]$, garantindo que a perturbação acumulada total não exceda o limite $\epsilon$:

            $$x_{n+1}^* = \text{Clip}_{x,\beta}\{x_n^* + \beta \cdot \text{sign}(\nabla_x J(x_n^*, l))\}$$

            ??? note "Imagem de referência (pseudocódigo do BIM — Algoritmo 2)"
                ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20186.webp)

        - *Projected Gradient Descent (PGD)*: variação poderosa que, em cada passo, projeta a perturbação de volta para um limite (tipicamente uma norma $L_\infty$) se exceder $\epsilon$, usando a mesma regra de atualização com clipping do BIM, mas repetindo o processo por várias épocas e atualizando os parâmetros do modelo $\theta$ via gradiente estocástico entre elas (treinamento adversarial).

            ??? note "Imagem de referência (pseudocódigo do PGD — Algoritmo 3)"
                ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20187.webp)

        - *Momentum Iterative Method (MIM)*: incorpora o conceito de Momentum, usado para acelerar e estabilizar o treinamento, à direção do ataque. O gradiente acumulado (vetor de velocidade) $g_{n+1} = \mu \cdot g_n + \frac{\nabla_x J(x_n^*,l)}{\lVert \nabla_x J(x_n^*,l) \rVert_1}$ guia a perturbação ($x_{n+1}^* = x_n^* + \beta \cdot \text{sign}(g_{n+1})$), ajudando a escapar de mínimos locais na superfície de erro e resultando em ataques mais transferíveis.

            ??? note "Imagem de referência (pseudocódigo do MIM — Algoritmo 4)"
                ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20188.webp)

- **Black-box (caixa preta)**: o atacante tem conhecimento limitado, com acesso apenas às entradas e saídas (previsões) do modelo. Nesses cenários, o atacante deve inferir informações do modelo sem acesso direto ao gradiente, tipicamente através de consultas (*queries*). Os ataques de caixa preta se categorizam pela natureza do acesso:
    - *Query-limited*: o atacante é restrito ao número de vezes que pode consultar o modelo.
    - *Partial-information*: o atacante obtém as pontuações de confiança (scores) ou probabilidades de classe.
    - *Decision-based*: o atacante recebe apenas a classificação final (a decisão).

    Algoritmos black-box por busca:

    - **Square Attack**: método eficiente que utiliza busca aleatória para modificar blocos quadrados na imagem de entrada; a perturbação é feita iterativamente — a cada iteração, gera-se uma perturbação $\delta$ em um quadrado de lado $h^{(i)}$ (decrescente segundo um cronograma), projeta-se $\hat{x} + \delta$ de volta à bola de raio $\epsilon$ e ao intervalo $[0,1]^d$, e a atualização só é aceita se reduzir a função de perda $L$ do classificador, até que $N$ iterações se esgotem ou um exemplo adversarial seja encontrado.

        ??? note "Imagem de referência (pseudocódigo do Square Attack)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20189.webp)

    - **SimBA (Simple Black-box Adversarial Attack)**: ataque simples que usa pesquisa pixel a pixel, escolhendo aleatoriamente (sem reposição) uma direção ortogonal $q$ no espaço de entrada e testando se somar ou subtrair uma perturbação $\alpha q$ naquela direção reduz a probabilidade $p_y$ da classe correta; repete-se até que a classe prevista deixe de ser a correta.

        ??? note "Imagem de referência (pseudocódigo do SimBA)"
            ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20190.webp)

### Estratégias de defesa e robustez

A defesa contra ataques adversariais visa tornar os modelos mais **robustos** e suas fronteiras de decisão mais suaves, dificultando que pequenas perturbações causem más classificações.

- **Proteção de acesso (Knowledge and Access Protection)**: medidas de segurança para dificultar a obtenção de informações para um ataque white-box, como ocultar a arquitetura e limitar o número de *queries* ao modelo.
- **Detecção e remoção de perturbações**: sistemas que tentam identificar se a entrada foi adulterada, ou modelos *denoising* para restaurar a entrada original.
- **Suavização de fronteiras de decisão**:
    - *Gaussian Noise Augmentation (GNA)*: aumenta a regularidade das funções de mapeamento, ajudando a prevenir overfitting e suavizar as fronteiras.
    - *Label Smoothing (LS)*: em vez de rótulos "rígidos" (1 para a classe correta, 0 para as outras), modifica os rótulos para uma distribuição mais "suave" — por exemplo, o modelo pode ser treinado para prever cerca de $1-\epsilon$ para a classe correta e distribuir uma pequena porção $\epsilon$ uniformemente entre as outras classes.
- **Aprimoramento do modelo**:
    - *Adversarial Training*: considerada uma das defesas mais eficazes; consiste em treinar o modelo em um conjunto de dados que inclui amostras adversariais geradas durante o próprio treinamento, injetando conhecimento sobre as direções de ataque e levando à aprendizagem de fronteiras mais robustas.
- **Modelos múltiplos**: utiliza ensembles, onde a previsão final é determinada pelo voto majoritário de vários modelos independentes — eficaz porque o erro de um comitê é menor quando os erros dos modelos individuais não são correlacionados, adicionando uma camada de resistência às perturbações.

## Autoencoders (AE)

São redes neurais projetadas para aprender representações codificadas dos dados de entrada, de forma não supervisionada. A arquitetura típica é simétrica: uma camada de entrada ($x_1, \dots, x_6$) conectada a uma camada oculta menor — o "bottleneck" ($a_1, a_2, a_3$) — que por sua vez se conecta a uma camada de saída do mesmo tamanho da entrada, cuja tarefa é reconstruir $x$ ($\hat{x}_1, \dots, \hat{x}_6$).

??? note "Imagem de referência (arquitetura básica de um autoencoder com bottleneck)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20191.webp)

### Arquitetura

Um autoencoder é composto por duas funções principais:

- **Encoder** ($z = f(x)$): comprime a entrada $x$ em uma representação latente $z$ (o "código").
- **Decoder** ($\hat{X} = g(z)$): reconstrói a entrada a partir do código latente $z$, gerando uma aproximação $\hat{X}$.

A rede é treinada minimizando uma função de perda de reconstrução, tipicamente o MSE:

$$\mathcal{L}(x, \hat{x}) = \lVert x - \hat{x} \rVert^2$$

??? note "Imagem de referência (fórmula da perda de reconstrução)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20192.webp)

Se o encoder e o decoder forem lineares e a função de perda for o MSE, o AE aprende o mesmo subespaço que o PCA. Ao introduzir não linearidades (camadas ocultas com ativações como sigmoide ou ReLU), porém, o AE pode aprender variedades não lineares complexas, superando o PCA.

### Bottleneck

Para que o aprendizado seja útil, impõe-se um gargalo (*bottleneck*) na rede — sem isso, ela poderia simplesmente aprender a função identidade, sem extrair características significativas.

- **Autoencoders subcompletos**: a dimensão do espaço latente $z$ é menor que a da entrada $x$, forçando a rede a capturar as características mais salientes dos dados.
- **Autoencoders sobrecompletos**: a dimensão latente é maior que a da entrada. Para evitar que a rede apenas copie os dados (overfitting), é necessário o uso de regularização — por exemplo, regularização L1/L2 (Weight Decay), que incentiva pesos pequenos e modelos mais simples.

### Tipos de Autoencoders

- **Denoising Autoencoders (DAE)**: o modelo é treinado para reconstruir a entrada original $x$ a partir de uma versão corrompida $\tilde{x}$, forçando-o a aprender a estrutura robusta dos dados e a projetar as entradas de volta para a variedade correta.
- **Convolutional Autoencoder**: substitui as camadas densas por camadas de convolução, ideal para imagens. O encoder usa convoluções para extrair características espaciais, reduzindo a dimensionalidade (*downsampling*) até o gargalo; o decoder usa convoluções transpostas (*DeConv*) para fazer o processo inverso (*upsampling*), reconstruindo a imagem a partir do código latente. São excelentes para preservar estrutura espacial, amplamente usados em remoção de ruído e compressão de imagens.
- **Multilayer Autoencoder (Deep Autoencoder)**: estende a arquitetura básica adicionando mais camadas ocultas tanto no encoder quanto no decoder. Enquanto um autoencoder com uma única camada oculta linear se comporta de forma semelhante ao PCA, a adição de camadas extras com ativações não lineares permite aprender relações muito mais complexas — uma redução de dimensionalidade não linear, vista como dois mapeamentos sucessivos: um projetando os dados em um subespaço (possivelmente não linear) e outro mapeando de volta ao espaço original.
- **Regularized Autoencoder**: usa técnicas de regularização na função de custo para evitar overfitting e forçar o modelo a aprender características úteis, em vez de apenas copiar a entrada. Técnicas comuns incluem a regularização L1/L2 (penalizando a magnitude dos pesos) ou a Divergência de Kullback-Leibler (KL) — usada para forçar a distribuição do espaço latente a se assemelhar a uma distribuição específica, fundamental nos VAEs.
- **Sparse Autoencoder**: impõe uma restrição de esparsidade nas unidades da camada oculta, fazendo com que a maioria dos neurônios fique inativa (saída zero ou próxima disso) para qualquer entrada — apenas um pequeno número deve se ativar para representar uma amostra específica. Diferente da abordagem usual (gargalo *undercomplete*), o Sparse Autoencoder permite um espaço latente maior que a entrada (*overcomplete*): sem a restrição de esparsidade, um autoencoder sobrecompleto apenas copiaria a entrada; a esparsidade força a rede a aprender características únicas, mesmo com uma grande dimensão no gargalo.
- **Variational Autoencoder (VAE)**: autoencoders tradicionais geram um espaço latente descontínuo, o que dificulta a geração de novos dados via interpolação. Os VAEs resolvem isso introduzindo uma abordagem probabilística: o encoder $q_\phi(z|x)$ não produz um ponto fixo $z$, mas define, para cada entrada, uma distribuição (média $\mu$ e variância $\sigma$) da qual $z$ é então amostrado antes de seguir para o decoder $p_\theta(x|z)$, que reconstrói $\hat{x}$.

    ??? note "Imagem de referência (arquitetura do VAE: encoder define média/variância, amostragem de z, decoder reconstrói x)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20193.webp)

    Em vez de mapear a entrada para um ponto fixo no espaço latente, o VAE mapeia a entrada para uma **distribuição de probabilidade** (geralmente Gaussiana). O encoder probabilístico $p_\theta(x \mid z)$ reconstrói $x$ a partir da amostra $z$.

    **Função de custo (ELBO)**: o treinamento maximiza o *Evidence Lower Bound* (ELBO), que combina dois termos conflitantes:

    $$\log p_\theta(x^{(i)}) \geq \mathcal{L}(x^{(i)}, \theta, \phi) = \underbrace{\mathbf{E}_z[\log p_\theta(x^{(i)}|z)]}_{\text{Reconstrução dos dados de entrada}} - \underbrace{KL(q_\phi(z|x^{(i)}) \parallel p_\theta(z))}_{\text{Garante que } q \text{ se aproxima de } p}$$

    de modo que $\theta^*, \phi^* = \arg\max_{\theta,\phi}\sum_{i=1}^{N}\mathcal{L}(x^{(i)},\theta,\phi)$.

    ??? note "Imagem de referência (fórmula do ELBO e do objetivo de treinamento do VAE)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20194.webp)

        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20195.webp)

    - *Erro de reconstrução*: maximiza a verossimilhança dos dados, fazendo $\hat{X} \approx X$.
    - *Divergência de Kullback-Leibler (DKL)*: regulariza o espaço latente, forçando a distribuição aprendida $q(z \mid x)$ a ficar próxima de uma distribuição *a priori* $p(z)$ (geralmente uma Gaussiana normal padrão $\mathcal{N}(0, 1)$) — garantindo que o espaço latente seja contínuo e suave, permitindo gerar dados válidos ao amostrar de $p(z)$.

    **Reparametrização**: para permitir o treinamento via backpropagation através do processo de amostragem aleatória (que não é diferenciável), utiliza-se o truque da reparametrização:

    $$z = \mu + \sigma \odot \epsilon, \quad \text{onde } \epsilon \sim \mathcal{N}(0,1)$$

    ??? note "Imagem de referência (fórmula do truque da reparametrização)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20196.webp)

    Isso move a estocasticidade para a variável auxiliar $\epsilon$, permitindo calcular gradientes em relação a $\mu$ e $\sigma$.

    **Limitações**: suavização excessiva dos dados gerados, e ajuste do espaço latente a uma distribuição Gaussiana multivariada — que pode não ser a estrutura real dos dados.

## Generative Adversarial Networks (GANs)

Enquanto VAEs usam densidade explícita/aproximada, as GANs utilizam uma abordagem de densidade **implícita**, baseada em teoria dos jogos, para gerar dados de altíssima qualidade.

**Jogo adversarial**: o sistema é composto por duas redes neurais que competem entre si.

- **Gerador (G)**: tenta criar dados falsos ($G(z)$) a partir de um ruído aleatório $z$ que sejam indistinguíveis dos dados reais — seu objetivo é "enganar" o discriminador.
- **Discriminador (D)**: um classificador binário que recebe tanto dados reais ($x$) quanto dados falsos ($G(z)$) e tenta distinguir qual é qual.

**Função objetivo minimax**: o treinamento é formulado como um jogo de soma zero minimax, com a função valor $V(D,G)$:

$$\min_G \max_D V(D,G) = \mathbb{E}_{x\sim p_{dados}}[\log D(x)] + \mathbb{E}_{z\sim p_z}[\log(1-D(G(z)))]$$

??? note "Imagem de referência (fórmula da função objetivo minimax da GAN)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20197.webp)

O Discriminador quer maximizar essa função ($D(x) \approx 1$ para reais, $D(G(z)) \approx 0$ para falsos), e o Gerador quer minimizá-la (quer que $D(G(z)) \approx 1$, enganando o discriminador).

**Processo de treinamento**: ocorre de forma alternada. Fixa-se $G$ e treina-se $D$ para classificar corretamente reais vs. falsos (gradiente ascendente); depois fixa-se $D$ e treina-se $G$ — na prática, em vez de minimizar $\log(1-D(G(z)))$, maximiza-se $\log(D(G(z)))$ para evitar gradientes saturados (muito pequenos) no início do treino, quando o gerador ainda é ruim e o discriminador vence facilmente.

O equilíbrio ideal (**Equilíbrio de Nash**) ocorre quando o gerador produz dados perfeitos e o discriminador não consegue mais distingui-los dos reais, resultando em $D(x) = 0.5$ para qualquer entrada.
