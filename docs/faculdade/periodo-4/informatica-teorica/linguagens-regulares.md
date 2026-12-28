# LINGUAGENS REGULARES

## Autômatos finitos

Um **autômato finito** é um modelo matemático de computador: uma máquina abstrata com um número finito de estados. É o modelo mais simples que vamos estudar, e serve de base para tudo que vem depois.

Formalmente, um autômato finito é definido por uma **5-upla** $M = (Q, \Sigma, \delta, q_0, F)$, onde:

| Componente | Significado |
| --- | --- |
| $Q$ | conjunto finito de **estados** — as diferentes configurações em que a máquina pode se encontrar |
| $\Sigma$ | **alfabeto** finito de símbolos que o autômato pode ler na cadeia de entrada |
| $\delta$ | **função de transição**, $\delta: Q \times \Sigma \rightarrow Q$ — determina para qual estado a máquina vai, dado o estado atual e o símbolo lido |
| $q_0$ | **estado inicial**, $q_0 \in Q$ |
| $F$ | conjunto de **estados finais/de aceitação**, $F \subseteq Q$ — se, ao terminar de ler a entrada, o autômato estiver em um desses estados, a cadeia é aceita |

### Diagrama de estados

A forma usual de representar um autômato é por um diagrama de estados: o estado inicial $q_0$ é indicado por uma seta vinda "do nada", os estados de aceitação são desenhados com círculo duplo, e cada seta entre estados (rotulada por um símbolo do alfabeto) é chamada de **transição**. Se, ao final da leitura, a cadeia não termina em um estado de aceitação, ela é rejeitada.

A representação do autômato $M_1$ a seguir ilustra essas convenções: $q_1$ (inicial) tem um laço em `0` e uma transição em `1` para $q_2$ (estado de aceitação, círculo duplo); $q_2$ tem um laço em `1` e uma transição em `0` para $q_3$; $q_3$ tem transições em `0` e `1` de volta para $q_2$.

Sua descrição formal é $M_1 = (Q, \Sigma, \delta, q_0, F)$, com $Q = \{q_1, q_2, q_3\}$, $\Sigma = \{0, 1\}$, $q_0 = q_1$, $F = \{q_2\}$, e função de transição:

| $\delta$ | 0 | 1 |
| --- | --- | --- |
| $q_1$ | $q_1$ | $q_2$ |
| $q_2$ | $q_3$ | $q_2$ |
| $q_3$ | $q_2$ | $q_2$ |

??? note "Diagrama de estados de $M_1$ (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%201.webp)

### Linguagem de um autômato

Se $A$ é o conjunto de todas as cadeias que uma máquina $M$ aceita, dizemos que $A$ é a **linguagem de $M$**, escrito $L(M) = A$, e que $M$ *reconhece* (ou *aceita*) $A$.

!!! note "Aceitar cadeias vs. reconhecer linguagens"
    Uma máquina aceita *várias* cadeias, mas reconhece apenas *uma* linguagem. Mesmo que uma máquina não aceite cadeia alguma, ela ainda reconhece uma linguagem — o conjunto vazio.

Formalmente: seja $M = (Q, \Sigma, \delta, q_0, F)$ e seja $w = w_1 w_2 \ldots w_n$ uma cadeia com cada $w_i \in \Sigma$. Dizemos que $M$ aceita $w$ se existe uma sequência de estados $r_0, r_1, \ldots, r_n \in Q$ tal que:

1. $r_0 = q_0$ — a máquina começa no estado inicial;
2. $\delta(r_i, w_{i+1}) = r_{i+1}$ para $i = 0, \ldots, n-1$ — a máquina avança de estado em estado conforme a função de transição;
3. $r_n \in F$ — a máquina aceita se termina em um estado de aceitação.

$M$ reconhece a linguagem $A$ se $A = \{w \mid M \text{ aceita } w\}$. Uma linguagem é chamada de **linguagem regular** se algum autômato finito a reconhece.

!!! example "Exemplo"
    A linguagem reconhecida é $A = \{w \mid w \text{ contém pelo menos um } 1 \text{ e um número par de } 0\text{'s segue após o último } 1 \text{ da cadeia}\}$. O diagrama abaixo é o mesmo autômato $M_1$ já descrito acima.

    ??? note "Diagrama de estados"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%202.webp)

### Exemplos de autômatos

**1. $M_2$** — aceita cadeias que terminam em 1.

| | 0 | 1 |
| --- | --- | --- |
| $q_1$ | $q_1$ | $q_2$ |
| $q_2$ | $q_1$ | $q_2$ |

$Q = \{q_1, q_2\}$, $\Sigma = \{0,1\}$, $q_0 = q_1$, $F = \{q_2\}$. Linguagem: $A = \{w \mid w \text{ termina em } 1\}$.

??? note "Diagrama de estados de $M_2$"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%203.webp)

**2. $M_3$** — aceita cadeias que terminam em 0 (ou a cadeia vazia).

A tabela de transição tem exatamente a mesma forma de $M_2$, mas com $F = \{q_1\}$. Linguagem: $A = \{w \mid w \text{ termina em } 0 \text{ ou } w = \varepsilon\}$.

??? note "Diagrama de estados de $M_3$"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%204.webp)

**3. $M_4$** — aceita cadeias que começam e terminam com o mesmo símbolo.

$Q = \{q_1, q_2, s, r_1, r_2\}$, $\Sigma = \{a, b\}$, $q_0 = s$, $F = \{q_1, r_1\}$:

| | a | b |
| --- | --- | --- |
| $q_1$ | $q_1$ | $q_2$ |
| $q_2$ | $q_1$ | $q_2$ |
| $s$ | $q_1$ | $r_1$ |
| $r_1$ | $r_2$ | $r_1$ |
| $r_2$ | $r_2$ | $r_1$ |

??? note "Diagrama de estados de $M_4$"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%205.webp)

**4. $M_5$** — um "contador módulo 3" com um símbolo especial de reset.

$Q = \{q_0, q_1, q_2\}$, $\Sigma = \{0, 1, 2, \langle\text{RESET}\rangle\}$, $F = \{q_0\}$:

| | 0 | 1 | 2 | ⟨RESET⟩ |
| --- | --- | --- | --- | --- |
| $q_0$ | $q_0$ | $q_1$ | $q_2$ | $q_0$ |
| $q_1$ | $q_1$ | $q_2$ | $q_0$ | $q_0$ |
| $q_2$ | $q_2$ | $q_0$ | $q_1$ | $q_0$ |

As regras gerais por trás dessa tabela são: $\delta_i(q_j, 0) = q_j$; $\delta_i(q_j, 1) = q_k$ onde $k = j+1 \bmod i$; $\delta_i(q_j, 2) = q_k$ onde $k = j + 2 \bmod i$; e $\delta_i(q_j, \langle\text{RESET}\rangle) = q_0$. A linguagem reconhecida é $A = \{w \mid$ a soma dos símbolos de $w$ é $0 \bmod 3$, exceto que ⟨RESET⟩ zera o contador$\}$.

??? note "Diagrama de estados de $M_5$"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%206.webp)

## Como projetar um autômato finito

Projetar um autômato segue um roteiro de três passos:

1. **Entender o alfabeto** — quais símbolos a cadeia de entrada pode conter.
2. **Deduzir os estados possíveis ($Q$)** — a partir do alfabeto, descobrir quais "situações" a máquina precisa distinguir; isso já revela quais estados são de aceitação e qual é o estado inicial (geralmente aquele em que a máquina se encontraria ao ler a cadeia vazia).
3. **Mapear as funções de transição** — para cada estado e cada símbolo, decidir para onde a máquina vai.

!!! example "Exemplo 1 — número ímpar de 1's"
    Seja $\Sigma = \{0, 1\}$ e considere a linguagem das cadeias $w$ aceitas se e somente se o número de 1's em $w$ for ímpar. Como o número de 0's não influencia a aceitação, os únicos estados necessários são $q_{par}$ e $q_{ímpar}$, com $q_{ímpar}$ sendo o estado de aceitação. Como a cadeia vazia tem zero 1's (um número par), o estado inicial é $q_{par}$. Nas transições, ler um 0 nunca muda de estado; ler um 1 sempre alterna entre os dois estados:

    | | 0 | 1 |
    | --- | --- | --- |
    | $q_{par}$ | $q_{par}$ | $q_{ímpar}$ |
    | $q_{ímpar}$ | $q_{ímpar}$ | $q_{par}$ |

    $q_0 = q_{par}$, $F = \{q_{ímpar}\}$.

    ??? note "Diagrama de estados"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%207.webp)

!!! example "Exemplo 2 — cadeias que contêm '001'"
    Com $\Sigma = \{0, 1\}$, queremos aceitar cadeias que contenham a subcadeia "001" em algum ponto. Aqui é preciso rastrear o progresso do casamento do padrão: ainda não viu nada do padrão ($q$), acabou de ver "0" ($q_0$), acabou de ver "00" ($q_{00}$), e acabou de ver "001" ($q_{001}$, estado de aceitação, que passa a ser absorvente). O estado inicial é $q$:

    | | 0 | 1 |
    | --- | --- | --- |
    | $q$ | $q_0$ | $q$ |
    | $q_0$ | $q_{00}$ | $q$ |
    | $q_{00}$ | $q_{00}$ | $q_{001}$ |
    | $q_{001}$ | $q_{001}$ | $q_{001}$ |

    $F = \{q_{001}\}$.

    ??? note "Diagrama de estados"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%208.webp)

## Operações regulares

As **operações regulares** servem para estudar propriedades das linguagens regulares e para construir linguagens novas a partir de linguagens já conhecidas. Dadas linguagens $A$ e $B$:

| Operação | Definição |
| --- | --- |
| União | $A \cup B = \{x \mid x \in A \text{ ou } x \in B\}$ |
| Concatenação | $A \circ B = \{xy \mid x \in A \text{ e } y \in B\}$ |
| Estrela (fecho de Kleene) | $A^* = \{x_1 x_2 \ldots x_k \mid k \geq 0 \text{ e cada } x_i \in A\}$ |

!!! example "Exemplo numérico"
    Suponha que o alfabeto $\Sigma$ seja o alfabeto padrão de 26 letras $\{a, b, \ldots, z\}$. Se $A = \{\text{legal}, \text{ruim}\}$ e $B = \{\text{garoto}, \text{garota}\}$, então:

    - $A \cup B = \{\text{legal}, \text{ruim}, \text{garoto}, \text{garota}\}$
    - $A \circ B = \{\text{legalgaroto}, \text{legalgarota}, \text{ruimgaroto}, \text{ruimgarota}\}$
    - $A^* = \{\varepsilon, \text{legal}, \text{ruim}, \text{legallegal}, \text{legalruim}, \text{ruimlegal}, \text{ruimruim}, \text{legallegallegal}, \ldots\}$

    ??? note "Foto do quadro"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%209.webp)

### Fecho sob uma operação

Uma coleção de objetos é **fechada** sob uma operação se aplicar essa operação a membros da coleção sempre produz um objeto que ainda está na coleção.

!!! example
    O conjunto dos naturais é fechado sob a multiplicação, mas não sob a divisão: $1$ e $2$ são naturais, mas $1/2$ não é.

**Teorema.** A classe das linguagens regulares é fechada sob união: se $A_1$ e $A_2$ são regulares, $A_1 \cup A_2$ também é.

*Ideia da prova.* Se $A_1$ e $A_2$ são regulares, existem autômatos $M_1$ e $M_2$ que as reconhecem. Para reconhecer $A_1 \cup A_2$, construímos um autômato $M$ que aceita a entrada exatamente quando $M_1$ ou $M_2$ aceitaria. A dificuldade é que não é possível "simular $M_1$ e depois $M_2$": é preciso simular as duas *simultaneamente*, de modo que seus estados fiquem interligados passo a passo.

*Prova.* Sejam $M_1 = (Q_1, \Sigma, \delta_1, q_1, F_1)$ reconhecendo $A_1$ e $M_2 = (Q_2, \Sigma, \delta_2, q_2, F_2)$ reconhecendo $A_2$. Construímos $M = (Q, \Sigma, \delta, q, F)$ como segue:

- **Estados**: $Q = \{(r_1, r_2) \mid r_1 \in Q_1, r_2 \in Q_2\} = Q_1 \times Q_2$, o produto cartesiano — o conjunto de todos os pares de estados.
- **Alfabeto**: como $M_1$ e $M_2$ compartilham o alfabeto, $\Sigma$ permanece o mesmo (se fossem diferentes, $\Sigma = \Sigma_1 \cup \Sigma_2$).
- **Transição**: para cada par $(r_1, r_2) \in Q$ e cada $a \in \Sigma$, $\delta((r_1,r_2), a) = (\delta_1(r_1, a), \delta_2(r_2, a))$ — $M$ avança as duas "simulações" em paralelo.
- **Estado inicial**: $q = (q_1, q_2)$.
- **Estados de aceitação**: $F = \{(r_1, r_2) \mid r_1 \in F_1 \text{ ou } r_2 \in F_2\}$, equivalente a $F = (F_1 \times Q_2) \cup (Q_1 \times F_2)$ — ou seja, $M$ aceita se $M_1$ *ou* $M_2$ chegou a um estado de aceitação, não importando onde a outra parou.

!!! warning "Por que não $F = F_1 \times F_2$?"
    Se definíssemos os estados de aceitação de $M$ como $F_1 \times F_2$, $M$ só aceitaria quando *ambas* as máquinas aceitassem ao mesmo tempo — isso provaria o fecho sob **interseção**, não sob união.

Com essa construção, provamos o fecho sob união. A classe das linguagens regulares é também fechada sob **concatenação** — a ideia é semelhante, mas em vez de aceitar quando $M_1$ *ou* $M_2$ aceita, $M$ precisa aceitar quando a entrada puder ser quebrada em duas partes, a primeira aceita por $M_1$ e a segunda por $M_2$. O obstáculo é que $M$ não sabe *onde* fazer esse corte — e resolver esse problema exige introduzir o **não-determinismo**.

## Não-determinismo

Em uma computação **determinística**, estando em um estado e lendo o próximo símbolo, sempre sabemos exatamente qual é o próximo estado. Em uma máquina **não-determinística**, várias escolhas podem existir para o próximo estado em qualquer ponto da computação. O não-determinismo é uma generalização do determinismo: todo autômato finito determinístico (AFD) é automaticamente um autômato finito não-determinístico (AFN).

### AFD vs. AFN

| Aspecto | AFD | AFN |
| --- | --- | --- |
| Transições por símbolo | Exatamente uma seta de saída para cada símbolo do alfabeto, em cada estado | Pode ter zero, uma ou várias setas para o mesmo símbolo |
| Rótulos das setas | Apenas símbolos do alfabeto | Símbolos do alfabeto **ou** $\varepsilon$ (transição sem consumir entrada) |
| Forma da computação | Uma única linha (uma "thread") | Uma árvore de possibilidades, com vários ramos computando em paralelo |

??? note "Exemplos de diagramas de AFD e AFN (fotos do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2010.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2011.webp)

**Comparação visual** entre um AFN e o AFD equivalente para a mesma linguagem:

??? note "AFN e AFD equivalente (fotos do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2012.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2013.webp)

### Definição formal de AFN

Um AFN é uma 5-upla $(Q, \Sigma, \delta, q_0, F)$, onde a única diferença estrutural para o AFD está na função de transição:

$$\delta: Q \times \Sigma_\varepsilon \rightarrow \mathcal{P}(Q)$$

Aqui, $\Sigma_\varepsilon = \Sigma \cup \{\varepsilon\}$, e $\mathcal{P}(Q)$ é o **conjunto das partes** de $Q$ (o conjunto de todos os subconjuntos de $Q$) — ou seja, a transição pode levar a um *conjunto* de estados possíveis, não a um único estado.

??? note "Exemplo de AFN e sua função de transição (fotos do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2014.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2015.webp)

Formalmente, $N$ aceita $w$ se podemos escrever $w = y_1 y_2 \ldots y_n$ com cada $y_i \in \Sigma_\varepsilon$, e existe uma sequência de estados $r_0, \ldots, r_n \in Q$ tal que:

1. $r_0 = q_0$;
2. $r_{i+1} \in \delta(r_i, y_{i+1})$ para $i = 0, \ldots, n-1$ — ou seja, $r_{i+1}$ é um dos próximos estados *permitidos*;
3. $r_n \in F$.

Uma linguagem é regular se, e somente se, algum AFN a reconhece.

### Equivalência entre AFN e AFD

Duas máquinas são **equivalentes** se reconhecem a mesma linguagem. O resultado central aqui é:

**Teorema.** Todo AFN tem um AFD equivalente.

*Ideia da prova.* Se o AFN tem $k$ estados, ele tem $2^k$ subconjuntos de estados possíveis. Cada subconjunto corresponde a uma das "configurações simultâneas" que o AFD precisa memorizar — portanto, o AFD equivalente terá $2^k$ estados (um para cada subconjunto).

*Prova.* Seja $N = (Q, \Sigma, \delta, q_0, F)$ um AFN que reconhece $A$. Construímos $M = (Q', \Sigma, \delta', q_0', F')$ que reconhece $A$.

**Caso sem setas $\varepsilon$:**

- $Q' = \mathcal{P}(Q)$ — todo estado de $M$ é um subconjunto de estados de $N$.
- $\delta'(R, a) = \{q \in Q \mid q \in \delta(r, a) \text{ para algum } r \in R\}$ — ao ler $a$ no estado $R$, $M$ olha para onde $a$ leva cada estado de $R$ e toma a união de todos esses destinos.
- $q_0' = \{q_0\}$.
- $F' = \{R \in Q' \mid R \text{ contém algum estado de aceitação de } N\}$.

??? note "Ilustração da construção por subconjuntos"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2016.webp)

**Caso com setas $\varepsilon$:** além do que já foi descrito, define-se $E(R)$ como a coleção de estados atingíveis a partir de $R$ seguindo apenas setas $\varepsilon$ (incluindo os próprios membros de $R$):

$$E(R) = \{q \mid q \text{ é atingível a partir de } R \text{ por } 0 \text{ ou mais setas } \varepsilon\}, \quad R \subseteq Q$$

A função de transição de $M$ passa a aplicar o fecho-$\varepsilon$ após cada passo: $\delta'(R, a) = \{q \in Q \mid q \in E(\delta(r,a)) \text{ para algum } r \in R\}$. O estado inicial também precisa ser "fechado": $q_0' = E(\{q_0\})$.

### Conversão passo a passo: de AFN para AFD

Tomando o AFN $N_4$ como exemplo:

??? note "Diagrama de estados de $N_4$"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2017.webp)

**1 — Definir formalmente o AFN.** $Q = \{1, 2, 3\}$, $\Sigma = \{a, b\}$, $q_0 = 1$, $F = \{1\}$. Quando um estado não tem setas $\varepsilon$ explícitas, convencionamos que a transição $\varepsilon$ desse estado é ele mesmo:

| δ | a | b | ε |
| --- | --- | --- | --- |
| 1 | ∅ | {2} | {3} |
| 2 | {2, 3} | {3} | {2} |
| 3 | {1} | ∅ | {3} |

**2 — Definir formalmente o AFD.** $Q'$ contém todos os subconjuntos de $\{1,2,3\}$, um total de $2^3 = 8$ estados: $Q' = \{\emptyset, \{1\}, \{2\}, \{3\}, \{1,2\}, \{1,3\}, \{2,3\}, \{1,2,3\}\}$. Primeiro, montamos $\delta'$ *sem* aplicar o fecho-$\varepsilon$ (quando o resultado de uma transição envolve união de conjuntos, basta unir; quando dá $\emptyset$, ignora-se):

| δ' | a | b |
| --- | --- | --- |
| ∅ | ∅ | ∅ |
| {1} | ∅ | {2} |
| {2} | {2, 3} | {3} |
| {3} | {1} | ∅ |
| {1, 2} | {2, 3} | {2, 3} |
| {1, 3} | {1} | {2} |
| {2, 3} | {1, 2, 3} | {3} |
| {1, 2, 3} | {1, 2, 3} | {2, 3} |

Agora aplicamos o **ECLOSE()**: como $\delta(\{3\}, a) = \{1\}$ e $E(\{1\}) = \{1, 3\}$, toda ocorrência de $\{1\}$ nas transições passa a incluir o $\{3\}$ também (já que $E(\{2\}) = \{2\}$ e $E(\{3\}) = \{3\}$, essas linhas não mudam):

| δ' | a | b |
| --- | --- | --- |
| ∅ | ∅ | ∅ |
| {1} | ∅ | {2} |
| {2} | {2, 3} | {3} |
| {3} | {1, 3} | ∅ |
| {1, 2} | {2, 3} | {2, 3} |
| {1, 3} | {1, 3} | {2} |
| {2, 3} | {1, 2, 3} | {3} |
| {1, 2, 3} | {1, 2, 3} | {2, 3} |

O novo estado inicial é $q_0' = E(\{1\}) = \{1, 3\}$, e os estados finais são todos os que contêm o estado final original: $F' = \{\{1\}, \{1,2\}, \{1,3\}, \{1,2,3\}\}$.

??? note "Diagrama do AFD resultante (antes de eliminar estados)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2018.webp)

**3 — Eliminar estados desnecessários.** Primeiro, removem-se os estados **inalcançáveis** — aqueles que nunca aparecem como destino de nenhuma transição (nas colunas $a$ e $b$ de nenhum outro estado). Nesse exemplo, $\{1\}$ e $\{1,2\}$ nunca são alcançados e podem ser eliminados:

| δ' | a | b |
| --- | --- | --- |
| ∅ | ∅ | ∅ |
| {1} | ∅ | {2} |
| {2} | {2, 3} | {3} |
| {3} | {1, 3} | ∅ |
| {1, 2} | {2, 3} | {2, 3} |
| {1, 3} | {1, 3} | {2} |
| {2, 3} | {1, 2, 3} | {3} |
| {1, 2, 3} | {1, 2, 3} | {2, 3} |

Depois, removem-se estados que **não têm saídas úteis e não são finais** — por exemplo, um estado não final cujas únicas transições apontam para ele mesmo, formando um loop isolado (no exemplo, o estado $\emptyset$, que só transiciona para si mesmo em $a$ e $b$, é mantido como "estado morto" explícito). O AFD final, já reduzido:

| δ' | a | b |
| --- | --- | --- |
| {1,3} | {1,3} | {2} |
| {2} | {2,3} | {3} |
| {3} | {1,3} | ∅ |
| {2,3} | {1,2,3} | {3} |
| {1,2,3} | {1,2,3} | {2,3} |
| ∅ | ∅ | ∅ |

com $q_0' = \{1,3\}$ e $F' = \{\{1,3\}, \{1,2,3\}\}$.

??? note "Diagrama de estados do AFD final"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2019.webp)

## Fecho sob as operações regulares (via não-determinismo)

Com o AFN em mãos, podemos provar de forma muito mais direta que a classe das linguagens regulares é fechada sob união, concatenação e estrela.

**União.** Dadas as linguagens regulares $A_1$ e $A_2$, tomamos os AFNs $N_1$ e $N_2$ que as reconhecem e os combinamos em um novo AFN $N$: um novo estado inicial ramifica, via setas $\varepsilon$, para os estados iniciais de $N_1$ e $N_2$ — a nova máquina "adivinha" não-deterministicamente qual das duas aceitaria a entrada.

*Prova.* Suponha que $N_1 = (Q_1, \Sigma, \delta_1, q_1, F_1)$ reconheça $A_1$, e que $N_2 = (Q_2, \Sigma, \delta_2, q_2, F_2)$ reconheça $A_2$. Construa $N = (Q, \Sigma, \delta, q_0, F)$ para reconhecer $A_1 \cup A_2$:

- $Q = \{q_0\} \cup Q_1 \cup Q_2$ — todos os estados de $N_1$ e $N_2$, mais um novo estado inicial.
- $F = F_1 \cup F_2$ — $N$ aceita se $N_1$ ou $N_2$ aceitaria.
- $\delta$ definida de modo que, para qualquer $q \in Q$ e $a \in \Sigma_\varepsilon$:

$$\delta(q,a) = \begin{cases} \delta_1(q,a) & q \in Q_1 \\ \delta_2(q,a) & q \in Q_2 \\ \{q_1, q_2\} & q = q_0 \text{ e } a = \varepsilon \\ \emptyset & q = q_0 \text{ e } a \neq \varepsilon. \end{cases}$$

??? note "Diagrama e prova formal (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2020.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2021.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2022.webp)

**Concatenação.** Tomamos $N_1$ e $N_2$ e os combinamos: o estado inicial de $N$ é o de $N_1$; os estados de aceitação de $N_1$ ganham setas $\varepsilon$ extras que ramificam não-deterministicamente para $N_2$ sempre que $N_1$ estiver em um estado de aceitação (sinalizando que encontrou um prefixo da entrada em $A_1$); os estados de aceitação de $N$ são apenas os de $N_2$.

*Prova.* Suponha que $N_1 = (Q_1, \Sigma, \delta_1, q_1, F_1)$ reconheça $A_1$, e que $N_2 = (Q_2, \Sigma, \delta_2, q_2, F_2)$ reconheça $A_2$. Construa $N = (Q, \Sigma, \delta, q_1, F_2)$ para reconhecer $A_1 \circ A_2$:

- $Q = Q_1 \cup Q_2$.
- O estado inicial é o mesmo de $N_1$.
- $F = F_2$.
- $\delta$ definida de modo que, para qualquer $q \in Q$ e $a \in \Sigma_\varepsilon$:

$$\delta(q,a) = \begin{cases} \delta_1(q,a) & q \in Q_1 \text{ e } q \notin F_1 \\ \delta_1(q,a) & q \in F_1 \text{ e } a \neq \varepsilon \\ \delta_1(q,a) \cup \{q_2\} & q \in F_1 \text{ e } a = \varepsilon \\ \delta_2(q,a) & q \in Q_2. \end{cases}$$

??? note "Diagrama e prova formal (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2023.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2024.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2025.webp)

**Estrela.** Tomamos $N_1$ para $A_1$ e o modificamos para reconhecer $A_1^*$: a máquina resultante aceita quando a entrada puder ser quebrada em várias partes e $N_1$ aceitar cada uma. Isso é obtido adicionando setas $\varepsilon$ dos estados de aceitação de volta ao estado inicial, para que a máquina possa "recomeçar" após aceitar uma parte.

Como $A_1^*$ sempre contém $\varepsilon$, é preciso também garantir que a máquina aceite a cadeia vazia — mas simplesmente tornar o estado inicial antigo também de aceitação adicionaria cadeias indesejadas. A solução correta é criar um **novo** estado inicial, que é também de aceitação, com uma seta $\varepsilon$ para o antigo estado inicial.

*Prova.* Suponha que $N_1 = (Q_1, \Sigma, \delta_1, q_1, F_1)$ reconheça $A_1$. Construa $N = (Q, \Sigma, \delta, q_0, F)$ para reconhecer $A_1^*$:

- $Q = \{q_0\} \cup Q_1$.
- $q_0$ é o novo estado inicial.
- $F = \{q_0\} \cup F_1$.
- $\delta$ definida de modo que, para qualquer $q \in Q$ e $a \in \Sigma_\varepsilon$:

$$\delta(q,a) = \begin{cases} \delta_1(q,a) & q \in Q_1 \text{ e } q \notin F_1 \\ \delta_1(q,a) & q \in F_1 \text{ e } a \neq \varepsilon \\ \delta_1(q,a) \cup \{q_1\} & q \in F_1 \text{ e } a = \varepsilon \\ \{q_1\} & q = q_0 \text{ e } a = \varepsilon \\ \emptyset & q = q_0 \text{ e } a \neq \varepsilon. \end{cases}$$

??? note "Diagrama e prova formal (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2026.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2027.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2028.webp)

## Expressões regulares

As operações regulares também servem para montar **expressões** que descrevem linguagens de forma compacta — as expressões regulares.

!!! example
    A expressão $(0 \cup 1)0^*$ descreve as cadeias que começam por $0$ ou $1$, seguidas de qualquer número de $0$'s. Aqui, $0 \cup 1$ é notação curta para $\{0\} \cup \{1\}$, $0^*$ para $\{0\}^*$, e $(0 \cup 1)0^*$ para $(0 \cup 1) \circ 0^*$.

    ??? note "Imagem de referência"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2029.webp)

Dado $\Sigma = \{0, 1\}$, $\Sigma^*$ denota a linguagem de todas as cadeias sobre $\Sigma$; $\Sigma^*1$ denota todas as cadeias que terminam em $1$; e $(0\Sigma^*) \cup (\Sigma^*1)$ descreve todas as cadeias que começam com $0$ ou terminam com $1$.

**Precedência de operadores**: estrela > concatenação > união, salvo uso de parênteses. Além disso, $R^+ \equiv RR^*$ ($R^*$ representa zero ou mais concatenações de $R$, enquanto $R^+$ exige pelo menos uma — e $R^* = R^+ \cup \varepsilon$), e $R^k$ equivale à concatenação de $k$ cópias de $R$.

**Definição formal.** Dizemos que $R$ é uma **expressão regular** se $R$ for:

1. $a$ para algum $a$ no alfabeto $\Sigma$,
2. $\varepsilon$,
3. $\emptyset$,
4. $(R_1 \cup R_2)$, onde $R_1$ e $R_2$ são expressões regulares,
5. $(R_1 \circ R_2)$, onde $R_1$ e $R_2$ são expressões regulares, ou
6. $(R_1^*)$, onde $R_1$ é uma expressão regular.

Nos itens 1 e 2, as expressões regulares $a$ e $\varepsilon$ representam as linguagens $\{a\}$ e $\{\varepsilon\}$, respectivamente. No item 3, a expressão regular $\emptyset$ representa a linguagem vazia. Nos itens 4, 5 e 6, as expressões representam as linguagens obtidas tomando-se a união ou concatenação das linguagens $R_1$ e $R_2$, ou a estrela da linguagem $R_1$, respectivamente.

??? note "Definição formal (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2030.webp)

Algumas identidades úteis, que não são tão óbvias quanto parecem: $R \cup \emptyset = R$ e $R \circ \varepsilon = R$, mas $R \cup \varepsilon$ **pode não ser** igual a $R$ (se $R = 0$, $L(R) = \{0\}$ mas $L(R \cup \varepsilon) = \{0, \varepsilon\}$), e $R \circ \emptyset$ **pode não ser** igual a $R$ (se $R = 0$, $L(R \circ \emptyset) = \emptyset \neq \{0\}$).

### Equivalência entre expressões regulares e autômatos finitos

**Teorema.** Uma linguagem é regular se, e somente se, alguma expressão regular a descreve.

A prova se divide em duas direções.

**(⇐) Se uma linguagem é descrita por uma expressão regular, então ela é regular.**

*Ideia.* Mostramos como converter qualquer expressão regular $R$ em um AFN que reconhece a mesma linguagem — e, como um AFN sempre reconhece uma linguagem regular, isso basta.

*Prova.* A conversão de $R$ para um AFN $N$ é feita por indução na estrutura de $R$, com seis casos:

1. **$R = a$** para algum $a \in \Sigma$. Então $L(R) = \{a\}$, e o AFN $N = (\{q_1, q_2\}, \Sigma, \delta, q_1, \{q_2\})$ reconhece $L(R)$, com $\delta(q_1, a) = \{q_2\}$ e $\delta(r, b) = \emptyset$ para $r \neq q_1$ ou $b \neq a$ — ou seja, uma única seta rotulada $a$ do estado inicial ao estado de aceitação.
2. **$R = \varepsilon$.** Então $L(R) = \{\varepsilon\}$, e o AFN $N = (\{q_1\}, \Sigma, \delta, q_1, \{q_1\})$ reconhece $L(R)$, onde $\delta(r, b) = \emptyset$ para quaisquer $r$ e $b$ — um único estado, ao mesmo tempo inicial e de aceitação, sem nenhuma transição.
3. **$R = \emptyset$.** Então $L(R) = \emptyset$, e o AFN $N = (\{q\}, \Sigma, \delta, q, \emptyset)$ reconhece $L(R)$, onde $\delta(r, b) = \emptyset$ para quaisquer $r$ e $b$ — um único estado inicial, sem nenhum estado de aceitação.

    ??? note "Diagramas dos casos base (fotos do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2031.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2032.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2033.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2034.webp)

4. $R = R_1 \cup R_2$ → usa-se a construção do fecho sob união.
5. $R = R_1 \circ R_2$ → usa-se a construção do fecho sob concatenação.
6. $R = R_1^*$ → usa-se a construção do fecho sob estrela.

!!! example "Convertendo $(ab \cup a)^*$ em AFN"
    O procedimento começa das subexpressões menores e vai compondo as maiores. Vale notar que o AFN resultante **nem sempre é o menor possível** — a construção é sistemática, não otimizada.

    ??? note "Construção passo a passo (foto do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2035.webp)

**(⇒) Se uma linguagem é regular, então ela é descrita por alguma expressão regular.**

*Ideia.* Como a linguagem é regular, ela é aceita por algum AFD; precisamos de um procedimento para converter AFDs em expressões regulares equivalentes. Para isso, introduzimos um novo tipo de autômato: o **autômato finito não-determinístico generalizado (AFNG)**.

Um AFNG é como um AFN, mas suas setas de transição podem ser rotuladas por **expressões regulares inteiras** (não apenas símbolos do alfabeto e $\varepsilon$), e ele lê blocos de símbolos de entrada de uma vez, não necessariamente um por um. Por conveniência, exige-se que todo AFNG tenha um formato especial:

- o estado inicial tem setas saindo para todos os outros estados, mas nenhuma seta chegando a ele;
- existe um único estado de aceitação, com setas chegando de todos os outros estados, mas nenhuma saindo dele (e ele é diferente do estado inicial);
- com exceção desses dois, toda seta entre quaisquer dois estados (inclusive de um estado para ele mesmo) existe e é rotulada por uma expressão da linguagem.

??? note "Exemplo de AFNG no formato especial"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2036.webp)

**Definição formal de AFNG.** Um **autômato finito não-determinístico generalizado** é uma 5-upla $(Q, \Sigma, \delta, q_{início}, q_{aceita})$, onde:

1. $Q$ é o conjunto finito de estados;
2. $\Sigma$ é o alfabeto de entrada;
3. $\delta: (Q - \{q_{aceita}\}) \times (Q - \{q_{início}\}) \rightarrow \mathcal{R}$ é a função de transição;
4. $q_{início}$ é o estado inicial; e
5. $q_{aceita}$ é o estado de aceitação.

??? note "Definição formal (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2037.webp)

Aqui $\mathcal{R}$ é a coleção de todas as expressões regulares sobre $\Sigma$. Um AFNG aceita $w \in \Sigma^*$ se $w = w_1 w_2 \ldots w_k$ com cada $w_i \in \Sigma^*$ e existe uma sequência de estados $q_0, q_1, \ldots, q_k$ tal que $q_0 = q_{início}$, $q_k = q_{aceita}$ e, para cada $i$, $w_i \in L(R_i)$ onde $R_i = \delta(q_{i-1}, q_i)$ é a expressão sobre a seta de $q_{i-1}$ a $q_i$.

*Prova do teorema.* Seja $M$ o AFD para $A$. Convertemos $M$ em um AFNG $G$ adicionando um novo estado inicial e um novo estado de aceitação, com as setas necessárias. Em seguida, usa-se o procedimento recursivo `CONVERT(G)`, que toma um AFNG e retorna uma expressão regular equivalente:

1. Seja $k$ o número de estados de $G$.
2. Se $k = 2$, $G$ consiste de um estado inicial, um de aceitação e uma única seta rotulada por uma expressão $R$ — retorna-se $R$.
3. Se $k > 2$: selecionamos qualquer $q_{rem} \in Q$ diferente de $q_{início}$ e de $q_{aceita}$, e seja $G'$ o AFNG $(Q', \Sigma, \delta', q_{início}, q_{aceita})$, onde $Q' = Q - \{q_{rem}\}$, e para qualquer $q_i \in Q' - \{q_{aceita}\}$ e qualquer $q_j \in Q' - \{q_{início}\}$ seja

$$\delta'(q_i, q_j) = (R_1)(R_2)^*(R_3) \cup (R_4),$$

para $R_1 = \delta(q_i, q_{rem})$, $R_2 = \delta(q_{rem}, q_{rem})$, $R_3 = \delta(q_{rem}, q_j)$ e $R_4 = \delta(q_i, q_j)$ — ou seja, escolhe-se um estado $q_{rem}$ diferente do inicial e do de aceitação para remover, redirecionando as setas que passavam por ele através de novas expressões regulares que capturam todos os caminhos que antes passavam por $q_{rem}$. Chama-se `CONVERT` recursivamente sobre o AFNG resultante $G'$ (com $k-1$ estados).

??? note "Definição formal da remoção de estado (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2038.webp)

**Correção do algoritmo**: prova-se por indução que `CONVERT(G)` é sempre equivalente a $G$.

- *Base* ($k=2$): com apenas uma seta do início ao fim, a expressão que a rotula descreve exatamente as cadeias que levam $G$ ao estado de aceitação.
- *Passo indutivo*: supondo o resultado válido para $k-1$ estados, mostra-se que $G$ e $G'$ (após remover $q_{rem}$) reconhecem a mesma linguagem.
    - Se $G$ aceita $w$ por um ramo que não passa por $q_{rem}$, então $G'$ também aceita $w$, pois cada nova expressão em $G'$ contém a antiga como parte de uma união.
    - Se o ramo passa por $q_{rem}$, a nova expressão entre os estados vizinhos a $q_{rem}$ foi construída exatamente para descrever as cadeias que levavam de um a outro *via* $q_{rem}$ — logo $G'$ também aceita $w$.
    - Reciprocamente, se $G'$ aceita $w$, cada seta de $G'$ descreve as cadeias que levam de um estado a outro em $G$ (direta ou indiretamente via $q_{rem}$), logo $G$ também aceita $w$.

Como a hipótese de indução garante que a chamada recursiva sobre $G'$ (com $k-1$ estados) retorna uma expressão equivalente a $G'$, e $G'$ é equivalente a $G$, o algoritmo e o teorema ficam provados.

!!! example "Exemplos de conversão AFD → expressão regular"
    **Exemplo 1.** Partindo de um AFD de 2 estados (estado 1 inicial, estado 2 de aceitação, com $\delta(1,a)=1$, $\delta(1,b)=2$, $\delta(2,a)=\delta(2,b)=2$), aplica-se `CONVERT` removendo estados um a um até sobrar só o inicial $s$ e o de aceitação $a$: a cada remoção, a expressão da seta remanescente incorpora o laço do estado removido. O resultado final é a expressão regular $a^*b(a \cup b)^*$.

    **Exemplo 2.** Partindo de um AFD de 3 estados (1 inicial, 3 aceitação, com transições $1\xrightarrow{a}2$, $1\xrightarrow{b}3$, $2\xrightarrow{a}3$, $2\xrightarrow{b}2$, $3\xrightarrow{a}2$, $3\xrightarrow{b}1$), o procedimento remove primeiro o estado 1, depois o estado 3, acumulando expressões cada vez mais complexas nas setas remanescentes entre $s$ e $a$ (passando por um estado intermediário rotulado 2/3), até restar uma única expressão:

    $$\big(a(aa\cup b)^*ab\cup b\big)\big((ba\cup a)(aa\cup b)^*ab\cup bb\big)^*\big((ba\cup a)(aa\cup b)^*\cup \varepsilon\big)\cup a(aa\cup b)^*$$

    ??? note "Construção passo a passo (fotos do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2039.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2040.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2041.webp)

## Linguagens não-regulares

Nem toda linguagem pode ser reconhecida por um autômato finito — essas são chamadas de **linguagens não-regulares**.

!!! example "A linguagem $B = \{0^n1^n \mid n \geq 0\}$ não é regular (intuição)"
    Se tentarmos encontrar um AFD que reconheça $B$, descobrimos que a máquina parece necessitar de lembrar quantos $0$'s foram vistos até então à medida que ela lê a entrada. Como o número de $0$'s não é limitado, a máquina teria de registrar um número ilimitado de possibilidades — mas ela não pode fazer isso com qualquer quantidade finita de estados.

    ??? note "Imagem de referência"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2042.webp)

### Lema do bombeamento

O lema do bombeamento afirma que toda linguagem regular tem uma propriedade especial; se conseguirmos mostrar que uma linguagem **não** tem essa propriedade, temos a garantia de que ela não é regular. A propriedade é que toda cadeia da linguagem com comprimento suficiente pode ser "bombeada": ela contém uma parte que pode ser repetida qualquer número de vezes, permanecendo sempre na linguagem.

**Definição formal.** Se $A$ é regular, existe um número $p$ (o **comprimento de bombeamento**) tal que toda cadeia $s \in A$ com $|s| \geq p$ pode ser dividida em três partes, $s = xyz$, satisfazendo:

1. para cada $i \geq 0$, $xy^iz \in A$ (onde $y^0 = \varepsilon$);
2. $|y| > 0$ (ou seja, $x$ e $z$ podem ser $\varepsilon$, mas $y \neq \varepsilon$);
3. $|xy| \leq p$ (as partes $x$ e $y$ juntas têm comprimento no máximo $p$ — condição técnica, mas útil nas provas).

*Ideia da prova.* Seja $M = (Q, \Sigma, \delta, q_1, F)$ o AFD que reconhece $A$; fazemos $p$ ser o número de estados de $M$.

*Prova.* Se $|s| < p$, o teorema vale por vacuidade. Suponha $|s| = n \geq p$, $s = s_1 s_2 \ldots s_n$, e seja $r_1, \ldots, r_{n+1}$ a sequência de estados por onde $M$ passa ao processar $s$ (com $r_{i+1} = \delta(r_i, s_i)$).

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2043.webp)

Essa sequência tem $n+1 \geq p+1$ elementos. Pelo **princípio da casa dos pombos**, entre os primeiros $p+1$ elementos, dois precisam repetir o mesmo estado — sejam $r_j$ e $r_l$ ($j < l \leq p+1$) essa repetição. Definimos $x = s_1 \ldots s_{j-1}$, $y = s_j \ldots s_{l-1}$ e $z = s_l \ldots s_n$.

Como $x$ leva $M$ de $r_1$ a $r_j$, $y$ leva de $r_j$ de volta a $r_j$ (um "laço"), e $z$ leva de $r_j$ a $r_{n+1} \in F$, $M$ aceita $xy^iz$ para qualquer $i \geq 0$ — satisfazendo a condição 1. Como $j \neq l$, $|y| > 0$ (condição 2); e como $l \leq p+1$, $|xy| \leq p$ (condição 3).

**Usando o lema para provar que uma linguagem não é regular:**

1. Suponha, por contradição, que a linguagem é regular.
2. Pelo lema, existe um comprimento de bombeamento $p$ tal que toda cadeia de comprimento $\geq p$ pode ser bombeada.
3. Exiba uma cadeia específica da linguagem, de comprimento $\geq p$, que **não pode** ser bombeada.
4. Mostre isso considerando *todas* as formas possíveis de dividir essa cadeia em $xyz$ e, para cada uma, encontrando um $i$ tal que $xy^iz$ não pertence à linguagem — isso frequentemente exige separar em vários casos.
5. A contradição mostra que a suposição inicial (regularidade) era falsa.

!!! example "Exemplos de aplicação do lema do bombeamento"
    **1. $B = \{0^n1^n \mid n \geq 0\}$ não é regular.** Prova por contradição: suponha $B$ regular, com comprimento de bombeamento $p$. Escolha $s = 0^p1^p \in B$. Pelo lema, $s = xyz$ com $|xy|\leq p$, $|y|>0$ e $xy^iz \in B$ para todo $i \geq 0$. Como $|xy| \leq p$, $y$ está inteiramente dentro do bloco de $0$'s. Três casos para o conteúdo de $y$:

    1. **$y$ contém só $0$'s.** Então $xy^2z$ tem mais $0$'s que $1$'s — não está em $B$. Contradição.
    2. **$y$ contém só $1$'s.** Análogo, por simetria — contradição.
    3. **$y$ contém $0$'s e $1$'s.** Como $|xy|\leq p$, isso só pode ocorrer na fronteira — $xy^2z$ teria $0$'s e $1$'s fora de ordem (um $1$ antes de um $0$), não pertencendo a $B$. Contradição.

    Em todos os casos, $xy^iz \notin B$ para algum $i$ — contradição. Logo $B$ não é regular. (Esse argumento se simplifica usando só a condição 3 do lema, eliminando diretamente os casos 2 e 3.)

    **2. $C = \{w \mid w$ tem número igual de $0$'s e $1$'s$\}$ não é regular.** Tentativa ingênua: tomar o mesmo $s=0^p1^p$ falha, pois escolhendo $x=z=\varepsilon$ e $y=0^p1^p$, a cadeia $xy^iz$ sempre tem número igual de $0$'s e $1$'s — parece que $s$ *pode* ser bombeada! A condição 3 salva a prova: como $|xy|\leq p$, $y$ só pode conter $0$'s, logo $xy^2z$ tem mais $0$'s que $1$'s e não está em $C$ — contradição.

    *(Cuidado: $s=(01)^p$ seria uma escolha ruim — essa cadeia pode de fato ser bombeada, com $x=\varepsilon$, $y=01$, $z=(01)^{p-1}$, mantendo sempre $xy^iz \in C$. Nem toda cadeia serve para a prova.)*

    Alternativamente: se $C$ fosse regular, $C \cap 0^*1^*$ também seria (interseção de regulares é regular), mas $C \cap 0^*1^* = B$, que já provamos não-regular — contradição.

    **3. $F = \{ww \mid w \in \{0,1\}^*\}$ não é regular.** Seja $s = 0^p10^p1 \in F$. Pela condição 3, $y$ contém apenas $0$'s (está nos primeiros $p$ símbolos), logo $xy^2z \notin F$ (o repeat quebra a simetria entre as duas metades) — contradição. (Escolher $s=0^p0^p$ seria ruim: é membro de $F$ mas pode ser bombeada sem violar nada.)

    **4. $D = \{1^{n^2} \mid n \geq 0\}$ não é regular** (linguagem unária, sobre quadrados perfeitos $0,1,4,9,16,25,36,49,\ldots$). Seja $s = 1^{p^2}$. Pela condição 3, $|xy|\leq p$, logo $|y|\leq p$; como $|xyz|=p^2$, temos $|xy^2z| \leq p^2+p$. Mas $p^2+p < (p+1)^2 = p^2+2p+1$, e pela condição 2, $y\neq\varepsilon$, logo $|xy^2z| > p^2$. Assim $|xy^2z|$ fica estritamente entre os quadrados perfeitos consecutivos $p^2$ e $(p+1)^2$ — não pode ser um quadrado perfeito, logo $xy^2z \notin D$. Contradição.

    **5. $E = \{0^i1^j \mid i > j\}$ não é regular** (é preciso "bombear para baixo"). Seja $s = 0^{p+1}1^p$. Pela condição 3, $y$ contém só $0$'s. Tentar $xy^2z$ (mais $0$'s) não dá contradição, pois ainda haveria mais $0$'s que $1$'s. A saída é bombear com $i=0$: $xy^0z = xz$ remove a cadeia $y$, diminuindo o número de $0$'s em $s$ — como $s$ tinha apenas um $0$ a mais que $1$'s, $xz$ não pode ter mais $0$'s que $1$'s, logo $xz \notin E$. Contradição.

    ??? note "Fotos do livro-texto com as provas completas"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2044.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2045.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2046.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2047.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2048.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2049.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2050.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2051.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2052.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2053.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2054.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2055.webp)
