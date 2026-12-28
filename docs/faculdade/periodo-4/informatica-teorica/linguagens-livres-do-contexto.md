# LINGUAGENS LIVRES DO CONTEXTO

## Gramáticas livres do contexto

As **gramáticas livres do contexto (GLC)** são um método mais poderoso para descrever linguagens do que os autômatos finitos, capaz de capturar estruturas recursivas — o que as torna úteis em uma enorme variedade de aplicações (por exemplo, a sintaxe de linguagens de programação).

Uma GLC consiste em uma coleção de **regras de substituição** (também chamadas **produções**). Cada regra é uma linha da gramática, formada por um **símbolo** e uma **cadeia**, separados por uma seta; a sequência de substituições que leva de um símbolo a uma cadeia final é chamada de **derivação**. O símbolo do lado esquerdo é chamado de **variável**; a cadeia do lado direito é composta por variáveis e por **terminais**. Convencionalmente, variáveis são letras maiúsculas, e terminais são análogos ao alfabeto de entrada (letras minúsculas, números ou símbolos especiais). Uma variável é designada como **variável inicial**, normalmente a do lado esquerdo da primeira regra.

!!! example "Gramática de exemplo"
    $$A \to 0A1 \mid B, \qquad B \to \#$$

    ??? note "Imagem de referência"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2056.webp)

Nesse exemplo, a gramática tem três regras, duas variáveis ($A$ e $B$, com $A$ sendo a inicial) e três terminais ($0$, $1$ e $\#$). Por convenção, abreviamos várias regras com a mesma variável à esquerda usando `|`: por exemplo, $A \to 0A1 \mid B$.

O conjunto de todas as cadeias geradas por essas derivações constitui a **linguagem da gramática**. Qualquer linguagem gerada por alguma GLC é chamada de **linguagem livre do contexto (LLC)**.

**Definição formal.** Uma GLC é uma 4-upla $(V, \Sigma, R, S)$, onde:

- $V$ é um conjunto finito de **variáveis**;
- $\Sigma$ é um conjunto finito, disjunto de $V$, de **terminais**;
- $R$ é um conjunto finito de **regras**, cada uma composta por uma variável e uma cadeia de variáveis e terminais;
- $S \in V$ é a **variável inicial**.

Se $u, v, w$ são cadeias de variáveis e terminais e $A \to w$ é uma regra, dizemos que $uAv$ *origina* $uwv$, escrito $uAv \Rightarrow uwv$. Dizemos que $u$ *deriva* $v$, escrito $u \Rightarrow^* v$, se $u = v$ ou se existe uma sequência $u \Rightarrow u_1 \Rightarrow \ldots \Rightarrow u_k \Rightarrow v$. A linguagem da gramática é $\{w \in \Sigma^* \mid S \Rightarrow^* w\}$.

## Projetando GLCs

GLCs são, em geral, mais difíceis de construir que autômatos finitos. Três técnicas ajudam:

**1. Dividir a gramática.** Muitas LLCs são a união de LLCs mais simples. Se a linguagem puder ser quebrada em partes, é mais fácil construir uma gramática para cada parte separadamente e depois combiná-las: juntam-se todas as regras e adiciona-se $S \to S_1 \mid \ldots \mid S_k$, onde cada $S_i$ é a variável inicial de uma das gramáticas individuais.

!!! example "Exemplo: $\{0^n1^n \mid n\geq0\} \cup \{1^n0^n \mid n\geq0\}$"
    Construa a gramática $S_1 \to 0S_11 \mid \varepsilon$ para $\{0^n1^n \mid n\geq0\}$ e a gramática $S_2 \to 1S_20 \mid \varepsilon$ para $\{1^n0^n \mid n\geq0\}$; depois adicione a regra $S \to S_1 \mid S_2$, obtendo a gramática combinada:

    $$S \to S_1 \mid S_2, \qquad S_1 \to 0S_11 \mid \varepsilon, \qquad S_2 \to 1S_20 \mid \varepsilon.$$

    ??? note "Imagem de referência"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2057.webp)

**2. Converter um AFD em GLC.** Se a linguagem já é conhecida como regular, é fácil construir uma GLC equivalente a partir de um AFD: cria-se uma variável $R_i$ para cada estado $q_i$ do AFD; adiciona-se a regra $R_i \to aR_j$ sempre que $\delta(q_i, a) = q_j$; adiciona-se $R_i \to \varepsilon$ sempre que $q_i$ for estado de aceitação; e $R_0$ (correspondente ao estado inicial) se torna a variável inicial da gramática.

**3. Lidar com subcadeias correlacionadas.** Certas LLCs têm cadeias com duas subcadeias "ligadas" — uma máquina precisaria memorizar quantidade ilimitada de informação sobre uma para verificar a correspondência com a outra.

!!! example
    A linguagem $\{0^n1^n \mid n \geq 0\}$: uma máquina de estados finitos não consegue memorizar "quantos 0's" viu, porque isso exigiria memória ilimitada. Já a gramática com a regra $R \to 0R1 \mid \varepsilon$ resolve isso naturalmente, pois cada passo da derivação garante que a parte dos $0$'s e a parte dos $1$'s crescem em sincronia.

Em linguagens mais complexas, certas estruturas podem aparecer recursivamente como parte de outras estruturas — ou de si mesmas (como expressões aritméticas com parênteses aninhados). Para capturar isso, basta colocar o símbolo da variável que gera a estrutura exatamente na posição onde ela pode recorrer.

!!! example "Recorrência de uma estrutura dentro de si mesma"
    A regra $S \to aSb \mid SS \mid \varepsilon$ permite que a estrutura gerada por $S$ apareça aninhada (via $aSb$) ou concatenada consigo mesma (via $SS$), capturando recursão tanto "dentro" quanto "ao lado".

    ??? note "Imagem de referência"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2058.webp)

## Ambiguidade

Às vezes, uma gramática pode gerar a mesma cadeia por caminhos diferentes. Quando isso ocorre, a cadeia tem **árvores sintáticas** diferentes — e, portanto, significados potencialmente diferentes, o que é indesejável em muitas aplicações (como compiladores). Dizemos que uma cadeia é **derivada ambiguamente** por uma gramática se ela admite mais de uma árvore sintática, e que a gramática é **ambígua** se gera ambiguamente alguma cadeia.

!!! example "Gramática ambígua para expressões aritméticas"
    A gramática $\langle\text{EXPR}\rangle \to \langle\text{EXPR}\rangle+\langle\text{EXPR}\rangle \mid \langle\text{EXPR}\rangle\times\langle\text{EXPR}\rangle \mid (\langle\text{EXPR}\rangle) \mid a$ é ambígua: a cadeia $a+a\times a$ tem duas árvores sintáticas diferentes, uma em que o $+$ é aplicado primeiro (agrupando como $(a+a)\times a$) e outra em que o $\times$ é aplicado primeiro (agrupando como $a+(a\times a)$) — refletindo as duas ordens possíveis de avaliação da expressão.

    ??? note "Árvores sintáticas (foto do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2059.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2060.webp)

!!! note "Derivações diferentes vs. árvores diferentes"
    Duas derivações podem diferir apenas na *ordem* em que substituem variáveis, sem diferir na estrutura. Para evitar essa confusão, definimos a **derivação mais à esquerda**: a cada passo, substitui-se a variável mais à esquerda que ainda resta. Com essa convenção, uma cadeia é ambígua sse tem duas ou mais derivações mais-à-esquerda diferentes.

Algumas gramáticas ambíguas têm uma gramática não ambígua equivalente (que gera a mesma linguagem); mas existem linguagens que só podem ser geradas por gramáticas ambíguas — chamadas **linguagens inerentemente ambíguas**.

## Forma normal de Chomsky

É uma forma simplificada e padronizada para GLCs, muito útil ao trabalhar algoritmicamente com elas.

**Definição formal.** Uma GLC está na **forma normal de Chomsky** se toda regra é da forma $A \to BC$ ou $A \to a$, onde $a$ é qualquer terminal e $A, B, C$ são variáveis quaisquer (com a restrição de que $B$ e $C$ não podem ser a variável inicial). Permite-se adicionalmente a regra $S \to \varepsilon$, onde $S$ é a inicial.

**Teorema.** Toda LLC é gerada por alguma GLC na forma normal de Chomsky.

*Ideia da prova.* A conversão de uma gramática qualquer $G$ para a forma normal de Chomsky passa por estágios: (1) adicionar uma nova variável inicial; (2) eliminar regras $\varepsilon$; (3) eliminar regras unitárias; (4) converter as regras remanescentes para o formato exigido.

*Prova.*

1. **Nova variável inicial.** Adiciona-se $S_0$ e a regra $S_0 \to S$ (sendo $S$ a inicial original), garantindo que a inicial nunca apareça do lado direito de uma regra.
2. **Eliminação das regras $\varepsilon$.** Remove-se uma regra $A \to \varepsilon$ (com $A$ não inicial); para cada ocorrência de $A$ do lado direito de outra regra, adiciona-se uma nova regra com essa ocorrência apagada. Por exemplo, $R \to uAvAw$ gera $R \to uvAw$, $R \to uAvw$ e $R \to uvw$. Se existir uma regra $R \to A$, adiciona-se $R \to \varepsilon$ (a menos que essa regra já tenha sido removida antes). Repete-se até eliminar todas as regras $\varepsilon$ que não envolvem a inicial.
3. **Eliminação das regras unitárias.** Remove-se uma regra unitária $A \to B$; sempre que existir $B \to u$, adiciona-se $A \to u$ (a menos que $A \to u$ já tenha sido removida como unitária). Repete-se até eliminar todas.
4. **Conversão das regras remanescentes.** Substitui-se cada regra $A \to u_1 u_2 \ldots u_k$ (com $k \geq 3$) por $A \to u_1 A_1$, $A_1 \to u_2 A_2$, …, $A_{k-2} \to u_{k-1}u_k$, introduzindo novas variáveis $A_i$; se algum $u_i$ for terminal, substitui-se por uma nova variável $U_i$ com a regra adicional $U_i \to u_i$.

!!! example "Exemplo completo de conversão da gramática $G_6$"
    **Gramática original $G_6$:**

    $$S \to ASA \mid aB, \qquad A \to B \mid S, \qquad B \to b \mid \varepsilon$$

    **1 — Nova variável inicial.** Adiciona-se $S_0 \to S$:

    $$S_0 \to S, \qquad S \to ASA \mid aB, \qquad A \to B \mid S, \qquad B \to b \mid \varepsilon$$

    **2 — Eliminar regras $\varepsilon$.** Remove-se $B \to \varepsilon$ (toda ocorrência de $B$ à direita gera uma nova regra sem ela: $S \to ASA \mid aB \mid a$) e, em seguida, $A \to \varepsilon$ (toda ocorrência de $A$ à direita gera uma nova regra sem ela: $S \to \ldots \mid SA \mid AS \mid S$):

    $$S_0 \to S, \qquad S \to ASA \mid aB \mid a \mid SA \mid AS \mid S, \qquad A \to B \mid S \mid \varepsilon, \qquad B \to b$$

    **3a — Eliminar regras unitárias $S \to S$ e $S_0 \to S$.** $S \to S$ é descartada por ser trivial; $S_0 \to S$ é substituída por $S_0 \to$ (todas as produções de $S$):

    $$S_0 \to ASA \mid aB \mid a \mid SA \mid AS, \qquad S \to ASA \mid aB \mid a \mid SA \mid AS, \qquad A \to B \mid S, \qquad B \to b$$

    **3b — Eliminar regras unitárias $A \to B$ e $A \to S$.** Substituídas pelas produções de $B$ e de $S$:

    $$S_0 \to ASA \mid aB \mid a \mid SA \mid AS, \qquad S \to ASA \mid aB \mid a \mid SA \mid AS, \qquad A \to b \mid ASA \mid aB \mid a \mid SA \mid AS, \qquad B \to b$$

    **4 — Converter as regras remanescentes para a forma $A \to BC$ ou $A \to a$.** Introduzindo a variável auxiliar $A_1 \to SA$ (para quebrar $ASA$ em $AA_1$) e a variável terminal $U \to a$ (para usar $a$ em posições que exigem variável), chega-se à gramática final em forma normal de Chomsky, equivalente a $G_6$:

    $$S_0 \to AA_1 \mid UB \mid a \mid SA \mid AS$$

    $$S \to AA_1 \mid UB \mid a \mid SA \mid AS$$

    $$A \to b \mid AA_1 \mid UB \mid a \mid SA \mid AS$$

    $$A_1 \to SA$$

    $$U \to a$$

    $$B \to b$$

    ??? note "Fotos do livro-texto com a conversão completa"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2061.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2062.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2063.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2064.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2065.webp)

## Autômato com pilha

Os **autômatos com pilha (AP)** são semelhantes aos AFNs, mas com um componente extra: uma **pilha**. A pilha oferece memória adicional, além da quantidade finita disponível no controle de estados, permitindo que o AP reconheça algumas linguagens não regulares. Autômatos com pilha são **equivalentes em poder** às GLCs.

| | Autômato finito | Autômato com pilha |
| --- | --- | --- |
| Diagrama esquemático | Controle de estado lendo a fita de entrada. | Controle de estado lendo a fita de entrada, com acesso adicional a uma pilha (memória auxiliar, acessada apenas pelo topo). |

Escrever um símbolo na pilha é chamado **empilhar**; removê-lo é **desempilhar**. Todo acesso à pilha ocorre apenas pelo topo (disciplina LIFO).

??? note "Diagramas esquemáticos (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2066.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2067.webp)

A memória ilimitada da pilha é o que torna os APs mais poderosos: um autômato finito é incapaz de reconhecer $\{0^n1^n \mid n \geq 0\}$ porque não pode armazenar números arbitrariamente grandes com memória finita. Um AP consegue, porque pode empilhar um símbolo para cada $0$ lido e desempilhar um para cada $1$ lido — se a pilha esvaziar exatamente quando a entrada terminar, ela é aceita.

APs podem ser **determinísticos** ou **não-determinísticos**, e — diferentemente dos autômatos finitos — essas duas variantes **não são equivalentes em poder**.

**Definição formal.** Um AP é uma 6-upla $(Q, \Sigma, \Gamma, \delta, q_0, F)$, onde $\Gamma$ é o **alfabeto de pilha** e

$$\delta: Q \times \Sigma_\varepsilon \times \Gamma_\varepsilon \rightarrow \mathcal{P}(Q \times \Gamma_\varepsilon)$$

O estado atual, o próximo símbolo da entrada e o símbolo no topo da pilha determinam o próximo movimento; o retorno especifica o próximo estado e o símbolo a empilhar (podendo ser $\varepsilon$ em qualquer uma dessas três posições, e o não-determinismo é incorporado da maneira usual).

Um AP aceita $w = w_1 \ldots w_m$ (cada $w_i \in \Sigma_\varepsilon$) se existem estados $r_0, \ldots, r_m \in Q$ e cadeias de pilha $s_0, \ldots, s_m \in \Gamma^*$ tais que:

1. $r_0 = q_0$ e $s_0 = \varepsilon$ (início no estado e pilha corretos);
2. para $i = 0, \ldots, m-1$, $(r_{i+1}, b) \in \delta(r_i, w_{i+1}, a)$ onde $s_i = at$ e $s_{i+1} = bt$ para algum $a, b \in \Gamma_\varepsilon$ e $t \in \Gamma^*$ (movimento consistente com a pilha);
3. $r_m \in F$.

!!! note
    $\Gamma^*$ (fecho de Kleene sobre o alfabeto de pilha) é o conjunto de todas as cadeias finitas formadas com símbolos de $\Gamma$, incluindo $\varepsilon$.

Nos diagramas de estado de um AP, uma transição anotada "$a, b \to c$" significa: lendo $a$ da entrada, pode-se substituir $b$ (topo da pilha) por $c$. Qualquer um dos três símbolos pode ser $\varepsilon$: se $a = \varepsilon$, a transição não consome entrada; se $b = \varepsilon$, não desempilha; se $c = \varepsilon$, não empilha.

!!! example "Exemplos de AP"
    **1. AP $M_1$ que reconhece $\{0^n1^n \mid n \geq 0\}$.** $M_1 = (Q, \Sigma, \Gamma, \delta, q_1, F)$, com $Q = \{q_1,q_2,q_3,q_4\}$, $\Sigma=\{0,1\}$, $\Gamma=\{0,\$\}$, $F=\{q_1,q_4\}$, e $\delta$ dada por:

    - $\delta(q_1, \varepsilon, \varepsilon) = \{(q_2, \$)\}$ — empilha o marcador de fundo de pilha.
    - $\delta(q_2, 0, \varepsilon) = \{(q_2, 0)\}$ — empilha um $0$ para cada $0$ lido.
    - $\delta(q_2, 1, 0) = \{(q_3, \varepsilon)\}$ — ao ler o primeiro $1$, começa a desempilhar.
    - $\delta(q_3, 1, 0) = \{(q_3, \varepsilon)\}$ — desempilha um $0$ para cada $1$ lido.
    - $\delta(q_3, \varepsilon, \$) = \{(q_4, \varepsilon)\}$ — aceita quando a pilha volta a conter só o marcador.

    (todas as demais entradas de $\delta$ são $\emptyset$).

    ??? note "Diagrama de estados e tabela de transição (fotos do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2068.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2069.webp)

    **2. AP para $\{a^ib^jc^k \mid i,j,k \geq 0 \text{ e } i=j \text{ ou } i=k\}$.** A ideia é ramificar não-deterministicamente logo no início ($q_2$) entre duas sub-rotinas: uma que compara o número de $a$'s com o de $b$'s (via $q_3$, empilhando um símbolo por $a$ e desempilhando um por $b$, aceitando ao fim dos $c$'s em $q_4$) e outra que compara o número de $a$'s com o de $c$'s (via $q_5, q_6$, ignorando os $b$'s e aceitando em $q_7$).

    ??? note "Diagrama de estados (foto do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2070.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2071.webp)

## Equivalência entre APs e GLCs

**Teorema.** Uma linguagem é LLC se, e somente se, algum autômato com pilha a reconhece.

**(⇒) Se $A$ é LLC, algum AP a reconhece.**

*Ideia.* Seja $G$ a GLC que gera $A$. Projetamos um AP $P$ que *simula* $G$: $P$ aceita $w$ exatamente quando existe uma derivação de $G$ para $w$. A dificuldade é descobrir *quais* derivações tentar — mas o não-determinismo do AP resolve isso, permitindo "adivinhar" a sequência correta de substituições. Além disso, $P$ não pode simplesmente guardar a cadeia intermediária inteira na pilha (precisaria localizar variáveis no meio dela, mas só acessa o topo); a solução é manter na pilha apenas a cadeia a partir da *primeira variável* restante, casando imediatamente qualquer terminal que vier antes dela com a entrada.

*Descrição informal de $P$*: empilha-se o marcador $\$$ e a variável inicial; depois, repete-se: se o topo é uma variável $A$, escolhe-se não-deterministicamente uma regra $A \to w$ e substitui-se $A$ por $w$; se o topo é um terminal $a$, lê-se o próximo símbolo da entrada e compara-se com $a$ (rejeitando o ramo se não casar); se o topo é $\$$, entra-se no estado de aceitação (aceitando se toda a entrada já foi lida).

*Prova formal (esboço técnico).* Para implementar "empilhar uma cadeia inteira $u = u_1 u_2 \ldots u_l$ de uma vez" usando apenas a primitiva "empilhar um símbolo por transição", introduzem-se estados intermediários encadeados: uma transição $\delta(q,a,s) \ni (r, u)$ é simulada passando por $l-1$ novos estados $q_1, \ldots, q_{l-1}$, empilhando um símbolo de $u$ por vez em **ordem reversa** (do último símbolo ao primeiro), de modo que ao final a pilha contenha $u$ na ordem correta com $u_1$ no topo:

$$\delta(q,a,s) \text{ deve conter } (q_1, u_l), \quad \delta(q_1,\varepsilon,\varepsilon) = \{(q_2, u_{l-1})\}, \quad \delta(q_2,\varepsilon,\varepsilon) = \{(q_3, u_{l-2})\}, \quad \ldots, \quad \delta(q_{l-1},\varepsilon,\varepsilon) = \{(r, u_1)\}.$$

Em diagrama: uma seta $q \xrightarrow{a,s\to xyz} r$ vira uma cadeia $q \xrightarrow{a,s\to z} q_1 \xrightarrow{\varepsilon,\varepsilon\to y} q_2 \xrightarrow{\varepsilon,\varepsilon\to x} r$ (empilhando $z$, depois $y$, depois $x$, para que $x$ fique no topo).

??? note "Diagramas da construção (fotos do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2072.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2073.webp)

Os estados de $P$ são $Q = \{q_{início}, q_{laço}, q_{aceita}\} \cup E$ (onde $E$ dá suporte à abreviação de empilhar cadeias). As transições principais: $\delta(q_{início}, \varepsilon, \varepsilon) = \{(q_{laço}, S\$)\}$ inicializa a pilha; $\delta(q_{laço}, \varepsilon, A) = \{(q_{laço}, w) \mid A \to w \in R\}$ expande variáveis; $\delta(q_{laço}, a, a) = \{(q_{laço}, \varepsilon)\}$ casa terminais; $\delta(q_{laço}, \varepsilon, \$) = \{(q_{aceita}, \varepsilon)\}$ aceita ao esvaziar a pilha.

??? note "Diagrama geral de $P$"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2074.webp)

!!! example "Convertendo a GLC $S \to aTb \mid b$, $T \to Ta \mid \varepsilon$ em um AP"
    Usando o procedimento acima, constrói-se o AP $P_1$: a partir de $q_{início}$, empilha-se $\$$ e depois a variável inicial $S$; em $q_{laço}$, cada variável no topo da pilha é substituída (não-deterministicamente) pelo lado direito de uma de suas regras ($S \to b$ ou $T \to a$, expandindo $T$ novamente sempre que necessário), e cada terminal no topo é casado contra a entrada; ao expor $\$$, aceita-se.

    ??? note "Diagrama de transição completo (foto do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2075.webp)

**(⇐) Se algum AP reconhece uma linguagem, ela é LLC.**

*Ideia.* Dado um AP $P$, construímos uma GLC $G$ que gera exatamente as cadeias que $P$ aceita. Para cada par de estados $p, q$ de $P$, a gramática terá uma variável $A_{pq}$ que gera todas as cadeias capazes de levar $P$ de $p$ (com pilha vazia) a $q$ (com pilha vazia novamente). Antes, modifica-se $P$ para ter um único estado de aceitação, esvaziar a pilha antes de aceitar, e fazer com que cada transição empilhe **ou** desempilhe um símbolo, nunca os dois (uma transição que fizesse ambos é quebrada em duas via um novo estado; uma que não fizesse nenhum dos dois ganha um par empilha/desempilha de um símbolo arbitrário).

*Prova.* Seja $P = (Q, \Sigma, \Gamma, \delta, q_0, \{q_{aceita}\})$. As variáveis de $G$ são $\{A_{pq} \mid p, q \in Q\}$, e a inicial é $A_{q_0, q_{aceita}}$. As regras de $G$ são construídas assim:

- Para cada $p,q,r,s \in Q$, $t \in \Gamma$ e $a,b \in \Sigma_\varepsilon$, se $\delta(p,a,\varepsilon)$ contém $(r,t)$ e $\delta(s,b,t)$ contém $(q,\varepsilon)$, ponha a regra $A_{pq} \to aA_{rs}b$ em $G$.
- Para cada $p,q,r \in Q$, ponha a regra $A_{pq} \to A_{pr}A_{rq}$ em $G$.
- Finalmente, para cada $p \in Q$, ponha a regra $A_{pp} \to \varepsilon$ em $G$.

??? note "Regras de construção (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2076.webp)

Prova-se que $A_{pq}$ gera $x$ se e somente se $x$ leva $P$ de $p$ (pilha vazia) a $q$ (pilha vazia), por indução dupla (no número de passos da derivação, e no número de passos da computação):

- **($A_{pq} \Rightarrow^* x \implies$ computação de $P$)**, por indução no comprimento da derivação:
    - *Base* (1 passo): só pode usar uma regra sem variáveis à direita, isto é, $A_{pp} \to \varepsilon$ — e, de fato, $\varepsilon$ leva $P$ de $p$ a $p$ trivialmente.
    - *Passo indutivo*: o primeiro passo de uma derivação de $k+1$ passos é $A_{pq} \Rightarrow aA_{rs}b$ ou $A_{pq} \Rightarrow A_{pr}A_{rq}$, tratados separadamente:
        - **Caso $A_{pq} \Rightarrow aA_{rs}b$.** Seja $y$ a parte de $x$ que $A_{rs}$ gera, de forma que $x=ayb$. Como $A_{rs} \stackrel{*}{\Rightarrow} y$ em $k$ passos, a hipótese de indução diz que $P$ pode ir de $r$ com pilha vazia para $s$ com pilha vazia. Como $A_{pq}\to aA_{rs}b$ é regra de $G$, $\delta(p,a,\varepsilon)$ contém $(r,t)$ e $\delta(s,b,t)$ contém $(q,\varepsilon)$ para algum símbolo $t$: lendo $a$, $P$ vai de $p$ a $r$ empilhando $t$; depois $y$ o leva de $r$ a $s$ deixando $t$ intacto na pilha; depois, lendo $b$, vai a $q$ desempilhando $t$. Logo $x$ leva $P$ de $p$ a $q$, ambos com pilha vazia.
        - **Caso $A_{pq} \Rightarrow A_{pr}A_{rq}$.** Sejam $y,z$ as partes de $x$ geradas por $A_{pr}$ e $A_{rq}$, com $x=yz$. Pela hipótese de indução, $y$ leva $P$ de $p$ a $r$ e $z$ leva de $r$ a $q$, ambos com pilha vazia no início e no fim. Logo $x$ leva $P$ de $p$ a $q$ com pilha vazia — completando a indução.
- **(computação de $P$ $\implies A_{pq} \Rightarrow^* x$)**, por indução no comprimento da computação:
    - *Base* (0 passos): a computação começa e termina no mesmo estado $p$ com $x = \varepsilon$, e $G$ tem exatamente a regra $A_{pp} \to \varepsilon$.
    - *Passo indutivo*: distinguindo se a pilha fica vazia só no início/fim, ou também em algum ponto intermediário:
        - **Caso 1: a pilha só fica vazia no início e no fim.** O símbolo empilhado no primeiro movimento (chame-o $t$) deve ser o mesmo desempilhado no último. Sejam $a,b$ as entradas lidas no primeiro e último movimentos, e $r,s$ os estados logo após o primeiro e logo antes do último. Então $\delta(p,a,\varepsilon)$ contém $(r,t)$ e $\delta(s,b,t)$ contém $(q,\varepsilon)$, logo $A_{pq}\to aA_{rs}b$ está em $G$. Seja $y$ a parte de $x$ sem $a$ e $b$ ($x=ayb$); $y$ leva $P$ de $r$ a $s$ com pilha vazia (sem tocar $t$), em $k-1$ passos — pela hipótese de indução, $A_{rs}\stackrel{*}{\Rightarrow}y$, logo $A_{pq}\stackrel{*}{\Rightarrow}x$.
        - **Caso 2: a pilha fica vazia também em algum ponto intermediário $r$.** As partes de $p$ a $r$ e de $r$ a $q$ têm, cada uma, no máximo $k$ passos; sejam $y,z$ as entradas lidas em cada parte. Pela hipótese de indução, $A_{pr}\stackrel{*}{\Rightarrow}y$ e $A_{rq}\stackrel{*}{\Rightarrow}z$; como $A_{pq}\to A_{pr}A_{rq}$ está em $G$, $A_{pq}\stackrel{*}{\Rightarrow}x$ — completando a prova.

    ??? note "Fotos do livro-texto com a prova completa"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2077.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2078.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2079.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2080.webp)

Esse teorema também estabelece uma relação direta entre linguagens regulares e LLCs: como todo autômato finito é, trivialmente, um AP que ignora sua pilha, **toda linguagem regular é também uma LLC**.

## Linguagens não livres do contexto

Assim como existe um lema do bombeamento para linguagens regulares, existe uma versão análoga (porém mais complexa) para LLCs, que permite provar que certas linguagens não são livres do contexto. A diferença é que, agora, a cadeia é dividida em **cinco** partes, das quais a segunda e a quarta podem ser "bombeadas" juntas.

**Lema do bombeamento para LLCs.** Se $A$ é LLC, existe um número $p$ tal que toda $s \in A$ com $|s| \geq p$ pode ser escrita como $s = uvxyz$ satisfazendo:

1. para cada $i \geq 0$, $uv^ixy^iz \in A$;
2. $|vy| > 0$ (ou seja, $v$ ou $y$ não é $\varepsilon$ — senão o teorema seria trivial);
3. $|vxy| \leq p$ (condição técnica útil nas provas).

*Ideia da prova.* Seja $G$ uma GLC para $A$. Toda cadeia suficientemente longa $s \in A$ tem uma árvore sintática cujo caminho mais longo, da raiz a uma folha, precisa conter, pelo princípio da casa dos pombos, alguma variável $R$ repetida. Essa repetição permite substituir a subárvore sob a ocorrência inferior de $R$ pela subárvore sob a ocorrência superior (e vice-versa), ainda produzindo uma árvore sintática válida — isso dá a divisão $s = uvxyz$ com $uv^ixy^iz \in A$ para todo $i \geq 0$.

??? note "Ilustração: troca de subárvores na variável repetida $R$"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2081.webp)

*Prova.* Seja $b$ o número máximo de símbolos do lado direito de qualquer regra de $G$. Nenhum nó de uma árvore sintática tem mais que $b$ filhos; logo, no máximo $b^h$ folhas estão a $h$ passos da raiz — se a árvore tem altura $h$, a cadeia gerada tem comprimento no máximo $b^h$ (e, reciprocamente, uma cadeia de comprimento $\geq b^h + 1$ exige árvore de altura $\geq h+1$).

Seja $|V|$ o número de variáveis de $G$ e $p = b^{|V|+1}$. Se $|s| \geq p$, sua árvore sintática (escolhida, entre possíveis empates, com o menor número de nós) tem altura $\geq |V|+1$, logo contém um caminho raiz-folha com pelo menos $|V|+2$ nós — e, como só há $|V|$ variáveis possíveis, alguma variável $R$ se repete entre as $|V|+1$ variáveis mais próximas da folha nesse caminho.

Dividindo $s = uvxyz$ conforme as duas ocorrências de $R$: a ocorrência superior gera $vxy$, a inferior gera apenas $x$. Substituir a subárvore menor pela maior (repetidamente) produz $uv^ixy^iz$ para qualquer $i \geq 1$; substituir a maior pela menor produz $uxz$ — estabelecendo a condição 1.

Para a condição 2 ($v, y \neq \varepsilon$ simultaneamente impossível): se ambos fossem $\varepsilon$, a árvore obtida substituindo a subárvore maior pela menor teria *menos* nós que a árvore escolhida para $s$ e ainda geraria $s$ — contradizendo a escolha da árvore com o menor número de nós.

Para a condição 3: como as duas ocorrências de $R$ foram escolhidas entre as $|V|+1$ variáveis mais próximas da folha no caminho mais longo, a subárvore onde $R$ gera $vxy$ tem altura no máximo $|V|+1$, logo gera uma cadeia de comprimento no máximo $b^{|V|+1} = p$.

!!! example "Exemplos"
    **1. $B = \{a^nb^nc^n \mid n \geq 0\}$ não é LLC.** Suponha $B$ LLC, com comprimento de bombeamento $p$; escolha $s = a^pb^pc^p \in B$. Pela condição 2, $v$ ou $y$ é não-vazia. Dois casos sobre o conteúdo de $v$ e $y$:

    1. **$v$ e $y$ contêm, cada uma, só um tipo de símbolo** (nenhuma mistura $a$-$b$ ou $b$-$c$). Então $uv^2xy^2z$ não mantém a mesma quantidade dos três símbolos — não pertence a $B$. Contradição (viola a condição 1).
    2. **$v$ ou $y$ contém mais de um tipo de símbolo.** Então $uv^2xy^2z$ pode até ter quantidades iguais dos três símbolos, mas fora de ordem — também não pertence a $B$. Contradição.

    Um dos casos sempre ocorre, logo $B$ não é LLC.

    **2. $C = \{a^ib^jc^k \mid 0 \leq i \leq j \leq k\}$ não é LLC** (mais delicado, pois $C$ tolera quantidades desiguais, desde que não-decrescentes). Seja $s = a^pb^pc^p$; pela condição 3, é preciso "bombear para baixo" e para cima. Nos mesmos dois casos do Exemplo 1:

    1. **$v,y$ contêm só um tipo de símbolo, e falta algum dos três símbolos em $v$ e $y$** (pois, se contivessem os três tipos juntos, cairíamos no caso 2 abaixo). Subdividindo por qual símbolo falta:
        - **Falta $a$.** Bombeando para baixo, $uv^0xy^0z = uxz$ tem o mesmo número de $a$'s que $s$, mas menos $b$'s ou menos $c$'s — não está em $C$. Contradição.
        - **Falta $b$.** Então $a$'s ou $c$'s aparecem em $v$ ou $y$ (não podem ambas ser vazias). Se $a$'s aparecem, $uv^2xy^2z$ tem mais $a$'s que $b$'s — fora de $C$. Se $c$'s aparecem, $uv^0xy^0z$ tem mais $b$'s que $c$'s — fora de $C$. De qualquer forma, contradição.
        - **Falta $c$.** Então $uv^2xy^2z$ tem mais $a$'s ou mais $b$'s que $c$'s — fora de $C$. Contradição.
    2. **$v$ ou $y$ contém mais de um tipo de símbolo.** Então $uv^2xy^2z$ não terá os símbolos na ordem correta — fora de $C$. Contradição.

    Assim, $s$ não pode ser bombeada em nenhum caso, e $C$ não é LLC.

    **3. $D = \{ww \mid w \in \{0,1\}^*\}$ não é LLC.** Escolher $s$ exige cuidado: a candidata ingênua $s = 0^p10^p1$ *pode* ser bombeada (dividindo como $u=0^{p-1}\ldots$, $v=0$, $x=1$, $y=0$, $z=\ldots 0^{p-1}1$, por exemplo), então não serve. A candidata que funciona é $s = 0^p1^p0^p1^p$. Pela condição 3, $|vxy|\leq p$, logo a subcadeia $vxy$ não pode se espalhar por mais da metade de $s$:

    - Se $vxy$ ocorre inteiramente na primeira metade, bombear para cima até $uv^2xy^2z$ desloca um $1$ para a primeira posição da segunda metade — a cadeia deixa de ter a forma $ww$.
    - Se $vxy$ ocorre inteiramente na segunda metade, bombear para cima desloca um $0$ para a última posição da primeira metade — também deixa de ser $ww$.
    - Se $vxy$ cruza o meio de $s$, bombear para baixo até $uxz$ produz uma cadeia da forma $0^p1^i0^j1^p$ com $i,j \neq p$ — que não é da forma $ww$.

    Em todos os casos, $s$ não pode ser bombeada — contradição. Logo $D$ não é LLC.

    ??? note "Fotos do livro-texto com as provas completas"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2082.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2083.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2084.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2085.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2086.webp)
