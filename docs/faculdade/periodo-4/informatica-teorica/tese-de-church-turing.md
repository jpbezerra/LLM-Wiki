# A TESE DE CHURCH-TURING

## Máquinas de Turing

As **máquinas de Turing** são semelhantes aos autômatos finitos, mas com uma memória **ilimitada e irrestrita** — um modelo muito mais fiel a um computador de propósito geral. A máquina usa uma **fita infinita** como memória, com uma cabeça de leitura/escrita que pode se mover para os dois lados. Inicialmente, a fita contém apenas a cadeia de entrada, e está em branco em todo o resto; a máquina pode escrever informação na fita para "lembrar" dela depois, movendo a cabeça de volta quando precisar lê-la. As saídas *aceitar* e *rejeitar* ocorrem ao entrar em estados designados para isso; se a máquina nunca entra em nenhum dos dois, ela simplesmente continua para sempre, sem parar.

??? note "Esquema da fita e do controle de estado"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2087.webp)

| Diferença | Máquina de Turing | Autômato finito |
| --- | --- | --- |
| Acesso à fita | Lê **e** escreve | Só lê |
| Movimento da cabeça | Esquerda ou direita | Só avança |
| Tamanho da fita | Infinita | — (sem fita, só estado) |
| Parada | Aceitar/rejeitar têm efeito imediato | Decisão só ao final da entrada |

### Definição formal

Uma máquina de Turing é uma **7-upla** $(Q, \Sigma, \Gamma, \delta, q_0, q_{aceita}, q_{rejeita})$, com $Q, \Sigma, \Gamma$ finitos:

- $Q$: estados;
- $\Sigma$: alfabeto de entrada, sem o símbolo em branco $\sqcup$;
- $\Gamma$: alfabeto de fita, com $\sqcup \in \Gamma$ e $\Sigma \subseteq \Gamma$;
- $\delta: Q \times \Gamma \rightarrow Q \times \Gamma \times \{E, D\}$ — a função de transição: se a máquina está em $q$ com a cabeça sobre um símbolo $a$, e $\delta(q, a) = (r, b, E)$, ela escreve $b$ no lugar de $a$, vai para o estado $r$, e move a cabeça para a esquerda ($E$) ou direita ($D$);
- $q_0 \in Q$: estado inicial;
- $q_{aceita}, q_{rejeita} \in Q$: estados de aceitação e rejeição, com $q_{aceita} \neq q_{rejeita}$.

A cabeça começa sobre a célula mais à esquerda, e o primeiro símbolo em branco marca o fim da entrada originalmente escrita. Se a máquina tentar mover a cabeça para além da extremidade esquerda, ela simplesmente permanece no lugar.

### Configurações

Uma **configuração** captura o estado atual, o conteúdo da fita e a posição da cabeça num instante: para um estado $q$ e cadeias $u, v$ sobre $\Gamma$, escrevemos $uqv$ para dizer que o estado é $q$, a fita contém $uv$, e a cabeça está sobre o primeiro símbolo de $v$.

??? note "Exemplo de configuração ($1011q_70111$)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2088.webp)

Uma configuração **origina** outra se a máquina pode ir de uma para a outra em um único passo. Formalmente, para $a, b, c \in \Gamma$, $u, v \in \Gamma^*$ e estados $q_i, q_j$: $uaq_ibv$ origina $uq_jacv$ se $\delta(q_i, b) = (q_j, c, E)$ (movimento à esquerda); e $uaq_ibv$ origina $uacq_jv$ se $\delta(q_i, b) = (q_j, c, D)$ (movimento à direita). Casos especiais ocorrem nas extremidades: na esquerda, cuida-se para a cabeça não "cair" da fita; na direita, a configuração $uaq_i$ é tratada como $uaq_i\sqcup$ (pois assume-se que há brancos infinitos após a parte representada).

A configuração **inicial** de $M$ sobre $w$ é $q_0w$. Uma configuração é de **aceitação** se o estado é $q_{aceita}$, e de **rejeição** se é $q_{rejeita}$; ambas são configurações de **parada**, e não originam novas configurações — equivalentemente, poderíamos ter definido $\delta$ apenas sobre $Q' \times \Gamma$, com $Q'=Q \setminus \{q_{aceita}, q_{rejeita}\}$.

### Linguagens reconhecidas e decididas

Uma linguagem é **Turing-reconhecível** (ou **recursivamente enumerável**) se alguma máquina de Turing a reconhece: $M$ aceita $w$ se existe uma sequência de configurações $C_1, \ldots, C_k$ onde $C_1$ é a inicial sobre $w$, cada $C_i$ origina $C_{i+1}$, e $C_k$ é de aceitação. A coleção de cadeias aceitas por $M$ é $L(M)$.

Uma linguagem é **Turing-decidível** (ou simplesmente **decidível**, ou **recursiva**) se alguma máquina de Turing a *decide*. Toda linguagem decidível é Turing-reconhecível (mas não vice-versa, como veremos).

Ao iniciar uma máquina sobre uma entrada, três resultados são possíveis: **aceitar**, **rejeitar** ou **entrar em loop** (nunca parar, com comportamento simples ou arbitrariamente complexo). Uma máquina pode, portanto, falhar em aceitar uma entrada tanto por rejeitá-la explicitamente quanto por entrar em loop — e muitas vezes é difícil distinguir uma máquina em loop de uma que só está demorando muito. Por isso preferimos máquinas que **sempre param**, chamadas **decisores**: elas sempre tomam uma decisão (aceitar ou rejeitar). Um decisor que reconhece uma linguagem também a *decide*.

!!! example "Exemplos de máquinas de Turing"
    **1. $M_2$ decide $A = \{0^{2^n} \mid n \geq 0\}$** (cadeias de $0$'s cujo comprimento é potência de 2). Informalmente:

    > $M_2$ = "Sobre a entrada $w$: (1) Faça uma varredura da esquerda para a direita, marcando um $0$ sim e outro não. (2) Se no estágio 1 a fita continha um único $0$, *aceite*. (3) Se continha mais de um $0$ e o número de $0$'s era ímpar, *rejeite*. (4) Retorne a cabeça à extremidade esquerda. (5) Vá para o estágio 1."

    Cada iteração corta o número de $0$'s pela metade; se em algum momento sobra um número ímpar maior que 1, o comprimento original não podia ser potência de 2. Formalmente, $M_2 = (Q, \Sigma, \Gamma, \delta, q_1, q_{aceita}, q_{rejeita})$ com $Q=\{q_1,\ldots,q_5,q_{aceita},q_{rejeita}\}$, $\Sigma=\{0\}$, $\Gamma=\{0,x,\sqcup\}$, e $\delta$ dada por um diagrama de estados ($q_1\to q_2$ ao ler $0$ escreve $\sqcup$ e move à direita; $q_2,q_3$ alternam marcando $0$'s como $x$ enquanto avançam; $q_3\to q_5$ ao ler $\sqcup$ volta pela fita; $q_4$ conta a paridade; ao final $q_5$ retorna ao início para reiniciar o estágio 1, aceitando se sobra um único $0$).

    ??? note "Descrição completa, diagrama de estados e execução sobre 0000 (fotos do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2089.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2090.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2091.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2092.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2093.webp)

    **2. $M_1$ decide $B = \{w\#w \mid w \in \{0,1\}^*\}$.** $M_1 = (Q, \Sigma, \Gamma, \delta, q_1, q_{aceita}, q_{rejeita})$, $Q=\{q_1,\ldots,q_{14},q_{aceita},q_{rejeita}\}$, $\Sigma=\{0,1,\#\}$, $\Gamma=\{0,1,\#,x,\sqcup\}$. O diagrama de estados implementa dois estágios: os estados $q_1$–$q_6$ (estágio 1) riscam o primeiro símbolo não marcado antes de $\#$ (trocando-o por $x$), avançam até depois do $\#$, e vão riscando o símbolo correspondente do outro lado — comparando os dois lados símbolo a símbolo e voltando ($q_6,q_7$) para repetir; os estados restantes (estágio 2) conferem que tudo foi riscado e aceitam. Toda transição sem seta explícita leva implicitamente a $q_{rejeita}$ (omitido do diagrama por clareza).

    ??? note "Descrição formal e diagrama de estados (fotos do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2094.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2095.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2096.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2097.webp)

    **3. $M_3$ decide $C = \{a^ib^jc^k \mid i\times j = k,\ i,j,k\geq 1\}$** (aritmética elementar). Informalmente:

    > $M_3$ = "Sobre a entrada $w$: (1) Varra a entrada verificando se ela tem a forma $a^+b^+c^+$; *rejeite* caso contrário. (2) Retorne a cabeça à extremidade esquerda. (3) Marque um $a$ e varra até um $b$; vá e volte entre os $b$'s e os $c$'s, marcando um de cada até todos os $b$'s terminarem. Se todos os $c$'s forem marcados e ainda sobrarem $b$'s, *rejeite*. (4) Restaure os $b$'s marcados e repita o estágio 3 para o próximo $a$ não marcado. Quando todos os $a$'s estiverem marcados, verifique se todos os $c$'s também foram marcados: se sim, *aceite*; senão, *rejeite*."

    No estágio 1 a máquina opera como um autômato finito (sem escrever nada). Para encontrar a extremidade esquerda da fita no estágio 2 (que, ao contrário da direita, não tem um símbolo delimitador natural), duas técnicas são possíveis: (a) marcar o símbolo mais à esquerda de alguma forma especial ao começar, e depois varrer para a esquerda até reencontrar essa marca; ou (b) um método mais elaborado que explora o fato de que a máquina permanece parada ao tentar mover além da extremidade esquerda — escreve-se um símbolo especial na posição atual (guardando o símbolo original no controle de estados), tenta-se mover a cabeça à esquerda, e se ela permanecer sobre o símbolo especial, está confirmada a extremidade esquerda (caso contrário, restaura-se o símbolo original antes de prosseguir). Os estágios 3 e 4 têm implementações diretas, usando vários estados cada um.

    ??? note "Descrição completa (foto do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2098.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%2099.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20100.webp)

    **4. $M_4$ resolve o "problema da distinção de elementos"** — dada uma lista de cadeias separadas por $\#$, aceitar se todas forem distintas. $E = \{\#x_1\#x_2\#\cdots\#x_l \mid \text{cada } x_i \in \{0,1\}^* \text{ e } x_i \neq x_j \text{ para } i\neq j\}$. $M_4$ compara $x_1$ com $x_2,\ldots,x_l$, depois $x_2$ com $x_3,\ldots,x_l$, e assim por diante:

    > $M_4$ = "Sobre a entrada $w$: (1) Marque o símbolo mais à esquerda. Se era branco, *aceite*; se era $\#$, continue; caso contrário, *rejeite*. (2) Varra até o próximo $\#$ e marque-o também (uma segunda marca). Se nenhum $\#$ for encontrado antes de um branco, só $x_1$ estava presente — *aceite*. (3) Em zigue-zague, compare as duas cadeias à direita dos $\#$'s marcados; se forem iguais, *rejeite*. (4) Mova a marca mais à direita para o próximo $\#$; se não houver, mova a marca mais à esquerda para o próximo $\#$ à sua direita e a mais à direita para o $\#$ seguinte a esse — se não houver mais $\#$'s disponíveis para a marca mais à direita, todas as cadeias já foram comparadas: *aceite*. (5) Vá para o estágio 3."

    Essa máquina ilustra a técnica de **marcar símbolos de fita**: na implementação real, o alfabeto de fita ganha versões "pontuadas" de cada símbolo que pode ser marcado (por exemplo, $\#$ e $\overset{\bullet}{\#}$) — colocar uma marca é escrever a versão pontuada, e removê-la é escrever a versão normal de volta.

    ??? note "Descrição completa (foto do livro-texto)"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20101.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20102.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20103.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20104.webp)

## Variantes de máquinas de Turing

Definições alternativas — com múltiplas fitas, ou com não-determinismo — são chamadas de **variantes** do modelo de máquina de Turing. O modelo original e suas variantes razoáveis têm o mesmo poder computacional, reconhecendo exatamente a mesma classe de linguagens; para mostrar que dois modelos são equivalentes, basta mostrar que um simula o outro. Chamamos de **robustez** a propriedade de uma máquina manter o mesmo poder computacional mesmo quando o modelo básico é alterado ou estendido. Autômatos finitos e autômatos com pilha já são razoavelmente robustos, mas as máquinas de Turing têm robustez ainda mais elevada.

### Máquinas de Turing multifita

Uma MT **multifita** é como uma MT comum, mas com $k$ fitas, cada uma com sua própria cabeça; inicialmente, a entrada está na fita 1 e as demais começam em branco. A função de transição passa a ser:

$$\delta: Q \times \Gamma^k \rightarrow Q \times \Gamma^k \times \{E, D, P\}^k$$

onde $P$ representa a possibilidade de a cabeça permanecer parada.

Apesar de parecerem mais poderosas, MTs multifita são **equivalentes** a MTs de fita única.

**Teorema.** Toda MT multifita tem uma MT de fita única equivalente.

*Ideia.* Simula-se a MT multifita $M$ (com $k$ fitas) por uma MT de fita única $S$, que armazena o conteúdo de todas as $k$ fitas na sua única fita, separadas pelo novo símbolo delimitador $\#$. Para registrar a posição de cada cabeça, $S$ usa versões "pontuadas" dos símbolos de fita — novos símbolos adicionados ao alfabeto — marcando onde cada cabeça virtual estaria: a fita de $S$ passa a conter $\#\dot w_1w_2\cdots w_n\#\dot\sqcup\#\dot\sqcup\#\cdots\#$, uma concatenação das $k$ fitas de $M$ separadas por $\#$, com um ponto sobre o símbolo correspondente à posição de cada cabeça virtual.

*Passo a passo da simulação:*

> $S$ = "Sobre a entrada $w=w_1\cdots w_n$: (1) Primeiro $S$ põe sua fita no formato que representa todas as $k$ fitas de $M$: $\#\dot w_1w_2\cdots w_n\#\dot\sqcup\#\dot\sqcup\#\cdots\#$. (2) Para simular um único movimento, $S$ faz uma varredura desde o primeiro $\#$ até o $(k+1)$-ésimo $\#$, determinando os símbolos sob as cabeças virtuais; depois faz uma segunda passagem para atualizar as fitas conforme a função de transição de $M$. (3) Se em algum ponto $S$ move uma das cabeças virtuais sobre um $\#$, isso significa que $M$ moveu a cabeça correspondente para a parte ainda não lida (em branco) daquela fita — $S$ escreve um símbolo em branco nessa célula e desloca o conteúdo da fita, a partir dali até o $\#$ mais à direita, uma posição para a direita, continuando a simulação normalmente."

??? note "Diagrama das fitas e descrição completa (fotos do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20105.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20106.webp)

Com isso, provamos que toda MT multifita pode ser simulada por uma MT de fita única equivalente. Consequentemente, uma linguagem é Turing-reconhecível se e somente se alguma MT multifita a reconhece (uma direção é trivial, pois toda MT de fita única é um caso especial de multifita com $k=1$; a outra segue da equivalência recém-provada).

### Máquinas de Turing não-determinísticas

Em uma MT **não-determinística**, a máquina pode proceder segundo várias possibilidades simultaneamente, com $\delta: Q \times \Gamma \rightarrow \mathcal{P}(Q \times \Gamma \times \{E, D\})$. A computação é uma **árvore**, cujos ramos correspondem às diferentes possibilidades; a máquina aceita a entrada se **algum** ramo leva ao estado de aceitação.

**Teorema.** Toda MT não-determinística tem uma MT determinística equivalente.

*Ideia.* Simula-se a MT não-determinística $N$ com uma MT determinística $D$ que tenta todos os ramos possíveis da computação de $N$; se $D$ encontra o estado de aceitação em algum ramo, aceita (caso contrário, a simulação pode não terminar). A computação de $N$ sobre $w$ é vista como uma árvore cuja raiz é a configuração inicial, e $D$ precisa buscar nessa árvore por uma configuração de aceitação.

!!! warning "Por que busca em largura, e não em profundidade"
    Uma busca em **profundidade** desceria por um único ramo inteiro antes de voltar — e, se esse ramo for infinito, $D$ nunca encontraria uma configuração de aceitação que estivesse em outro ramo. Por isso, $D$ precisa fazer uma busca em **largura**: explorar todos os ramos numa dada profundidade antes de avançar para a próxima, garantindo que todo nó da árvore será eventualmente visitado.

*Prova.* A MT determinística simuladora $D$ usa 3 fitas (equivalente, pela seção anterior, a uma única fita): a fita 1 guarda a entrada original, nunca alterada; a fita 2 mantém uma cópia da fita de $N$ ao longo de um ramo específico de sua computação; a fita 3 registra a posição de $D$ na árvore de computação não-determinística de $N$.

??? note "Diagrama das três fitas (entrada, simulação e endereço)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20107.webp)

Para representar essa posição, associa-se a cada nó da árvore um **endereço**: uma cadeia sobre $\Sigma_b = \{1, 2, \ldots, b\}$, onde $b$ é o maior número de escolhas possível em qualquer configuração de $N$ (por exemplo, o endereço $231$ identifica o nó alcançado indo da raiz ao 2º filho, depois ao 3º filho deste, depois ao 1º filho deste último). Cada símbolo do endereço diz qual escolha fazer ao simular um passo; se um símbolo não corresponder a nenhuma escolha disponível naquele ponto, o endereço é inválido. A cadeia vazia é o endereço da raiz. O algoritmo completo de $D$:

> $D$ = "Sobre a entrada $w$: (1) Inicialmente, a fita 1 contém a entrada $w$ e as fitas 2 e 3 estão vazias. (2) Copie a fita 1 para a fita 2. (3) Use a fita 2 para simular $N$ com a entrada $w$ sobre um ramo de sua computação não-determinística. Antes de cada passo de $N$, consulte o próximo símbolo na fita 3 para determinar qual escolha fazer entre as permitidas pela função de transição de $N$. Se não restam mais símbolos na fita 3 ou se essa escolha não-determinística for inválida, aborte esse ramo indo para o estágio 4. Também vá para o estágio 4 se uma configuração de rejeição for encontrada. Se uma configuração de aceitação for encontrada, *aceite* a entrada. (4) Substitua a cadeia na fita 3 pela próxima cadeia na ordem lexicográfica. Simule o próximo ramo da computação de $N$ indo para o estágio 2."

??? note "Imagem de referência (foto do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20108.webp)

Com essa representação, $D$ enumera sistematicamente todos os endereços (em ordem de comprimento/largura), simulando o ramo correspondente a cada um — provando a equivalência entre MT não-determinística e determinística.

**Corolário.** Uma linguagem é Turing-reconhecível se e somente se alguma MT não-determinística a reconhece (uma direção é trivial — toda MT determinística já é um caso especial de não-determinística — e a outra segue da equivalência provada). Chamamos uma MT não-determinística de **decisor** se *todos* os seus ramos param sobre toda entrada; e uma linguagem é decidível se e somente se alguma MT não-determinística a decide.

### Enumeradores

Um **enumerador** é uma MT com uma "impressora" anexada, que serve como dispositivo de saída: sempre que a máquina quer adicionar uma cadeia à sua lista, ela a envia para a impressora.

??? note "Esquema do enumerador (controle, fita de trabalho e impressora)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20109.webp)

Um enumerador $E$ inicia com a fita de entrada em branco; se não parar, pode imprimir uma lista infinita de cadeias. A **linguagem enumerada** por $E$ é a coleção de todas as cadeias que ela eventualmente imprime (podendo gerá-las em qualquer ordem, com repetições). Formalmente, pode-se definir um enumerador como uma MT de duas fitas, onde uma funciona normalmente e a outra atua como impressora.

**Teorema.** Uma linguagem é Turing-reconhecível se e somente se algum enumerador a enumera.

*(⇒)* Dado um enumerador $E$ para $A$, constrói-se uma MT $M$ que reconhece $A$:

> $M$ = "Sobre a entrada $w$: (1) Rode $E$. Toda vez que $E$ dá como saída uma cadeia, compare-a com $w$. (2) Se $w$ em algum momento aparece na saída de $E$, *aceite*."

— $M$ simula $E$ e aceita a entrada se, e quando, $E$ a imprimir.

*(⇐)* Dado um reconhecedor $M$ para $A$, constrói-se um enumerador $E$: seja $s_1, s_2, s_3, \ldots$ uma lista de todas as cadeias em $\Sigma^*$;

> $E$ = "Ignore a entrada. (1) Repita o seguinte para $i=1,2,3,\ldots$: (2) Rode $M$ por $i$ passos sobre cada entrada $s_1,s_2,\ldots,s_i$. (3) Se quaisquer computações aceitam, imprima a $s_j$ correspondente."

??? note "Imagens de referência (fotos do livro-texto)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20110.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20111.webp)

— $E$ roda $M$ sobre prefixos crescentes dessa lista por quantidades crescentes de passos, imprimindo qualquer $s_i$ que $M$ aceite. Se $M$ aceita uma cadeia específica $s$, ela aparecerá na lista impressa por $E$ em algum momento — e uma quantidade finita de vezes, já que $E$ reinicia $M$ do zero sobre cada cadeia a cada repetição do laço.

## Definição formal de algoritmo

De forma informal, um **algoritmo** é uma coleção de instruções simples para realizar alguma tarefa. Mas a necessidade de uma definição *precisa* surgiu de um contexto histórico muito específico.

!!! note "Os problemas de Hilbert"
    David Hilbert identificou, no início do século XX, 23 problemas matemáticos como desafios para a área. O 10º deles tratava justamente de algoritmos: *"descrever, em um número finito de operações, se uma dada equação diofantina possui raízes inteiras"* — isto é, encontrar um algoritmo para testar se um polinômio tem raízes inteiras. Hilbert acreditava que tal algoritmo existia e só faltava encontrá-lo.

    Hoje sabemos que **não existe** tal algoritmo — mas, antes de provar isso, os matemáticos da época precisaram primeiro definir formalmente o que *seria* um algoritmo. Alonzo Church usou o λ-cálculo; Alan Turing usou as máquinas de Turing. Mais tarde, provou-se que as duas definições eram equivalentes — resultado conhecido como **tese de Church-Turing**.

Formalizando o 10º problema de Hilbert: seja $D = \{p \mid p$ é um polinômio com uma raiz inteira$\}$ — o problema é, essencialmente, perguntar se $D$ é decidível. A resposta é **não**, mas pode-se mostrar que $D$ é Turing-reconhecível. Considere primeiro o caso de uma variável, $D_1 = \{p \mid p$ é um polinômio sobre $x$ com uma raiz inteira$\}$:

> $M_1$ = "A entrada é um polinômio $p$ sobre a variável $x$. (1) Calcule o valor de $p$ com $x$ substituída sucessivamente pelos valores $0,1,-1,2,-2,3,-3,\ldots$. Se em algum ponto o valor do polinômio resulta em $0$, *aceite*."

Se $p$ tem uma raiz inteira, $M_1$ em algum momento vai encontrá-la e aceitar; se não tem, $M_1$ roda para sempre. Para o caso multivariável, uma MT $M$ análoga passa por todas as possíveis valorações das variáveis a valores inteiros. Tanto $M_1$ quanto $M$ são reconhecedores, mas não decisores — $M_1$ pode ser convertida em decisor para $D_1$, pois é possível calcular limitantes dentro dos quais as raízes de um polinômio de uma única variável têm que residir ($\pm k\, c_{\text{máx}}/c_1$, onde $k$ é o número de termos, $c_{\text{máx}}$ o coeficiente de maior valor absoluto e $c_1$ o coeficiente do termo de maior ordem), rejeitando se nenhuma raiz for encontrada dentro deles. Já o teorema de Matijasevič mostra que calcular tais limitantes para polinômios multivariáveis é impossível — por isso $D$ (o caso geral) permanece apenas Turing-reconhecível, não decidível.

??? note "Fotos do livro-texto"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20112.webp)

Com a tese de Church-Turing em mãos, podemos finalmente definir um **algoritmo como uma máquina de Turing que para em todas as entradas** — formalizar um algoritmo passa a significar descrever uma MT que reconhece uma linguagem Turing-decidível.

### Terminologia para descrever máquinas de Turing

A entrada de uma MT é sempre uma cadeia. Para fornecer como entrada um objeto que não é naturalmente uma cadeia (um grafo, um autômato, outra máquina de Turing...), primeiro o representamos como cadeia, e a MT é programada para decodificar essa representação apropriadamente. A notação $\langle O \rangle$ denota a codificação do objeto $O$ como cadeia; para vários objetos, $\langle O_1, \ldots, O_k \rangle$ denota a codificação conjunta em uma única cadeia. A escolha específica de codificação não importa, desde que seja razoável — uma MT sempre pode traduzir entre codificações equivalentes.

Por convenção, descrevemos algoritmos de MT como um texto identado entre aspas, dividido em **estágios**, cada um com passos individuais devidamente identados. A primeira linha descreve a entrada esperada: se for simplesmente $w$, a entrada é uma cadeia qualquer; se for uma codificação $\langle O \rangle$, a MT primeiro testa implicitamente se a entrada codifica corretamente um objeto da forma esperada, rejeitando caso contrário.

!!! example "MT de alto nível para $A = \{\langle G\rangle \mid G$ é um grafo não-direcionado conexo$\}$"
    Lembre-se de que um grafo é **conexo** se todo nó pode ser atingido a partir de cada um dos outros nós passando pelas arestas do grafo.

    > $M$ = "Sobre a entrada $\langle G\rangle$, a codificação de um grafo $G$: (1) Selecione o primeiro nó de $G$ e marque-o. (2) Repita o estágio seguinte até que nenhum novo nó seja marcado: (3) Para cada nó em $G$, marque-o se ele estiver ligado por uma aresta a um nó já marcado. (4) Faça uma varredura em todos os nós de $G$ para determinar se estão todos marcados: se estiverem, *aceite*; caso contrário, *rejeite*."

    **Detalhe de implementação (nível mais baixo, para praticar).** A codificação $\langle G \rangle$ usada é uma lista dos nós de $G$ seguida de uma lista das arestas (cada aresta, um par de nós); por exemplo, para o grafo com nós $\{1,2,3,4\}$ e arestas $(1,2),(2,3),(3,1),(1,4)$: $\langle G\rangle = (1,2,3,4)((1,2),(2,3),(3,1),(1,4))$.

    Ao receber $\langle G\rangle$, $M$ primeiro testa se a entrada é a codificação apropriada de algum grafo — varrendo a fita para checar que existem duas listas no formato correto (a primeira, de números decimais distintos; a segunda, de pares de números decimais), que a lista de nós não contém repetições (usando a mesma técnica do reconhecedor de elementos distintos $M_4$ do exemplo anterior) e que todo nó citado na lista de arestas também aparece na lista de nós.

    Implementando os estágios 1–4 com marcação de símbolos de fita: no estágio 1, marca-se o primeiro nó com um ponto no dígito mais à esquerda. No estágio 2, varre-se a lista de nós em busca de um nó não marcado $n_1$, marcando-o com um sublinhado; varre-se novamente em busca de um nó marcado com ponto $n_2$, também sublinhado. No estágio 3, varre-se a lista de arestas testando se os dois nós sublinhados $n_1,n_2$ formam alguma aresta — se sim, marca-se $n_1$ com ponto, remove-se o sublinhado, e repete-se o estágio 2; se não há mais arestas a testar, move-se o sublinhado de $n_2$ para o próximo nó marcado com ponto e repete-se o teste; se não há mais nós marcados com ponto, $n_1$ não está ligado a nenhum nó marcado — desloca-se o sublinhado para o próximo nó sem marca de ponto e repete-se todo o processo; se nenhum novo nó pode ser marcado com ponto, passa-se ao estágio 4, que varre a lista de nós verificando se todos estão marcados (aceitando ou rejeitando de acordo).

    ??? note "Fotos do livro-texto com a descrição completa"
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20113.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20114.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20115.webp)
        ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20116.webp)
