# REDUTIBILIDADE

A **redutibilidade** é o principal método para provar que problemas são computacionalmente insolúveis. Uma **redução** é uma forma de converter um problema em outro, de modo que uma solução para o segundo possa ser usada para resolver o primeiro. A redutibilidade sempre envolve dois problemas, $A$ e $B$: se $A$ se reduz a $B$, então uma solução para $B$ nos dá uma solução para $A$ — mas a redutibilidade, por si só, nada diz sobre a solubilidade de $A$ ou $B$ *isoladamente*, apenas sobre a solubilidade de $A$ *na presença* de uma solução para $B$.

Essa ideia tem papel central tanto na classificação de problemas por decidibilidade quanto, mais adiante, em teoria da complexidade.

## Problemas indecidíveis sobre máquinas de Turing

**O problema da parada "geral" (PARA).** Sabendo que $A_{MT}$ é indecidível, consideremos o problema relacionado de determinar se uma MT *para* (aceitando **ou** rejeitando) sobre uma entrada dada:

$$PARA_{MT} = \{\langle M, w \rangle \mid M \text{ é uma MT e } M \text{ para sobre } w\}$$

**Teorema.** $PARA_{MT}$ é indecidível.

*Ideia.* Por contradição: supondo que $PARA_{MT}$ fosse decidível, mostramos que $A_{MT}$ também seria — contradizendo o que já sabemos. A estratégia é **reduzir $A_{MT}$ a $PARA_{MT}$**.

Imagine ser você mesmo a MT $S$ que precisa decidir $A_{MT}$, recebendo $\langle M, w\rangle$: tentar simular $M$ sobre $w$ diretamente não funciona, porque se $M$ entra em loop sobre $w$, você (um decisor) nunca pode entrar em loop. A saída é usar a suposição de que existe a MT $R$ que decide $PARA_{MT}$: com $R$ você primeiro testa se $M$ *para* sobre $w$; se $R$ diz que não para, rejeite direto (sem risco de loop); se $R$ diz que para, aí sim a simulação de $M$ sobre $w$ é segura, pois sabe-se de antemão que ela vai terminar.

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20138.webp)

*Prova.* Supondo que a MT $R$ decida $PARA_{MT}$, construímos $S$ para decidir $A_{MT}$:

> $S$ = "Sobre a entrada $\langle M, w \rangle$, uma codificação de uma MT $M$ e uma cadeia $w$: (1) Rode a MT $R$ sobre a entrada $\langle M, w \rangle$. (2) Se $R$ rejeita, *rejeite*. (3) Se $R$ aceita, simule $M$ sobre $w$ até que ela pare. (4) Se $M$ aceitou, *aceite*; se $M$ rejeitou, *rejeite*."

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20139.webp)

— claramente, se $R$ decide $PARA_{MT}$, então $S$ decide $A_{MT}$. Mas, como $A_{MT}$ é indecidível, $PARA_{MT}$ também deve ser.

**O problema da vacuidade para MTs.** Seja $V_{MT} = \{\langle M \rangle \mid M$ é uma MT e $L(M) = \emptyset\}$.

**Teorema.** $V_{MT}$ é indecidível.

*Ideia.* Novamente por contradição, reduzindo $A_{MT}$ a $V_{MT}$. Dado $R$ que decidiria $V_{MT}$, uma ideia ingênua seria rodar $R$ sobre $\langle M \rangle$ diretamente — mas isso só diria se $L(M)$ é vazia (ou seja, se $M$ aceita *alguma* cadeia), não se $M$ aceita a cadeia específica $w$. Em vez disso, modificamos $\langle M \rangle$ para obter uma máquina $M_1$ que rejeita todas as cadeias *exceto* $w$, mas que, sobre $w$, se comporta como a $M$ original. Assim, $L(M_1) \neq \emptyset$ se e somente se $M$ aceita $w$.

*Prova.* Constrói-se $M_1$:

> $M_1$ = "Sobre a entrada $x$: (1) Se $x \neq w$, *rejeite*. (2) Se $x = w$, rode $M$ sobre a entrada $w$ e *aceite* se $M$ aceita."

$M_1$ incorpora $w$ em sua própria descrição e, dada qualquer entrada $x$, primeiro verifica caractere por caractere se $x = w$ (rejeitando se não for) antes de simular $M$ sobre $w$. Juntando tudo:

> $S$ = "Sobre a entrada $\langle M, w \rangle$, uma codificação de uma MT $M$ e uma cadeia $w$: (1) Use a descrição de $M$ e $w$ para construir a MT $M_1$ descrita acima. (2) Rode $R$ sobre a entrada $\langle M_1 \rangle$. (3) Se $R$ aceita, *rejeite*; se $R$ rejeita, *aceite*."

??? note "Imagens de referência (fotos do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20140.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20141.webp)

— $S$ precisa computar a descrição de $M_1$ a partir das descrições de $M$ e $w$, o que é simples (basta adicionar a $M$ os novos estados que implementam o teste $x = w$). Se $R$ fosse um decisor para $V_{MT}$, $S$ seria um decisor para $A_{MT}$ — impossível. Logo, $V_{MT}$ é indecidível.

**O problema da regularidade.** Seja $REGULAR_{MT} = \{\langle M \rangle \mid M$ é uma MT e $L(M)$ é uma linguagem regular$\}$ — equivalente a perguntar se $M$ tem um autômato finito equivalente.

**Teorema.** $REGULAR_{MT}$ é indecidível.

*Ideia.* Reduz-se $A_{MT}$ a $REGULAR_{MT}$ (na direção oposta da anterior): supondo $R$ decide $REGULAR_{MT}$, construímos $S$ que decide $A_{MT}$ modificando $M$ e $w$ para obter uma nova máquina $M_2$ que reconhece uma linguagem **não regular** (como $\{0^n1^n \mid n \geq 0\}$) se $M$ *não* aceita $w$, e a linguagem regular $\Sigma^*$ se $M$ aceita $w$ — tornando a regularidade de $M_2$ equivalente a $M$ aceitar $w$.

*Prova.*

> $S$ = "Sobre a entrada $\langle M, w \rangle$, onde $M$ é uma MT e $w$ é uma cadeia: (1) Construa a seguinte MT $M_2$: $M_2$ = 'Sobre a entrada $x$: (1) Se $x$ tem a forma $0^n1^n$, *aceite*. (2) Se $x$ não tem essa forma, rode $M$ sobre a entrada $w$ e *aceite* se $M$ aceita $w$.' (2) Rode $R$ sobre a entrada $\langle M_2 \rangle$. (3) Se $R$ aceita, *aceite*; se $R$ rejeita, *rejeite*."

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20142.webp)

Se $R$ fosse decisor para $REGULAR_{MT}$, $S$ seria decisor para $A_{MT}$ — contradição.

**O problema da equivalência entre MTs.** Seja $EQ_{MT} = \{\langle M_1, M_2 \rangle \mid M_1, M_2$ são MTs e $L(M_1) = L(M_2)\}$.

**Teorema.** $EQ_{MT}$ é indecidível.

*Ideia.* Pode-se reduzir tanto a partir de $A_{MT}$ quanto a partir de $V_{MT}$ (usando $M_2$ como uma máquina fixa que nunca aceita nada, reduzindo o problema de equivalência ao de vacuidade). $V_{MT}$ é o problema de determinar se a linguagem de uma MT é vazia; $EQ_{MT}$, se as linguagens de duas MTs são iguais. Se uma das linguagens acontecer de ser $\emptyset$, o problema de determinar se a linguagem da outra máquina é vazia é exatamente o problema $V_{MT}$ — ou seja, $V_{MT}$ é, em certo sentido, um caso especial de $EQ_{MT}$ no qual uma das máquinas é fixada para reconhecer a linguagem vazia. Essa observação torna a redução fácil de fazer.

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20143.webp)

*Prova.* Supomos que a MT $R$ decide $EQ_{MT}$ e construímos a MT $S$ para decidir $V_{MT}$:

> $S$ = "Sobre a entrada $\langle M \rangle$, onde $M$ é uma MT: (1) Rode $R$ sobre a entrada $\langle M, M_1 \rangle$, onde $M_1$ é uma MT que rejeita todas as entradas. (2) Se $R$ aceita, *aceite*; se $R$ rejeita, *rejeite*."

Se $R$ decide $EQ_{MT}$, $S$ decide $V_{MT}$. Mas $V_{MT}$ é indecidível, portanto $EQ_{MT}$ também tem de ser.

??? note "Imagem de referência"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20144.webp)

## Redução via histórias de computação

Uma **história de computação de aceitação** para $M$ sobre $w$ é a sequência de configurações $C_1, \ldots, C_l$ tal que $C_1$ é a configuração inicial de $M$ sobre $w$, $C_l$ é uma configuração de aceitação, e cada $C_i$ origina legitimamente $C_{i+1}$ segundo as regras de $M$. Uma **história de rejeição** é definida de forma análoga, exceto que $C_l$ é de rejeição. Essa é uma técnica importante para reduzir $A_{MT}$ a certas linguagens — especialmente útil quando o problema a ser mostrado indecidível envolve testar a *existência* de algo.

Histórias de computação são sempre sequências **finitas**: se $M$ não para sobre $w$, nenhuma história (de aceitação ou rejeição) existe para esse par. Máquinas determinísticas têm no máximo uma história de computação sobre qualquer entrada dada; máquinas não-determinísticas podem ter várias, correspondendo aos diferentes ramos possíveis.

## Autômato linearmente limitado (ALL)

Um **autômato linearmente limitado** é uma variante restrita de MT em que a cabeça de leitura/escrita não pode se mover para fora da porção da fita que contém a entrada (se tentar, permanece onde está — como já ocorre na extremidade esquerda de uma MT comum). É, portanto, uma MT com uma quantidade de memória **limitada**: só pode resolver problemas cuja necessidade de memória caiba dentro do espaço ocupado pela entrada. Usar um alfabeto de fita maior que o de entrada permite aumentar a memória disponível por, no máximo, um fator constante — ou seja, para uma entrada de comprimento $n$, a memória disponível é **linear em $n$** (o controle de estado acessa apenas a porção da fita ocupada pela entrada, por exemplo `ababa`, sem poder avançar além dela).

Toda LLC pode ser decidida por um ALL. Além disso, se $M$ é um ALL com $q$ estados e $g$ símbolos no alfabeto de fita, existem **exatamente** $qng^n$ configurações distintas para uma fita de comprimento $n$ — um fato crucial, pois limita o espaço de busca a um tamanho finito e computável.

*Prova (da contagem $qng^n$).* Lembre-se de que uma configuração de $M$ é como uma fotografia instantânea no meio de sua computação, constituída do estado do controle, posição da cabeça e conteúdo da fita. Aqui, $M$ tem $q$ estados. O comprimento de sua fita é $n$, portanto a cabeça pode estar em uma das $n$ posições e $g^n$ cadeias possíveis de símbolos de fita aparecem sobre a fita. O produto dessas três quantidades é o número total de configurações diferentes de $M$ com uma fita de comprimento $n$.

**O problema da aceitação para ALLs.** Seja $A_{ALL} = \{\langle M, w \rangle \mid M$ é um ALL que aceita $w\}$.

**Teorema.** $A_{ALL}$ é decidível.

*Ideia da prova.* Para decidir se o ALL $M$ aceita a entrada $w$, simulamos $M$ sobre $w$. Durante a simulação, se $M$ pára e aceita ou rejeita, aceitamos ou rejeitamos em conformidade com $M$. A dificuldade ocorre se $M$ entra em *loop* sobre $w$ — precisamos ser capazes de detectar a entrada em *loop* de modo que possamos parar e rejeitar.

A ideia para detectar quando $M$ está em *loop* é que, à medida que $M$ computa sobre $w$, ela vai de configuração a configuração. Se $M$ em algum momento repetir uma configuração, ela irá repetir essa configuração continuamente e, consequentemente, estará em *loop*. Pelo fato de $M$ ser um ALL, a quantidade de fita disponível para ela é limitada. $M$ pode estar em apenas um número limitado de configurações sobre essa quantidade de fita ($qng^n$, pela contagem acima). Consequentemente, apenas uma quantidade limitada de tempo estará disponível para $M$ antes que ela vá entrar em alguma configuração na qual ela já tenha entrado previamente. É possível detectar que $M$ está em *loop* simulando $M$ pelo número de passos $qng^n$: se $M$ não tiver parado até então, ela tem que estar em *loop*.

*Prova.* O algoritmo que decide $A_{ALL}$ é como segue.

$L$ = "Sobre a entrada $\langle M, w \rangle$, onde $M$ é um ALL e $w$ é uma cadeia:

1. Simule $M$ sobre $w$ por $qng^n$ passos ou até que ela pare.
2. Se $M$ parou, *aceite* se ela aceitou e *rejeite* se ela rejeitou. Se ela não parou, *rejeite*."

Se $M$ sobre $w$ não parou dentro de $qng^n$ passos, ela tem de estar repetindo uma configuração (pela contagem acima) e, consequentemente, estar em *loop*. É por isso que o algoritmo rejeita nessa instância.

??? note "Fotos do livro-texto (diagrama do ALL, contagem de configurações e prova de $A_{ALL}$ decidível)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20145.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20146.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20147.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20148.webp)

**O problema da vacuidade para ALLs.** Seja $V_{ALL} = \{\langle M \rangle \mid M$ é um ALL e $L(M) = \emptyset\}$.

**Teorema.** $V_{ALL}$ é indecidível.

*Ideia da prova.* Essa prova é por redução a partir de $A_{MT}$. Mostramos que, se $V_{ALL}$ fosse decidível, $A_{MT}$ também seria. Suponha que $V_{ALL}$ seja decidível — como podemos usar essa suposição para decidir $A_{MT}$?

Para uma MT $M$ e uma entrada $w$, podemos determinar se $M$ aceita $w$ construindo um certo ALL $B$ e então testando se $L(B)$ é vazia. A linguagem que $B$ reconhece compreende todas as histórias de computação de aceitação para $M$ sobre $w$. Se $M$ aceita $w$, essa linguagem contém uma cadeia e, portanto, é não vazia. Se $M$ não aceita $w$, essa linguagem é vazia. Se pudermos determinar se a linguagem de $B$ é vazia, claramente podemos determinar se $M$ aceita $w$.

Construímos $B$ para aceitar sua entrada $x$ se $x$ for uma história de computação de aceitação para $M$ sobre $w$ — representada como uma única cadeia, com as configurações $C_1, C_2, \ldots, C_l$ separadas pelo símbolo `#`:

$$\#\underbrace{\phantom{xxx}}_{C_1}\#\underbrace{\phantom{xxx}}_{C_2}\#\underbrace{\phantom{xxx}}_{C_3}\#\cdots\#\underbrace{\phantom{xxx}}_{C_l}\#$$

O ALL $B$ funciona assim: ao receber $x$, espera-se que $B$ aceite se $x$ for uma computação de aceitação para $M$ sobre $w$. Primeiro, $B$ quebra $x$, conforme os delimitadores `#`, em cadeias $C_1, C_2, \ldots, C_l$. Então, $B$ determina se as $C_i$ satisfazem as três condições de uma história de computação de aceitação:

1. $C_1$ é a configuração inicial para $M$ sobre $w$ — a cadeia $q_0w_1w_2\cdots w_n$, que $B$ tem diretamente embutida.
2. Cada $C_{i+1}$ segue legitimamente de $C_i$ — $B$ verifica que $C_i$ e $C_{i+1}$ são idênticas, exceto pelas posições sob e adjacentes à cabeça em $C_i$, que devem ser atualizadas conforme a função de transição de $M$ (zigue-zagueando entre as posições correspondentes, marcando a posição corrente com pontos na fita).
3. $C_l$ é uma configuração de aceitação para $M$ — contém o estado $q_{aceita}$, que $B$ busca em $C_l$.

Se as três condições forem satisfeitas, $B$ aceita sua entrada. **Atenção:** o ALL $B$ *não* é construído para realmente rodá-lo sobre alguma entrada — uma confusão comum. Construímos $B$ apenas para alimentar sua descrição no suposto decisor para $V_{ALL}$. Uma vez que esse decisor retorne sua resposta, invertemos a resposta para obter a resposta de se $M$ aceita $w$. Por conseguinte, decidimos $A_{MT}$ — uma contradição.

*Prova.* Suponha que a MT $R$ decida $V_{ALL}$. Construa a MT $S$ que decide $A_{MT}$ da seguinte forma.

$S$ = "Sobre a entrada $\langle M, w \rangle$, onde $M$ é uma MT e $w$ uma cadeia:

1. Construa o ALL $B$ a partir de $M$ e $w$, conforme descrito na ideia da prova.
2. Rode $R$ sobre a entrada $\langle B \rangle$.
3. Se $R$ rejeita, *aceite*; se $R$ aceita, *rejeite*."

Se $R$ aceita $\langle B \rangle$, então $L(B) = \emptyset$. Por conseguinte, $M$ não tem nenhuma história de computação de aceitação sobre $w$ e $M$ não aceita $w$. Consequentemente, $S$ rejeita $\langle M, w \rangle$. Similarmente, se $R$ rejeita $\langle B \rangle$, a linguagem de $B$ é não vazia. A única cadeia que $B$ pode aceitar é uma história de computação de aceitação para $M$ sobre $w$. Portanto, $M$ deve aceitar $w$ — e $S$ aceita $\langle M, w \rangle$.

$$\begin{array}{c}\boxed{B}\\\downarrow\\\cdots\ \#\ x\ q_3\ a\ b\ \#\ x\ x\ q_5\ b\ \#\ \cdots\\\underbrace{\phantom{xxxxxxx}}_{C_i}\ \ \underbrace{\phantom{xxxxxxx}}_{C_{i+1}}\end{array}$$

**O problema de totalidade para GLCs.** Seja $TODAS_{GLC} = \{\langle G \rangle \mid G$ é uma GLC e $L(G) = \Sigma^*\}$.

**Teorema.** $TODAS_{GLC}$ é indecidível.

*Prova.* Essa prova é por contradição. Supomos que $TODAS_{GLC}$ seja decidível e usamos essa suposição para mostrar que $A_{MT}$ é decidível. Essa prova é similar à do teorema de $V_{ALL}$, mas com um pequeno truque adicional: ela também é uma redução a partir de $A_{MT}$ via histórias de computação, mas é preciso modificar um pouco a representação das histórias de computação por uma razão técnica.

Descrevemos como usar um procedimento de decisão para $TODAS_{GLC}$ para decidir $A_{MT}$. Para uma MT $M$ e uma entrada $w$, construímos uma GLC $G$ que gera **todas** as cadeias se e somente se $M$ **não** aceita $w$. Portanto, se $M$ de fato aceita $w$, $G$ *não* gera uma certa cadeia específica — adivinhe — a história de computação de aceitação para $M$ sobre $w$. Ou seja, $G$ é projetada para gerar todas as cadeias que *não* são histórias de computação de aceitação para $M$ sobre $w$.

Para fazer a GLC $G$ gerar todas as cadeias que falham em ser uma história de computação de aceitação para $M$ sobre $w$: uma história de computação de aceitação aparece como $\#C_1\#C_2\#\cdots\#C_l\#$, onde $C_i$ é a configuração de $M$ sobre o $i$-ésimo passo da computação sobre $w$. Então, $G$ gera todas as cadeias que:

1. **não** começam com $C_1$,
2. **não** terminam com uma configuração de aceitação, ou
3. onde alguma $C_i$ **não** origina apropriadamente $C_{i+1}$ sob as regras de $M$.

Se $M$ não aceita $w$, nenhuma história de computação de aceitação existe, portanto *todas* as cadeias falham de alguma maneira ou de outra — consequentemente, $G$ geraria todas as cadeias, como desejado.

Agora, à real construção de $G$: em vez de construir $G$ diretamente, construímos um AP $D$ (sabemos que é possível converter um AP em uma GLC equivalente, e é mais fácil projetar um AP que uma GLC diretamente). $D$ inicia não-deterministicamente ramificando para adivinhar qual das três condições precedentes verificar:

- Um ramo verifica se o início da cadeia de entrada é $C_1$ (aceita se **não** for).
- Outro ramo verifica se a cadeia de entrada termina com uma configuração contendo o estado de aceitação $q_{aceita}$ (aceita se **não** for o caso).
- O terceiro ramo deve aceitar se alguma $C_i$ **não** origina apropriadamente $C_{i+1}$: varre a entrada até decidir não-deterministicamente que chegou em $C_i$, empilha $C_i$ até o símbolo `#` final, e então desempilha para comparar com $C_{i+1}$ — elas devem casar, exceto pela posição da cabeça, onde a diferença é ditada pela função de transição de $M$. $D$ aceita se há descasamento ou atualização inapropriada.

**O truque da prova:** quando $D$ desempilha $C_i$, ela está na ordem reversa — inadequada para comparação direta com $C_{i+1}$. Para resolver, escrevemos a história de computação de aceitação de forma diferente: as configurações aparecem alternadamente, em ordem reversa — posições ímpares escritas na ordem normal, posições pares escritas de trás para frente:

$$\#\overrightarrow{C_1}\#\overleftarrow{C_2^R}\#\overrightarrow{C_3}\#\overleftarrow{C_4^R}\#\cdots\#\overrightarrow{C_l}\#$$

Nessa forma modificada, o AP é capaz de empilhar uma configuração de modo que, quando ela for desempilhada, a ordem está adequada para comparação com a próxima. Projetamos $D$ para aceitar qualquer cadeia que não seja uma história de computação de aceitação na forma modificada.

??? note "Fotos do livro-texto (provas completas de $V_{ALL}$ indecidível e $TODAS_{GLC}$ indecidível)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20149.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20150.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20151.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20152.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20153.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20154.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20155.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20156.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20157.webp)

## O problema da correspondência de Post (PCP)

O **PCP** pede para determinar se uma coleção de "dominós" com cadeias em cima e em baixo admite um **emparelhamento**: uma ordem em que, concatenando as cadeias de cima na ordem escolhida, obtemos exatamente a mesma cadeia que concatenando as de baixo na mesma ordem.

Por exemplo, a coleção de dominós

$$\left[\frac{a}{ab}\right]\left[\frac{b}{ca}\right]\left[\frac{ca}{a}\right]\left[\frac{a}{ab}\right]\left[\frac{abc}{c}\right]$$

admite o emparelhamento $1, 2, 4, 1, 5$ (repetições são permitidas), pois concatenando as cadeias de cima nessa ordem obtemos a mesma cadeia que concatenando as de baixo:

$$\begin{array}{c|c|c|c|c}a&b&ca&a&abc\\\hline a&b&ca&a&abc\end{array} \implies \texttt{abcaaabc} = \texttt{abcaaabc}$$

Formalmente, uma instância do PCP é uma coleção $P$ de dominós:

$$P = \left\{\left[\frac{t_1}{b_1}\right], \left[\frac{t_2}{b_2}\right], \ldots, \left[\frac{t_k}{b_k}\right]\right\}$$

Um **emparelhamento** é uma sequência de índices $i_1, i_2, \ldots, i_l$ tal que $t_{i_1}t_{i_2}\ldots t_{i_l} = b_{i_1}b_{i_2}\ldots b_{i_l}$. O problema é determinar se $P$ tem um emparelhamento:

$$PCP = \{\langle P \rangle \mid P \text{ é uma instância do PCP com um emparelhamento}\}$$

??? note "Fotos do livro-texto (exemplo de dominós, emparelhamento e definição formal de instância)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20158.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20159.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20160.webp)

**Teorema.** $PCP$ é indecidível.

*Ideia.* A técnica principal, de novo, é reduzir $A_{MT}$ a $PCP$ via **histórias de computação de aceitação**. Dada qualquer MT $M$ e entrada $w$, construímos uma instância $P$ do PCP tal que um emparelhamento de $P$ corresponde exatamente a uma história de computação de aceitação de $M$ sobre $w$ — se pudermos decidir se $P$ tem emparelhamento, podemos decidir se $M$ aceita $w$. A ideia construtiva é escolher os dominós de $P$ de modo que montar um emparelhamento **force** a ocorrência de uma simulação de $M$: cada dominó conecta uma posição (ou posições) de uma configuração à posição correspondente na configuração seguinte.

Para simplificar a construção, assume-se (sem perda de generalidade, ajustando $M$) que ela nunca tenta mover a cabeça para além da extremidade esquerda; se $w = \varepsilon$, usa-se $\sqcup$ no lugar de $w$. Também é preciso que o emparelhamento comece obrigatoriamente com o primeiro dominó da lista — essa versão restrita é chamada de **Problema de Correspondência de Post Modificado (PCPM)**:

$$PCPM = \{\langle P \rangle \mid P \text{ é uma instância do PCP com um emparelhamento começando pelo primeiro dominó}\}$$

*Prova.* Supomos que $R$ decide o PCP e construímos $S$ que decide $A_{MT}$. Seja $M = (Q, \Sigma, \Gamma, \delta, q_0, q_{aceita}, q_{rejeita})$. $S$ constrói uma instância $P$ do PCP que tem emparelhamento se e somente se $M$ aceita $w$ — construindo primeiro uma instância $P'$ do PCPM:

1. **Dominó inicial.** Ponha $\left[\frac{\#}{\#q_0w_1w_2\cdots w_n\#}\right]$ em $P'$ como o primeiro dominó $\left[\frac{t_1}{b_1}\right]$. Como $P'$ é uma instância do PCPM, o emparelhamento tem de começar com esse dominó. Portanto, a cadeia de baixo começa corretamente com $C_1 = q_0w_1w_2\cdots w_n$, a primeira configuração na história de computação de aceitação para $M$ sobre $w$ (a cadeia inferior começa com $\#q_0w_1w_2\cdots w_n\#$ enquanto a superior é composta apenas de $\#$). Para obter um emparelhamento, precisamos estender a cadeia superior para casar com a inferior — os dominós adicionais a seguir (partes 2, 3, 4) fazem com que a próxima configuração de $M$ apareça na extensão da cadeia inferior, forçando a simulação de um único passo de $M$. A parte 2 lida com movimentos da cabeça para a direita; a parte 3, com movimentos para a esquerda; e a parte 4, com as células da fita não adjacentes à cabeça.
2. **Movimento para a direita.** Para todo $a, b \in \Gamma$ e todo $q, r \in Q$ onde $q \neq q_{rejeita}$: se $\delta(q,a) = (r,b,D)$, ponha $\left[\frac{qa}{br}\right]$ em $P'$.
3. **Movimento para a esquerda.** Para todo $a, b, c \in \Gamma$ e todo $q, r \in Q$ onde $q \neq q_{rejeita}$: se $\delta(q,a) = (r,b,E)$, ponha $\left[\frac{cqa}{rcb}\right]$ em $P'$.
4. **Células não afetadas.** Para todo $a \in \Gamma$, ponha $\left[\frac{a}{a}\right]$ em $P'$.
5. **Copiando o delimitador `#`.** Ponha $\left[\frac{\#}{\#}\right]$ e $\left[\frac{\#}{\sqcup\#}\right]$ em $P'$: o primeiro permite copiar o símbolo `#` que marca a separação das configurações; o segundo possibilita adicionar um símbolo em branco $\sqcup$ no final da configuração, simulando a quantidade infinita de brancos à direita que são suprimidos quando escrevemos a configuração.
6. **Finalizando após a aceitação.** Para todo $a \in \Gamma$, ponha $\left[\frac{a\,q_{aceita}}{q_{aceita}}\right]$ e $\left[\frac{q_{aceita}\,a}{q_{aceita}}\right]$ em $P'$. Esse passo tem o efeito de adicionar "pseudopassos" da MT depois que ela parou, onde a cabeça "come" os símbolos adjacentes até que não reste mais nenhum.
7. **Dominó final.** Finalmente, adicionamos o dominó $\left[\frac{q_{aceita}\#\#}{\#}\right]$, que completa o emparelhamento assim que a configuração de aceitação tiver "consumido" toda a fita ao redor.

**Exemplo hipotético.** Seja $\Gamma = \{0,1,2,\sqcup\}$, $w = 0100$ e estado inicial $q_0$. No estado $q_0$, ao ler $0$: $\delta(q_0,0) = (q_7,2,D)$ (escreve 2, move p/ direita). A parte 1 coloca o dominó $\left[\frac{\#}{\#q_00100\#}\right] = \left[\frac{t_1}{b_1}\right]$, e o emparelhamento começa com `# | # q0 0 1 0 0 #`. A parte 2 coloca o dominó $\left[\frac{q_00}{2q_7}\right]$, e as partes 4/5 fornecem $\left[\frac{0}{0}\right], \left[\frac{1}{1}\right], \left[\frac{2}{2}\right], \left[\frac{\sqcup}{\sqcup}\right]$, estendendo o emparelhamento para `#q0 0 1 0 0 # / # q0 0 1 0 0 #2 q7 1 0 0 #`.

Suponha agora que, no estado $q_7$, ao ler $1$: $\delta(q_7,1) = (q_5,0,D)$ — dominó $\left[\frac{q_71}{0q_5}\right]$, estendendo para `...# 2 q7 1 0 0 # / ...# 2 q7 1 0 0 #2 0 q5 0 0 #`. Em seguida, suponha que no estado $q_5$, ao ler $0$, $M$ vá para $q_9$, escreva $2$ e mova a cabeça para a **esquerda**: $\delta(q_5,0) = (q_9,2,E)$. Pela parte 3, os dominós são $\left[\frac{0q_50}{q_902}\right], \left[\frac{1q_50}{q_912}\right], \left[\frac{2q_50}{q_922}\right], \left[\frac{\sqcup q_50}{q_9\sqcup2}\right]$ — o primeiro é o relevante aqui (símbolo à esquerda da cabeça é `0`), estendendo para `...#2 0 q5 0 0 # / ...#2 0 q5 0 0 #2 q9 0 2 0 #`.

Note que, à medida que construímos um emparelhamento, somos forçados a simular $M$ sobre a entrada $w$. Esse processo continua até que $M$ atinja um estado de parada. Se um estado de aceitação ocorrer, queremos fazer que a parte superior do emparelhamento parcial "acompanhe" a parte inferior, de modo que o emparelhamento fique completo — o que as partes 6 e 7 realizam: se o emparelhamento parcial até o ponto em que a máquina para em um estado de aceitação for `...#2 1 qaceita 0 2 # / ...`, os dominós da parte 6 permitem que o emparelhamento continue "comendo" os símbolos adjacentes a $q_{aceita}$ até sobrar apenas `# qaceita #`, e então o dominó da parte 7 completa o emparelhamento com `qaceita## / #`.

Com isso, $P'$ é construído de forma que seu emparelhamento simula exatamente a computação de $M$ sobre $w$. A diferença entre PCPM e PCP é só a exigência do primeiro dominó — se vista apenas como instância do PCP (sem essa exigência), $P'$ pode ter um emparelhamento trivial, independente de $M$ parar sobre $w$ ou não.

**Convertendo PCPM em PCP.** A ideia é embutir a exigência "começar pelo primeiro dominó" diretamente na estrutura dos dominós, tornando-a automática. Seja $u = u_1u_2\cdots u_n$ uma cadeia qualquer de comprimento $n$. Definimos $\star u$, $u\star$ e $\star u \star$ como as três cadeias:

$$\star u = {*}u_1{*}u_2{*}u_3{*}\cdots{*}u_n, \qquad u\star = u_1{*}u_2{*}u_3{*}\cdots{*}u_n{*}, \qquad \star u \star = {*}u_1{*}u_2{*}u_3{*}\cdots{*}u_n{*}$$

onde $\star u$ insere um $*$ antes de cada caractere, $u\star$ insere depois, e $\star u \star$ insere antes e depois. Dada a coleção $P'$:

$$\left\{\left[\frac{t_1}{b_1}\right], \left[\frac{t_2}{b_2}\right], \left[\frac{t_3}{b_3}\right], \ldots, \left[\frac{t_k}{b_k}\right]\right\}$$

construímos $P$ como:

$$\left\{\left[\frac{\star t_1}{\star b_1 \star}\right], \left[\frac{\star t_1}{b_1 \star}\right], \left[\frac{\star t_2}{b_2 \star}\right], \left[\frac{\star t_3}{b_3 \star}\right], \ldots, \left[\frac{\star t_k}{b_k \star}\right], \left[\frac{\star \diamond}{\diamond}\right]\right\}$$

Nessa nova instância $P$ (vista como PCP comum, sem a exigência especial), a *única* cadeia capaz de iniciar um emparelhamento é o dominó $\left[\frac{\star t_1}{\star b_1 \star}\right]$, pois é o único cujos topo e base começam com o mesmo símbolo. Os $\star$'s adicionais se intercalam com os símbolos originais (que passam a ocupar as posições pares do emparelhamento) sem afetar a existência de soluções; o dominó extra $\left[\frac{\star \diamond}{\diamond}\right]$ permite que o topo adicione o $\star$ final que falta ao término do emparelhamento.

Assim, para qualquer MT $M$ e entrada $w$, construímos uma instância $P'$ do PCPM cuja solução existe se e somente se corresponde a uma história de computação de aceitação de $M$ sobre $w$ — ou seja, **$A_{MT}$ se reduz a PCPM**, o que prova que **PCPM é indecidível**. E como qualquer instância do PCPM pode ser convertida em uma instância equivalente do PCP (PCPM se reduz a PCP), concluímos, por transitividade, que **o PCP é indecidível**.

??? note "Fotos do livro-texto (prova completa da indecidibilidade do PCP via PCPM, partes 1-7, exemplo hipotético e conversão PCPM→PCP)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20161.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20162.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20163.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20164.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20165.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20166.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20167.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20168.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20169.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20170.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20171.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20172.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20173.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20174.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20175.webp)

## Redutibilidade por mapeamento

A noção de "reduzir um problema a outro" pode ser formalizada de várias maneiras, dependendo da aplicação. A mais simples e amplamente usada é a **redutibilidade por mapeamento**, que depende primeiro do conceito de **função computável**.

**Função computável.** Uma função $f: \Sigma^* \rightarrow \Sigma^*$ é computável se alguma MT $M$, sobre toda entrada $w$, para com exatamente $f(w)$ escrito em sua fita. Todas as operações aritméticas usuais sobre inteiros são computáveis (por exemplo, uma máquina que recebe $\langle m, n \rangle$ e retorna $m + n$). Funções computáveis também podem transformar descrições de máquinas: por exemplo, uma função $f$ que recebe $w = \langle M \rangle$ e retorna a descrição $\langle M' \rangle$ de uma máquina equivalente a $M$ que nunca tenta mover a cabeça além da extremidade esquerda — bastando adicionar alguns estados de controle a $M$ (e retornando $\varepsilon$ se $w$ não codificar legitimamente uma MT).

**Definição formal.** A linguagem $A$ é **redutível por mapeamento** à linguagem $B$, escrito $A \leq_m B$, se existe uma função computável $f: \Sigma^* \rightarrow \Sigma^*$ tal que, para toda $w$: $w \in A \iff f(w) \in B$. A função $f$ é chamada **redução** de $A$ para $B$: um ponto de $A$ é mapeado por $f$ a um ponto de $B$, e um ponto fora de $A$ é mapeado a um ponto fora de $B$.

??? note "Diagrama da redutibilidade por mapeamento (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20176.webp)

A utilidade prática: se um problema $A$ é redutível por mapeamento a um problema $B$ já resolvido, obtemos automaticamente uma solução para $A$.

**Teorema.** Se $A \leq_m B$ e $B$ é decidível, então $A$ é decidível.

*Prova.* Seja $M$ o decisor para $B$ e $f$ a redução de $A$ para $B$. Descrevemos um decisor $N$ para $A$:

$N$ = "Sobre a entrada $w$:

1. Compute $f(w)$.
2. Rode $M$ sobre a entrada $f(w)$ e dê como saída o que $M$ der como saída."

Sobre entrada $w$, $N$ computa $f(w)$ e roda $M$ sobre $f(w)$, retornando o que $M$ retornar. Como $f$ é redução de $A$ para $B$, $w \in A \iff f(w) \in B$; então $M$ aceita $f(w)$ exatamente quando $w \in A$, e $N$ funciona como desejado.

**Corolário (contrapositiva).** Se $A \leq_m B$ e $A$ é indecidível, então $B$ é indecidível.

Isso dá uma forma mais limpa e direta de reconstruir todas as provas de indecidibilidade vistas antes — basta exibir a redução $f$ explicitamente, em vez de construir uma máquina $S$ "por contradição":

- **$PARA_{MT}$ é indecidível** via $A_{MT} \leq_m PARA_{MT}$: é preciso apresentar uma função computável $f$ que toma entradas da forma $\langle M, w \rangle$ e retorna saídas da forma $\langle M', w' \rangle$, onde $\langle M, w \rangle \in A_{MT}$ se e somente se $\langle M', w' \rangle \in PARA_{MT}$:

    $$F = \text{"Sobre a entrada } \langle M,w \rangle\text{:}$$

    1. Construa a seguinte máquina $M'$. $M'$ = "Sobre a entrada $x$: (1) Rode $M$ sobre $x$. (2) Se $M$ aceita, *aceite*. (3) Se $M$ rejeita, entre em *loop*."
    2. Dê como saída $\langle M', w \rangle$."

    (Uma questão menor: se $F$ determina que sua entrada não está na forma correta, e portanto que a entrada não está em $A_{MT}$, a MT dá como saída uma cadeia que não está em $PARA_{MT}$ — qualquer cadeia que não esteja em $PARA_{MT}$ serve; em geral, entradas inapropriadamente formadas são supostas mapearem para cadeias fora de $B$.)
- **PCP é indecidível** via $A_{MT} \leq_m PCP$: a prova do PCP contém duas reduções por mapeamento em cadeia — primeiro mostra que $A_{MT} \leq_m PCPM$ e depois que $PCPM \leq_m PCP$. Como a redutibilidade por mapeamento é transitiva, essas duas reduções juntas implicam que $A_{MT} \leq_m PCP$.
- **$V_{MT}$ é indecidível** via $A_{MT} \leq_m \overline{V_{MT}}$ (mas **não** via $A_{MT} \leq_m V_{MT}$!): a prova original mostra que $V_{MT}$ é indecidível reduzindo $A_{MT}$ a ele de forma *informal*. Convertendo para uma redução por mapeamento formal: podemos construir uma função $f$ que toma $\langle M, w \rangle$ e produz $\langle M_1 \rangle$, onde $M_1$ é a MT descrita naquela prova. Mas $M$ aceita $w$ se e somente se $L(M_1)$ **não** for vazia — portanto $f$ é uma redução por mapeamento de $A_{MT}$ para $\overline{V_{MT}}$ (o complemento de $V_{MT}$), não de $A_{MT}$ para $V_{MT}$. Ela ainda mostra que $V_{MT}$ é indecidível, porque a decidibilidade não é afetada por complementação; todavia, não existe redução por mapeamento de $A_{MT}$ para $V_{MT}$ diretamente.

O mesmo esquema se aplica à Turing-reconhecibilidade (e essa sensibilidade da redutibilidade por mapeamento à complementação é justamente o que a torna útil para provar **não**-reconhecibilidade):

**Teorema.** Se $A \leq_m B$ e $B$ é Turing-reconhecível, então $A$ é Turing-reconhecível (a prova é idêntica à do teorema para decidibilidade, exceto que $M$ e $N$ são reconhecedores em vez de decisores).

**Corolário.** Se $A \leq_m B$ e $B$ não é Turing-reconhecível, então $A$ não é Turing-reconhecível.

**Exemplo culminante:** $EQ_{MT}$ **não é nem Turing-reconhecível nem co-Turing-reconhecível** — um resultado ainda mais forte que simples indecidibilidade, provado reduzindo, de ambos os lados, a partir de $A_{MT}$ e de $A_{MT}^c$.

??? note "Fotos do livro-texto (reduções por mapeamento de $PARA_{MT}$, PCP, $V_{MT}$, Turing-reconhecibilidade e $EQ_{MT}$)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20177.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20178.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20179.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20180.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20181.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20182.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20183.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20184.webp)
