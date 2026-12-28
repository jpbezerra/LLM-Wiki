# DECIDIBILIDADE

## Linguagens decidíveis

O foco agora são as linguagens relacionadas a autômatos e gramáticas — porque muitos problemas nesse domínio têm aplicações práticas diretas (compiladores, verificação, etc.), e porque, curiosamente, nem todo problema sobre autômatos e gramáticas é decidível.

### Problemas decidíveis sobre linguagens regulares

**O problema da aceitação.** Testar se um AFD específico $B$ aceita uma cadeia $w$ pode ser expresso como pertinência à linguagem:

$$A_{AFD} = \{\langle B, w \rangle \mid B \text{ é um AFD que aceita } w\}$$

!!! tip "Problemas computacionais como linguagens"
    Esse é um padrão geral: qualquer problema computacional pode ser formulado como testar pertinência em uma linguagem apropriada. Mostrar que a linguagem é decidível é o mesmo que mostrar que o problema computacional é decidível.

**Teorema.** $A_{AFD}$ é decidível.

*Ideia.* Basta apresentar uma MT $M$ que decide $A_{AFD}$:

> $M$ = "Sobre a entrada $\langle B, w \rangle$, onde $B$ é um AFD e $w$ uma cadeia: (1) Simule $B$ sobre a entrada $w$. (2) Se a simulação termina em um estado de aceitação, *aceite*. Se termina em um estado de não-aceitação, *rejeite*."

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20117.webp)

*Prova.* $M$ primeiro verifica se a entrada $\langle B, w \rangle$ representa corretamente um AFD $B$ (uma lista de seus 5 componentes $Q, \Sigma, \delta, q_0, F$) junto com uma cadeia $w$ — rejeitando caso contrário. Em seguida, $M$ simula $B$ diretamente, mantendo na própria fita o registro do estado atual de $B$ e de sua posição na entrada $w$ (inicialmente, estado $q_0$ e posição no símbolo mais à esquerda), atualizando ambos conforme $\delta$. Ao processar o último símbolo de $w$, $M$ aceita se $B$ estiver em estado de aceitação, e rejeita caso contrário.

O mesmo resultado vale para AFNs e para expressões regulares:

- $A_{AFN} = \{\langle B, w \rangle \mid B$ é um AFN que aceita $w\}$ é decidível — a MT $N$ converte o AFN recebido em um AFD equivalente e então chama $M$ (de $A_{AFD}$) como sub-rotina:

    > $N$ = "Sobre a entrada $\langle B, w \rangle$ onde $B$ é um AFN e $w$ uma cadeia: (1) Converta o AFN $B$ para um AFD equivalente $C$. (2) Rode a MT $M$ (do teorema de $A_{AFD}$) sobre a entrada $\langle C, w \rangle$. (3) Se $M$ aceita, *aceite*; caso contrário, *rejeite*."

- $A_{ExR} = \{\langle R, w \rangle \mid R$ é uma expressão regular que gera $w\}$ é decidível — a MT $P$ decide $A_{ExR}$:

    > $P$ = "Sobre a entrada $\langle R, w \rangle$ onde $R$ é uma expressão regular e $w$ é uma cadeia: (1) Converta a expressão regular $R$ para um AFN equivalente $A$. (2) Rode a MT $N$ sobre a entrada $\langle A, w \rangle$. (3) Se $N$ aceita, *aceite*; se $N$ rejeita, *rejeite*."

    ??? note "Imagens de referência (fotos do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20118.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20119.webp)

Essas três provas mostram que, para fins de decidibilidade, entregar à MT um AFD, um AFN ou uma expressão regular é equivalente — a máquina sempre pode converter de uma representação para outra.

**O problema da vacuidade.** Em vez de testar se um autômato aceita uma cadeia *específica*, podemos testar se ele aceita *alguma* cadeia:

$$V_{AFD} = \{\langle A \rangle \mid A \text{ é um AFD e } L(A) = \emptyset\}$$

**Teorema.** $V_{AFD}$ é decidível.

*Ideia.* Um AFD aceita alguma cadeia se, e somente se, é possível alcançar algum estado de aceitação a partir do estado inicial seguindo setas de transição. Isso é um problema de **alcançabilidade em grafo**, resolvido com um algoritmo de marcação:

> $T$ = "Sobre a entrada $\langle A \rangle$ onde $A$ é um AFD: (1) Marque o estado inicial de $A$. (2) Repita até que nenhum estado novo venha a ser marcado: (3) Marque qualquer estado que tenha uma transição chegando nele a partir de qualquer estado já marcado. (4) Se nenhum estado de aceitação estiver marcado, *aceite*; caso contrário, *rejeite*."

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20120.webp)

**O problema da equivalência.** Podemos também testar se dois AFDs reconhecem a mesma linguagem:

$$EQ_{AFD} = \{\langle A, B \rangle \mid A, B \text{ são AFDs e } L(A) = L(B)\}$$

**Teorema.** $EQ_{AFD}$ é decidível.

*Ideia.* Reduz-se ao problema da vacuidade: constrói-se um novo AFD $C$ que aceita exatamente as cadeias aceitas por $A$ ou por $B$, mas não por ambos — a **diferença simétrica** $L(A) \oplus L(B)$:

$$L(C) = \big(L(A) \cap \overline{L(B)}\big) \cup \big(\overline{L(A)} \cap L(B)\big).$$

Essa construção usa as operações de complementação, união e interseção sobre linguagens regulares (todas algoritmicamente realizáveis por MTs). $L(A) = L(B)$ se e somente se $L(C) = \emptyset$ — testável usando o teorema anterior. A MT $F$ decide $EQ_{AFD}$:

> $F$ = "Sobre a entrada $\langle A, B \rangle$, onde $A$ e $B$ são AFDs: (1) Construa o AFD $C$ conforme descrito. (2) Rode a MT $T$ (do teorema da vacuidade) sobre a entrada $\langle C \rangle$. (3) Se $T$ aceita, *aceite*. Se $T$ rejeita, *rejeite*."

??? note "Imagens de referência (fotos do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20121.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20122.webp)

### Problemas decidíveis sobre linguagens livres do contexto

Analogamente, podemos decidir se uma GLC gera uma cadeia específica e se a linguagem de uma GLC é vazia.

**Teorema.** $A_{GLC} = \{\langle G, w \rangle \mid G$ é uma GLC que gera $w\}$ é decidível.

*Ideia.* A abordagem naïve — enumerar todas as derivações de $G$ até achar uma para $w$ — **não funciona**: se $G$ não gera $w$, o algoritmo nunca pararia, pois há infinitas derivações possíveis. Isso dá apenas um *reconhecedor*, não um decisor. A solução é limitar a busca a uma quantidade **finita** de derivações: colocando $G$ na forma normal de Chomsky, qualquer derivação de uma cadeia $w$ de comprimento $n$ tem exatamente $2n-1$ passos — basta, então, verificar apenas as derivações com esse comprimento fixo.

*Prova.* A MT $S$ para $A_{GLC}$:

> $S$ = "Sobre a entrada $\langle G, w \rangle$, onde $G$ é uma GLC e $w$ uma cadeia: (1) Converta $G$ para uma gramática equivalente na forma normal de Chomsky. (2) Liste todas as derivações com $2n-1$ passos, onde $n$ é o comprimento de $w$, exceto se $n=0$ (nesse caso, liste as derivações com 1 passo). (3) Se alguma dessas derivações gera $w$, *aceite*; se não, *rejeite*."

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20123.webp)

!!! note "Relação com compiladores"
    Esse problema está diretamente relacionado ao de *compilar* (analisar sintaticamente) uma linguagem de programação. O algoritmo descrito é correto, mas extremamente ineficiente — nunca seria usado na prática; a questão da complexidade de tempo é revisitada mais adiante.

**Teorema.** $V_{GLC} = \{\langle G \rangle \mid G$ é uma GLC e $L(G) = \emptyset\}$ é decidível.

*Ideia.* Novamente, tentar usar a MT de $A_{GLC}$ testando todas as $w$ possíveis não funciona (infinitas cadeias). A solução é resolver um problema mais geral: para cada **variável** da gramática, determinar se ela é capaz de gerar *alguma* cadeia de terminais. O algoritmo marca, primeiro, todos os terminais; depois, repetidamente percorre as regras marcando qualquer variável cujo lado direito seja composto inteiramente de símbolos já marcados — até que nenhuma nova marcação seja possível. $L(G) = \emptyset$ se e somente se a variável inicial nunca for marcada.

*Prova.* A MT $R$ decide $V_{GLC}$:

> $R$ = "Sobre a entrada $\langle G \rangle$, onde $G$ é uma GLC: (1) Marque todos os símbolos terminais em $G$. (2) Repita até que nenhuma variável venha a ser marcada: (3) Marque qualquer variável $A$ onde $G$ tem uma regra $A \to U_1U_2\cdots U_k$ e cada símbolo $U_1,\ldots,U_k$ já tenha sido marcado. (4) Se a variável inicial não está marcada, *aceite*; caso contrário, *rejeite*."

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20124.webp)

**O problema da equivalência para GLCs.** Infelizmente, o padrão não se repete aqui:

$$EQ_{GLC} = \{\langle G, H \rangle \mid G, H \text{ são GLCs e } L(G) = L(H)\}$$

A classe das LLCs **não é fechada** sob complementação nem sob interseção — por isso a técnica usada para $EQ_{AFD}$ (reduzir à vacuidade de uma diferença simétrica) não se aplica aqui. De fato, **$EQ_{GLC}$ é indecidível**.

**Toda LLC é decidível.**

*Ideia.* Uma ideia tentadora — e ruim — seria converter diretamente o AP de $A$ em uma MT, simulando sua pilha com a fita (o que é tecnicamente fácil). O problema é que o AP pode ser não-determinístico, e alguns de seus ramos de computação podem rodar para sempre, lendo e escrevendo na pilha indefinidamente sem nunca decidir. A MT simuladora teria os mesmos ramos infinitos e, portanto, não seria um decisor. A prova correta, em vez disso, reutiliza a MT $S$ já projetada para decidir $A_{GLC}$.

*Prova.* Seja $A$ uma LLC gerada pela GLC $G$, e seja $S$ a MT que decide $A_{GLC}$ (do teorema anterior). A MT $M_G$ decide $A$:

> $M_G$ = "Sobre a entrada $w$: (1) Rode a MT $S$ sobre a entrada $\langle G, w \rangle$. (2) Se essa máquina aceita, *aceite*; se ela rejeita, *rejeite*."

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20125.webp)

A figura abaixo resume as relações de contenção entre as classes de linguagens vistas até aqui: regulares ⊂ livres de contexto ⊂ decidíveis ⊂ Turing-reconhecíveis ⊂ todas as linguagens.

??? note "Diagrama de Venn das classes de linguagens"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20126.webp)

## Problemas indecidíveis

### O problema da parada

O primeiro e mais famoso problema indecidível é determinar se uma MT aceita ou não uma dada entrada:

$$A_{MT} = \{\langle M, w \rangle \mid M \text{ é uma MT e } M \text{ aceita } w\}$$

**Teorema.** $A_{MT}$ é indecidível.

Antes da prova, vale observar que $A_{MT}$ **é** Turing-reconhecível — este teorema mostra, portanto, que **reconhecedores são estritamente mais poderosos que decisores**: exigir que uma MT pare em *toda* entrada restringe genuinamente o conjunto de linguagens alcançáveis.

A seguinte MT $U$ reconhece $A_{MT}$:

> $U$ = "Sobre a entrada $\langle M, w \rangle$, onde $M$ é uma MT e $w$ é uma cadeia:
>
> 1. Simule $M$ sobre a entrada $w$.
> 2. Se $M$ em algum momento entra em seu estado de aceitação, aceite; se $M$ em algum momento entra em seu estado de rejeição, rejeite."

$U$ é chamada de **MT universal**, pois é capaz de simular qualquer outra MT a partir de sua descrição. Mas $U$ entra em loop sobre $\langle M, w \rangle$ sempre que $M$ entra em loop sobre $w$ — e por isso $U$ **não decide** $A_{MT}$. Este é o célebre **Problema da Parada**.

### Diagonalização

A prova de que o problema da parada é indecidível usa a técnica de **diagonalização**, originalmente desenvolvida por Cantor para comparar tamanhos de conjuntos infinitos.

**Definição.** Suponha que tenhamos os conjuntos $A$ e $B$ e uma função $f$ de $A$ para $B$. Dizemos que $f$ é **um-para-um** se ela nunca mapeia dois elementos diferentes para um mesmo lugar — ou seja, $f(a)\neq f(b)$ sempre que $a\neq b$. Dizemos que $f$ é **sobrejetora** se ela atinge todo elemento de $B$ — ou seja, para todo $b\in B$ existe $a\in A$ tal que $f(a)=b$. Dizemos que $A$ e $B$ são de **mesmo tamanho** se existe uma função um-para-um e sobrejetora $f: A\to B$. Uma função que é tanto um-para-um quanto sobrejetora é chamada de **correspondência**: uma maneira de emparelhar os elementos de $A$ com os de $B$.

??? note "Definição formal (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20127.webp)

Um conjunto é **contável** se é finito, ou tem o mesmo tamanho que $\mathbb{N}$ (os naturais). A diagonalização mostra, por exemplo, que o conjunto dos naturais pares tem o mesmo tamanho que $\mathbb{N}$, e que o conjunto dos racionais também tem o mesmo tamanho que $\mathbb{N}$ — apesar da intuição de que "deveriam" ser maiores.

Porém, existem conjuntos **incontáveis** — grandes demais até para esse tipo de correspondência. O exemplo clássico é $\mathbb{R}$, o conjunto dos números reais.

**Teorema.** $\mathbb{R}$ é incontável.

*Prova.* Para mostrar que $\mathbb{R}$ é incontável, mostramos que não existe correspondência entre $\mathbb{N}$ e $\mathbb{R}$. A prova é por contradição: suponha que existisse uma correspondência $f$ entre $\mathbb{N}$ e $\mathbb{R}$. Encontraremos um $x\in\mathbb{R}$ que não é emparelhado com nada em $\mathbb{N}$ — contradição.

Construímos $x$ dígito a dígito, de modo que $x$ seja diferente de cada número real emparelhado com um elemento de $\mathbb{N}$. Suponha, por exemplo, que $f(1)=3{,}14159\ldots$, $f(2)=55{,}55555\ldots$, $f(3)=0{,}12345\ldots$, $f(4)=0{,}50000\ldots$, etc. Construímos $x\in(0,1)$ garantindo que $x\neq f(n)$ para todo $n$: o $n$-ésimo dígito fracionário de $x$ é escolhido diferente do $n$-ésimo dígito fracionário de $f(n)$ (evitando sempre os dígitos $0$ e $9$, para não cair no caso de duas representações decimais distintas do mesmo número, como $0{,}1999\ldots = 0{,}2000\ldots$). No exemplo: o $1$º dígito de $f(1)$ é $1$, logo o $1$º dígito de $x$ é $4$ (diferente); o $2$º dígito de $f(2)$ é $5$, logo o $2$º de $x$ é $6$; o $3$º dígito de $f(3)$ é $3$, logo o $3$º de $x$ é $4$ — e assim por diante ao longo da diagonal da tabela, obtendo $x = 0{,}4641\ldots$

Como $x$ difere de $f(n)$ no $n$-ésimo dígito fracionário para todo $n$, $x\neq f(n)$ para nenhum $n$ — logo $f$ não é sobrejetora, contradizendo a suposição de que era uma correspondência. Portanto $\mathbb{R}$ é incontável. $\blacksquare$

??? note "Fotos do livro-texto com a prova completa"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20128.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20129.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20130.webp)

Essa prova tem uma aplicação crucial em teoria da computação: ela mostra que algumas linguagens não são decidíveis — e nem mesmo Turing-reconhecíveis — simplesmente porque existe uma quantidade **incontável** de linguagens, mas apenas uma quantidade **contável** de máquinas de Turing. Por puro argumento de cardinalidade, sobram linguagens sem nenhuma MT que as reconheça.

### Existem linguagens Turing-irreconhecíveis

Para formalizar esse argumento: o conjunto de todas as MTs é contável, porque toda MT tem uma codificação como cadeia $\langle M \rangle$, e o conjunto de todas as cadeias $\Sigma^*$ é contável para qualquer alfabeto $\Sigma$ (basta omitir as cadeias que não codificam MTs legítimas para obter uma lista enumerável de todas as MTs).

Já o conjunto de **todas as linguagens** sobre $\Sigma$ é incontável. Primeiro, mostra-se que o conjunto $B$ de todas as sequências binárias infinitas é incontável (por diagonalização, análoga à usada para $\mathbb{R}$). Depois, estabelece-se uma correspondência entre o conjunto $\mathcal{L}$ de todas as linguagens sobre $\Sigma$ e $B$: enumerando $\Sigma^* = \{s_1, s_2, \ldots\}$, cada linguagem $A \in \mathcal{L}$ corresponde a uma única sequência binária — sua **sequência característica** — cujo $i$-ésimo bit é $1$ se $s_i \in A$ e $0$ caso contrário.

!!! example
    Se $A$ fosse a linguagem de todas as cadeias começando com $0$ sobre o alfabeto $\{0,1\}$, sua sequência característica $\chi_A$ seria, enumerando $\Sigma^* = \{\varepsilon, 0, 1, 00, 01, 10, 11, 000, 001, \ldots\}$:

    $$\chi_A = 0\ 1\ 0\ 1\ 1\ 0\ 0\ 1\ 1\ \cdots$$

    (bit $1$ nas posições de $\Sigma^*$ que começam com $0$: $0, 00, 01, 000, 001,\ldots$; bit $0$ nas demais.)

    ??? note "Imagem de referência"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20131.webp)

A função $f: \mathcal{L} \rightarrow B$, onde $f(A)$ é a sequência característica de $A$, é injetora e sobrejetora — uma correspondência biunívoca. Como $B$ é incontável, $\mathcal{L}$ também é.

Como $\mathcal{L}$ (incontável) não pode ser colocado em correspondência com o conjunto de todas as MTs (contável), **conclui-se que existem linguagens que nenhuma MT reconhece**.

### O problema da parada é indecidível (prova completa)

**Teorema.** $A_{MT}$ é indecidível.

*Prova, por contradição.* Suponha que $A_{MT}$ seja decidível, e que $H$ seja um decisor para ela, de modo que

$$H(\langle M, w \rangle) = \begin{cases} \text{aceita} & \text{se } M \text{ aceita } w \\ \text{rejeita} & \text{se } M \text{ não aceita } w \end{cases}$$

Construímos uma nova MT $D$ que usa $H$ como sub-rotina: $D$ chama $H$ para determinar o que $M$ faria se sua entrada fosse sua **própria descrição**, $\langle M \rangle$ — e então $D$ faz exatamente o **oposto**:

> $D$ = "Sobre a entrada $\langle M \rangle$, onde $M$ é uma MT: (1) Rode $H$ sobre a entrada $\langle M, \langle M \rangle \rangle$. (2) Dê como saída o oposto do que $H$ dá como saída; ou seja, se $H$ aceita, *rejeite*, e se $H$ rejeita, *aceite*."

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20132.webp)

Assim, $D(\langle M \rangle) = \text{aceita}$ se $M$ **não** aceita $\langle M \rangle$, e $D(\langle M \rangle) = \text{rejeita}$ se $M$ aceita $\langle M \rangle$.

!!! tip "Uma analogia útil"
    O papel de $D$ aqui é parecido com o de um compilador: um programa capaz de processar (traduzir, ou neste caso, analisar o comportamento de) outros programas — e que, como qualquer compilador escrito na própria linguagem que compila, pode ser aplicado a si mesmo.

Rodando $D$ sobre sua própria descrição $\langle D \rangle$: $D(\langle D \rangle) = \text{aceita}$ se $D$ **não** aceita $\langle D \rangle$, e $D(\langle D \rangle) = \text{rejeita}$ se $D$ aceita $\langle D \rangle$. Ou seja: **qualquer que seja o resultado, $D$ é forçada a fazer exatamente o oposto do que fez** — uma contradição lógica direta. Logo, nem $D$ nem $H$ podem existir, e $A_{MT}$ é indecidível. $\blacksquare$

!!! example "Revisão visual da prova — onde está a diagonalização"
    Suponha que uma MT $H$ decida $A_{MT}$. Use $H$ para construir uma MT $D$ que, ao receber $\langle M \rangle$, aceita exatamente quando $M$ **não** aceita a entrada $\langle M \rangle$. Rode então $D$ sobre si própria. As máquinas se comportam assim, com a última linha sendo a contradição:

    - $H$ aceita $\langle M,w\rangle$ exatamente quando $M$ aceita $w$.
    - $D$ rejeita $\langle M\rangle$ exatamente quando $M$ aceita $\langle M\rangle$.
    - $D$ rejeita $\langle D\rangle$ exatamente quando $D$ aceita $\langle D\rangle$.

    A diagonalização fica explícita numa tabela de comportamento: liste todas as MTs nas linhas $M_1, M_2,\ldots$ e todas as suas descrições nas colunas $\langle M_1\rangle,\langle M_2\rangle,\ldots$; a entrada $(i,j)$ é *aceite* se $M_i$ aceita $\langle M_j\rangle$, e em branco se rejeita ou entra em loop. Rodar $H$ sobre essas entradas preenche cada célula com *aceite* ou *rejeite* (já que $H$ é decisor). Como $D$ também é uma MT, ela precisa ocorrer em algum lugar da lista $M_1, M_2,\ldots$ — e $D$ computa, para cada coluna, o **oposto** da diagonal (célula $(i,i)$). A contradição ocorre exatamente na célula $(D,\langle D\rangle)$: ela teria que ser o oposto de si mesma.

    ??? note "Fotos do livro-texto com as tabelas completas (Figuras 4.19–4.21)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20133.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20134.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20135.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20136.webp)

### Uma linguagem nem Turing-reconhecível

A linguagem $A_{MT}$ é indecidível, mas ainda é Turing-reconhecível. Existem linguagens que sequer têm essa propriedade mais fraca.

Dizemos que uma linguagem é **co-Turing-reconhecível** se é o complemento de uma linguagem Turing-reconhecível.

**Teorema.** Uma linguagem é decidível se, e somente se, ela é Turing-reconhecível **e** co-Turing-reconhecível (isto é, ela e seu complemento são ambas Turing-reconhecíveis).

*Prova.*

- **(⇒)** Se $A$ é decidível, então tanto $A$ quanto seu complemento $A^c$ são decidíveis (o complemento de uma linguagem decidível também é decidível), e toda linguagem decidível é Turing-reconhecível — logo, ambas são Turing-reconhecíveis.
- **(⇐)** Se $A$ e $A^c$ são ambas Turing-reconhecíveis, sejam $M_1$ e $M_2$ seus respectivos reconhecedores. Construímos $M$ que roda $M_1$ e $M_2$ **em paralelo** (em duas fitas, alternando um passo de cada):

    > $M$ = "Sobre a entrada $w$: (1) Rode ambas, $M_1$ e $M_2$, sobre a entrada $w$ em paralelo. (2) Se $M_1$ aceita, *aceite*; se $M_2$ aceita, *rejeite*."

    ??? note "Imagem de referência"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20137.webp)

    Toda cadeia $w$ está em $A$ ou em $A^c$, então uma das duas máquinas necessariamente aceita $w$ — portanto $M$ sempre para, aceitando exatamente as cadeias de $A$. $M$ é um decisor, e $A$ é decidível.

**Corolário.** $A_{MT}^c$ (o complemento de $A_{MT}$) não é Turing-reconhecível — pois, se fosse, $A_{MT}$ seria Turing-reconhecível *e* co-Turing-reconhecível, e portanto decidível, contradizendo o teorema anterior.
