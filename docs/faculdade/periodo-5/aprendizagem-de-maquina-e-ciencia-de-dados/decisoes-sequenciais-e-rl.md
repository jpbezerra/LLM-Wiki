# DECISÕES SEQUENCIAIS E APRENDIZAGEM POR REFORÇO

## Decisões Sequenciais

Diferente dos problemas de aprendizado supervisionado ou classificação estática, problemas de **decisões sequenciais** envolvem um agente que deve tomar uma série de decisões ao longo do tempo para atingir um objetivo, em um ambiente que **não é determinístico**: quando o agente executa uma ação, o resultado não é garantido, e o agente deve ponderar tanto a utilidade (o quão bom é um estado) quanto a incerteza (a probabilidade de alcançar esse estado).

!!! note "Por que não basta um plano fixo"
    Enquanto algoritmos de busca clássicos (como o A\*) procuram um caminho fixo do início ao fim, em ambientes estocásticos (incertos) um plano fixo falha: se o agente tentar ir para o "Norte" mas escorregar para o "Leste", o plano original quebra. Por isso, a solução para problemas sequenciais é uma **política** (uma função universal de reação a qualquer estado), e não um caminho simples e pré-determinado.

### Princípio da maximização da utilidade esperada

A busca racional para a tomada de decisão é a **Utilidade Esperada** (EU, *Expected Utility*). Seja $A$ uma ação e $E$ a evidência (conhecimento atual) do agente, com $\text{Result}_i(A)$ os possíveis estados resultantes dessa ação. A utilidade esperada é a soma das utilidades de todos os resultados possíveis, ponderada pela probabilidade de ocorrerem:

$$EU(A|E) = \sum_i P(\text{Result}_i(A)|Do(A), E) \times U(\text{Result}_i(A))$$

??? note "Imagem de referência (fórmula da Utilidade Esperada)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20220.webp)

O agente racional deve sempre escolher a ação que maximiza essa soma. $E$ resume a evidência que o agente possui do mundo, e $\text{Do}(A)$ indica que a ação $A$ foi executada no estado atual.

!!! example "Exemplo"
    Um grid-world clássico: a interação termina quando o agente alcança um dos estados finais ($+1$ ou $-1$). As ações disponíveis são Up, Down, Left e Right, em um ambiente totalmente observável (o agente sabe onde está), mas com ações não confiáveis (locomoção estocástica — ex: 80% de chance de ir na direção pretendida, 10% de desviar para cada lado). Se o agente bater em uma parede, permanece no mesmo quadrado. Em cada estado $s$ não terminal, o agente recebe uma recompensa $R(s) = -0{,}04$; nos dois estados finais, $R(s) = +1$ ou $R(s) = -1$. Por enquanto, a utilidade pode ser dada pela soma das recompensas recebidas.

    ??? note "Imagem de referência (grid-world com estados finais e modelo de transição estocástico)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20221.webp)

### Recompensas

Para avaliar se uma sequência de estados é boa ou não, atribuem-se recompensas a cada estado visitado. Existem duas formas de somá-las:

- **Recompensas aditivas**: a utilidade é a soma simples de todas as recompensas, $U_h([s_0,s_1,\dots]) = R(s_0) + R(s_1) + R(s_2) + \dots$

    ??? note "Imagem de referência (fórmula da utilidade aditiva)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20222.webp)

    Se o horizonte for infinito, essa soma pode divergir para o infinito, tornando impossível comparar duas sequências infinitas.

- **Recompensas descontadas**: aplica-se um fator de desconto $\gamma$, com $0 \leq \gamma \leq 1$. Se $\gamma$ é próximo de 0, o agente se importa apenas com recompensas imediatas; se é próximo de 1, valoriza recompensas futuras quase tanto quanto as atuais. Matematicamente, o fator de desconto garante que a série geométrica convirja para um valor finito mesmo em horizontes infinitos, permitindo a comparação matemática de políticas.

### Política

Em ambientes incertos, não buscamos uma sequência de ações, mas sim uma **política** $\pi$: um mapeamento $\pi(s)$ que diz ao agente qual é a melhor ação a tomar para qualquer estado $s$ em que ele se encontre.

A **política ótima** ($\pi^*$) é aquela que, se seguida, resulta na maior utilidade esperada acumulada ao longo do tempo:

$$\pi^* = \arg\max_\pi E[\text{Recompensas acumuladas}|\pi]$$

??? note "Imagem de referência (fórmula da política ótima)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20223.webp)

### Processos de Decisão de Markov (MDP)

São a estrutura matemática fundamental utilizada para modelar e resolver problemas de decisão sequencial sob incerteza. Seus componentes são:

- **Estados (S)**: conjunto de estados possíveis.
- **Ações (A)**: conjunto de ações disponíveis em cada estado.
- **Modelo de Transição (T ou P)**: $T(s, a, s')$ é a probabilidade de chegar ao estado $s'$ dado que a ação $a$ foi executada no estado $s$.
- **Função de Recompensa (R)**: $R(s)$ ou $R(s, a)$ é o valor imediato recebido ao entrar em um estado.

**Propriedade de Markov**: a característica central é que o futuro depende apenas do **estado atual**, e não da história de como o agente chegou lá:

$$P(s_{t+1}|s_t, a_t, s_{t-1}, a_{t-1}, \dots) = P(s_{t+1}|s_t, a_t)$$

??? note "Imagem de referência (fórmula da propriedade de Markov)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20224.webp)

### Algoritmo de Value Iteration (Iteração de Valor)

É o algoritmo central para resolver MDPs quando o modelo de transição $T$ e as recompensas $R$ são conhecidos. O objetivo é calcular a **Utilidade Real** $U(s)$ (ou função de valor) de cada estado — que não é apenas a recompensa imediata, mas a recompensa imediata mais a utilidade descontada do próximo estado para onde o agente vai, assumindo que ele agirá de forma ótima a partir daí.

**Equação de Bellman**: a relação fundamental que permite resolver o MDP.

$$U(s) = R(s) + \gamma \max_a \sum_{s'} T(s,a,s')U(s')$$

??? note "Imagem de referência (fórmula da Equação de Bellman)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20225.webp)

- $R(s)$: recompensa imediata.
- $\gamma$: fator de desconto.
- $\max_a$: o agente escolhe a melhor ação possível.
- $\sum_{s'} T(\ldots) U(s')$: a média ponderada (esperança) da utilidade dos possíveis estados futuros $s'$.

**Algoritmo**: como as utilidades dos estados são interdependentes (a utilidade de $A$ depende de $B$, e $B$ pode depender de $A$), usa-se uma abordagem iterativa de programação dinâmica.

1. **Inicialização**: começar com utilidades arbitrárias (geralmente zero) para todos os estados, $U_0(s) = 0$.
2. **Iteração**: atualizar a utilidade de todos os estados simultaneamente com base nas utilidades da iteração anterior, usando a regra de Bellman:

    $$U_{k+1}(s) \leftarrow R(s) + \gamma \max_a \sum_{s'} T(s,a,s')U_k(s')$$

    ??? note "Imagem de referência (fórmula de atualização iterativa da Equação de Bellman)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20226.webp)

3. **Convergência**: repetir até que a mudança nas utilidades entre iterações seja muito pequena (menor que um limiar $\epsilon$). O processo converge para os valores ótimos únicos devido à propriedade de contração do fator de desconto.
4. **Extração da política**: uma vez obtidos os valores finais $U(s)$, a política ótima $\pi^*(s)$ é simplesmente escolher a ação que maximiza o somatório de transição:

    $$\pi^*(s) = \arg\max_a \sum_{s'} T(s,a,s')U(s')$$

    ??? note "Imagem de referência (fórmula de extração da política ótima)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20227.webp)

!!! example "Exemplo completo"
    No mesmo grid-world 4×3 (recompensa $-0{,}04$ por passo, $+1$ e $-1$ nos estados finais), aplica-se $U(s) = R(s) + \gamma\max_a\sum_{s'}T(s,a,s')U(s')$. Por exemplo, a utilidade do estado $(1,1)$ considerando as quatro ações possíveis é:

    $$U(1,1) = -0{,}04 + \gamma \max\begin{cases} 0{,}8\,U(1,2) + 0{,}1\,U(2,1) + 0{,}1\,U(1,1) & \text{(Up)} \\ 0{,}9\,U(1,1) + 0{,}1\,U(2,1) & \text{(Left)} \\ 0{,}9\,U(1,1) + 0{,}1\,U(2,1) & \text{(Down)} \\ 0{,}8\,U(2,1) + 0{,}1\,U(1,2) + 0{,}1\,U(1,1) & \text{(Right)} \end{cases}$$

    ??? note "Imagem de referência (grid-world e fórmula de U(1,1) expandida nas 4 ações)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20228.webp)

    Implementando em R: as recompensas são inicializadas em `rw = matrix(-0.04, 1, 11)`, com `rw[1,10] = -1` e `rw[1,11] = 1`, e as utilidades começam zeradas em `value = matrix(0, 1, 11)`.

    ??? note "Imagem de referência (inicialização das recompensas e utilidades em R)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20229.webp)

    Na 1ª iteração de `value = update_value(...)`, todas as utilidades de entrada são 0; a saída já reflete a recompensa imediata de cada estado (ex: $-0{,}04$ na maioria, $1{,}00$ no estado objetivo, $-1{,}00$ no estado de penalidade).

    ??? note "Imagem de referência (1ª iteração: utilidades de entrada e saída)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20230.webp)

    A política extraída dessa 1ª iteração (`return_policy(...)`) ainda é bastante aleatória (RG=Right, LF=Left, UP=Up, DW=Down).

    ??? note "Imagem de referência (política resultante da 1ª iteração, ainda aleatória)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20231.webp)

    Na 2ª iteração, o "bom estado" (1,3) — vizinho do objetivo — já é identificado, com utilidade $0{,}752$.

    ??? note "Imagem de referência (2ª iteração: bom estado (1,3) identificado)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20232.webp)

    Após mais iterações, os estados (2,3) e (1,2) também se tornam "bons", pois levam ao estado (1,3) pelas ações UP e RG, respectivamente.

    ??? note "Imagem de referência (iteração seguinte: estados (2,3) e (1,2) identificados como bons)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20233.webp)

    Continuando, o estado (3,4) é identificado como um estado que deve ser evitado.

    ??? note "Imagem de referência (iteração seguinte: estado (3,4) a evitar)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20234.webp)

    Depois de várias iterações, as utilidades convergem (ex: $U(1,1)=0{,}8115$) e a política final indica claramente ir na direção do objetivo com recompensa $+1$, evitando o estado com recompensa $-1$.

    ??? note "Imagem de referência (utilidades e política finais após convergência)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20235.webp)

## Aprendizagem por Reforço (Reinforcement Learning — RL)

Aborda o problema de como um agente autônomo, agindo em um ambiente, pode aprender a escolher ações ótimas para atingir seus objetivos. O problema fundamental do RL é que o agente **não conhece** o modelo de transição nem a função de recompensa *a priori* — ele deve aprender interagindo com o próprio ambiente. O agente está no estado $s_t$, executa uma ação $a_t$, o ambiente devolve uma recompensa $r_t$ e o novo estado $s_{t+1}$.

!!! note "MDP vs. RL"
    No MDP, o agente planeja mentalmente, pois já conhece $T$ e $R$. No RL, o agente precisa explorar o mundo real para descobrir quais ações levam a quais recompensas.

### Q-Learning

O Q-Learning é um método *model-free* (livre de modelo): o agente pode aprender a política ótima sem nunca aprender explicitamente as probabilidades de transição $T$ ou as recompensas $R$.

**Função Q**: em vez de aprender a utilidade do estado $U(s)$, o agente aprende a utilidade de tomar uma ação específica em um estado. Define-se $Q(s, a)$ como o valor de realizar a ação $a$ no estado $s$ e, a partir daí, agir de forma ótima, de modo que $U(s) = \max_a Q(s,a)$.

??? note "Imagem de referência (relação entre U(s) e Q(s,a))"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20236.webp)

Isso é vantajoso porque, conhecendo os valores de $Q$, o agente pode escolher a melhor ação simplesmente olhando qual maximiza $Q(s, a)$, sem precisar saber as probabilidades de transição para calcular o futuro esperado.

**Q-Table**: para ambientes com estados e ações finitos, o conhecimento é armazenado em uma tabela de dimensão $N \times M$ (Estados × Ações), inicialmente preenchida com valores aleatórios ou zeros.

**Algoritmo de atualização**: o agente explora o ambiente e atualiza a Q-Table iterativamente. A regra de atualização se baseia na diferença temporal (*Temporal Difference* — TD) entre o que o agente esperava receber e o que de fato conseguiu:

$$Q(s,a) \leftarrow Q(s,a) + \alpha\left[\underbrace{r + \gamma\max_{a'}Q(s',a')}_{\text{Nova Estimativa}} - \underbrace{Q(s,a)}_{\text{Estimativa Atual}}\right]$$

Onde $r$ é a recompensa imediata recebida; $\max_{a'}Q(s',a')$ é a melhor estimativa atual de utilidade futura a partir do novo estado $s'$; $\alpha$ (taxa de aprendizagem) determina o quanto a nova informação substitui a antiga ($0 < \alpha \leq 1$) — se $\alpha=1$ o agente ignora o histórico, se $\alpha \approx 0$ aprende muito lentamente; e $\gamma$ (fator de desconto) é o peso dado ao futuro.

??? note "Imagem de referência (fórmula da atualização Q-Learning e detalhamento dos componentes)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20237.webp)

O termo entre colchetes é o **erro de previsão** (TD Error) — representa a "surpresa" do agente: se positivo, a ação foi melhor do que o esperado; se negativo, foi pior.

**Procedimento:**

1. Inicializar arbitrariamente os valores $Q(s, a)$ para todos os pares estado-ação.
2. Dado um estado inicial, executar uma trajetória de aprendizagem:
    - Escolher e executar uma ação $a_t$.
    - Registrar a recompensa $r_t$ recebida.
    - Observar o novo estado $s_{t+1}$.
    - Atualizar o valor de $Q(s_t, a_t)$ segundo a equação de aprendizagem.
3. Repetir o processo até a convergência dos valores da Q-Table.

### Políticas de escolha de ação

O agente enfrenta constantemente o dilema entre explorar (tentar ações novas para descobrir recompensas desconhecidas) e explotar (usar o conhecimento atual para maximizar a recompensa imediata).

- **Política $\epsilon$-Greedy (Guloso)**: a estratégia mais simples e popular. Com probabilidade $1-\epsilon$, escolhe a melhor ação conhecida (*exploitation*), $\text{argmax}_a Q(s,a)$; com probabilidade $\epsilon$, escolhe uma ação aleatória (*exploration*). O valor de $\epsilon$ pode começar alto (muita exploração) e diminuir ao longo do tempo, concentrando-se progressivamente na otimização.
- **Política Softmax (Exploração de Boltzmann)**: a $\epsilon$-Greedy tem um defeito — quando explora, trata a pior ação e a segunda melhor ação com a mesma probabilidade. A Softmax escolhe ações probabilisticamente com base em seus valores $Q$: ações melhores têm maior chance de serem escolhidas, mas as piores não se tornam impossíveis.

    $$P(a|s) = \frac{e^{Q(s,a)/\tau}}{\sum_{a'}e^{Q(s,a')/\tau}}$$

    ??? note "Imagem de referência (fórmula da política Softmax)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20238.webp)

    $\tau$ é a temperatura: se alta, a escolha é quase aleatória (exploração); se baixa, o comportamento é mais determinístico (explotação).

- **Política UCB (Upper Confidence Bound)**: favorece explicitamente ações que o agente conhece pouco, adicionando um bônus de exploração baseado em quantas vezes a ação foi testada:

    $$a = \arg\max_a\left[Q(s,a) + c\sqrt{\frac{\ln N(s)}{N(s,a)}}\right]$$

    ??? note "Imagem de referência (fórmula da política UCB)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20239.webp)

    $N(s)$ é o número de visitas ao estado, $N(s, a)$ é o número de vezes que a ação foi tomada, e $c$ controla o peso da exploração.
