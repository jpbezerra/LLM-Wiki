# COMPLEXIDADE DE TEMPO

## Medindo complexidade

Depois de saber *se* um problema é computável, a próxima pergunta natural é *quão eficientemente*. O número de passos que um algoritmo usa sobre uma entrada depende, em princípio, de vários parâmetros — mas, para simplificar, medimos o tempo de execução **puramente como função do comprimento da cadeia de entrada**, ignorando outros fatores.

- Na **análise de pior caso**, consideramos o tempo de execução mais longo entre todas as entradas de um dado comprimento.
- Na **análise de caso médio**, consideramos a média dos tempos de execução entre todas as entradas daquele comprimento.

O **tempo de execução** de uma MT determinística $M$ que para sobre toda entrada é a função $f: \mathbb{N} \rightarrow \mathbb{N}$, onde $f(n)$ é o número máximo de passos que $M$ usa sobre qualquer entrada de comprimento $n$. Dizemos que $M$ **roda em tempo $f(n)$**, ou é uma **MT de tempo $f(n)$**.

## Notações assintóticas

Para estimar tempos de execução de forma útil, usamos **análise assintótica**: entender o comportamento do algoritmo sobre entradas *grandes*, considerando apenas o termo de maior ordem da expressão do tempo de execução — descartando coeficientes e termos de ordem menor, já que o termo dominante prevalece para entradas suficientemente grandes.

Por exemplo, a função $f(n) = 6n^3 + 2n^2 + 20n + 45$ tem quatro termos, e o termo de mais alta ordem é $6n^3$. Desconsiderando o coeficiente 6, dizemos que $f$ é assintoticamente no máximo $n^3$. A **notação assintótica** ou **notação O-grande** para descrever esse relacionamento é $f(n) = O(n^3)$. Seja $\mathbb{R}^+$ o conjunto de números reais não negativos.

**Notação Big-O (notação assintótica de limite superior).** Sejam $f$ e $g$ funções $f, g: \mathbb{N} \rightarrow \mathbb{R}^+$. Digamos que $f(n) = O(g(n))$ se existem inteiros positivos $c$ e $n_0$ tais que, para todo inteiro $n \geq n_0$:

$$f(n) \leq c\,g(n)$$

Quando $f(n) = O(g(n))$ dizemos que $g(n)$ é um **limitante superior** para $f(n)$ ou, mais precisamente, que $g(n)$ é um **limitante superior assintótico** para $f(n)$, para enfatizar que estamos suprimindo fatores constantes.

$f(n) = O(g(n))$ significa que $f$ é, assintoticamente, menor ou igual a $g$ — descreve, portanto, o **pior caso**: se um algoritmo é $O(n^2)$, ele nunca será assintoticamente pior que $n^2$.

Alguns fatos úteis sobre logaritmos e expressões aritméticas dentro da notação Big-O:

- O O-grande interage com logaritmos de uma maneira peculiar. Normalmente, quando usamos logaritmos, temos de especificar a base, como em $x = \log_2 n$ (equivalente a $2^x = n$). Mudando o valor da base $b$, muda o valor de $\log_b n$ por um fator constante, devido à identidade $\log_b n = \log_2 n / \log_2 b$. Por conseguinte, quando escrevemos $f(n) = O(\log n)$, especificar a base não é mais necessário, já que, de qualquer forma, estaremos suprimindo fatores constantes. Seja $f_2(n)$ a função $3n\log_2 n + 5n\log_2\log_2 n + 2$. Nesse caso, temos $f_2(n) = O(n\log n)$ porque $\log n$ domina $\log\log n$.
- A notação O-grande também aparece em expressões aritméticas, tais como a expressão $f(n) = O(n^2) + O(n)$. Nesse caso, cada ocorrência do símbolo $O$ representa uma constante suprimida diferente. Como o termo $O(n^2)$ domina o termo $O(n)$, essa expressão é equivalente a $f(n) = O(n^2)$. Quando o símbolo $O$ ocorre em um expoente, como na expressão $f(n) = 2^{O(n)}$, a mesma ideia se aplica: essa expressão representa um limitante superior de $2^{cn}$ para alguma constante $c$.
- A expressão $f(n) = 2^{O(\log n)}$ ocorre em algumas análises. Usando a identidade $n = 2^{\log_2 n}$ e, portanto, que $n^c = 2^{c\log_2 n}$, vemos que $2^{O(\log n)}$ representa um limitante superior de $n^c$ para alguma $c$. A expressão $n^{O(1)}$ representa o mesmo limitante de uma maneira diferente, porque a expressão $O(1)$ representa um valor que nunca é mais que uma constante fixa.
- Com frequência, derivamos limitantes da forma $n^c$ para $c$ maior que 0. Tais limitantes são chamados **limitantes polinomiais**. Os limitantes da forma $2^{(n^\delta)}$ são denominados **limitantes exponenciais** quando $\delta$ é um número real maior que 0.

**Notação little-o.** Usada para dizer que uma função é **estritamente** menor, assintoticamente, que outra — a diferença para Big-O é que a comparação é $<$ (estrita), não $\leq$. Sejam $f$ e $g$ funções $f, g: \mathbb{N} \rightarrow \mathbb{R}^+$. Digamos que $f(n) = o(g(n))$ se

$$\lim_{n\to\infty} \frac{f(n)}{g(n)} = 0$$

Em outras palavras, $f(n) = o(g(n))$ significa que, para qualquer número real $c > 0$, existe um número $n_0$, onde $f(n) < c\,g(n)$ para todo $n \geq n_0$.

!!! example
    O que se segue é fácil de verificar:

    1. $\sqrt{n} = o(n)$.
    2. $n = o(n\log\log n)$.
    3. $n\log\log n = o(n\log n)$.
    4. $n\log n = o(n^2)$.
    5. $n^2 = o(n^3)$.

    Entretanto, $f(n)$ nunca é $o(f(n))$.

## Classes de complexidade de tempo

Seja $t: \mathbb{N} \rightarrow \mathbb{R}^+$ uma função. Defina a **classe de complexidade de tempo**, $\text{TIME}(t(n))$, como a coleção de todas as linguagens que são decidíveis por uma máquina de Turing de tempo $O(t(n))$.

??? note "Fotos do livro-texto (notações Big-O e little-o, fatos sobre logaritmos, classes de complexidade de tempo)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20185.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20186.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20187.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20188.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20189.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20190.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20191.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20192.webp)

!!! example "Analisando o tempo de $A = \{0^k1^k \mid k \geq 0\}$"
    **$M_1$ (uma fita, $O(n^2)$).**

    $M_1$ = "Sobre a cadeia de entrada $w$:

    1. Faça uma varredura na fita e *rejeite* se for encontrado algum 0 à direita de algum 1.
    2. Repita se existem ambos, 0s e 1s, na fita:
    3. Faça uma varredura na fita, cortando um único 0 e um único 1.
    4. Se ainda permanecerem 0s após todos os 1s terem sido cortados ou se ainda permanecerem 1s após todos os 0s terem sido cortados, *rejeite*. Caso contrário, se não houver 0s nem 1s sobre a fita, *aceite*."

    Para analisar $M_1$, consideramos cada um dos seus quatro estágios separadamente. No estágio 1, a máquina faz uma varredura na fita para verificar se a entrada é da forma $0^*1^*$. Ao realizar essa varredura, usa-se $n$ passos; para reposicionar a cabeça na extremidade esquerda da fita, usa-se outros $n$ passos. Assim, o total utilizado nesse estágio é de $2n$ passos, ou $O(n)$. Nos estágios 2 e 3, a máquina repetidamente faz varreduras na fita e corta um 0 e um 1 em cada uma. Cada varredura usa $O(n)$ passos; como cada uma corta dois símbolos, podem ocorrer, no máximo, $n/2$ varreduras. Assim, o tempo total tomado pelos estágios 2 e 3 é $(n/2)O(n) = O(n^2)$ passos. No estágio 4, a máquina faz uma única varredura para decidir se aceita ou rejeita — tempo $O(n)$.

    Portanto, o tempo total de $M_1$ sobre uma entrada de comprimento $n$ é $O(n) + O(n^2) + O(n)$, ou $O(n^2)$. A análise precedente mostra que $A \in \text{TIME}(n^2)$, pois $M_1$ decide $A$ em tempo $O(n^2)$.

    **$M_2$ (uma fita, $O(n\log n)$, mais rápida).** Existe uma máquina que decide $A$ assintoticamente com maior rapidez, usando a contagem de paridade de 0s e 1s em vez de corte um-a-um:

    $M_2$ = "Sobre a cadeia de entrada $w$:

    1. Faça uma varredura na fita e *rejeite* se algum 0 for encontrado à direita de algum 1.
    2. Repita enquanto alguns 0s e alguns 1s permanecerem sobre a fita:
    3. Faça uma varredura na fita, verificando se o número total de 0s e 1s remanescentes é par ou ímpar. Se for ímpar, *rejeite*.
    4. Faça uma varredura novamente na fita, cortando alternadamente um 0 sim e outro não começando com o primeiro 0, e, então, cortando alternadamente um 1 sim e outro não começando com o primeiro 1.
    5. Se nenhum 0 e nenhum 1 permanecerem na fita, *aceite*. Caso contrário, *rejeite*."

    Por que $M_2$ decide corretamente $A$: em toda varredura realizada no estágio 4, o número total de 0s remanescentes é cortado pela metade (resto descartado) — por exemplo, começando com 13 0s, após uma execução restam 6, depois 3, 1, e então 0; o mesmo vale para os 1s. Examinando a paridade par/ímpar do número de 0s e de 1s em cada execução do estágio 3: começando com 13 0s e 13 1s, as paridades encontradas são (ímpar, par, ímpar, ímpar) — substituindo pares por 0 e ímpares por 1 e revertendo a sequência, obtém-se `1101`, a representação binária de 13. A sequência de paridades sempre dá o reverso da representação binária do número de 0s (e, simetricamente, de 1s). Quando o estágio 3 verifica se o número total de 0s e 1s remanescentes é par, está checando a concordância entre a paridade dos 0s e a paridade dos 1s — se todas as paridades concordam ao longo de toda a execução, as representações binárias dos dois números concordam e, portanto, os dois números são iguais.

    Para analisar o tempo de execução de $M_2$: todo estágio leva tempo $O(n)$. Os estágios 1 e 5 são executados uma vez, levando tempo total $O(n)$. O estágio 4 corta pelo menos a metade dos 0s e 1s a cada execução, então ocorrem no máximo $1 + \log_2 n$ iterações do *loop* antes que todos sejam cortados. Por conseguinte, o tempo total dos estágios 2, 3 e 4 é $(1+\log_2 n)O(n)$, ou seja, $O(n\log n)$. O tempo de execução de $M_2$ é $O(n) + O(n\log n) = O(n\log n)$ — ou seja, $A \in \text{TIME}(n\log n)$.

    Esse resultado não pode ser melhorado ainda mais em MTs de **uma única fita**: qualquer linguagem decidida em tempo $o(n\log n)$ em uma MT de uma única fita é regular.

    **$M_3$ (duas fitas, $O(n)$, tempo linear).** Podemos decidir $A$ em tempo $O(n)$ (também chamado **tempo linear**) se a MT tiver uma segunda fita: $M_3$ simplesmente copia os 0s para sua segunda fita e então os confronta com os 1s.

    $M_3$ = "Sobre a cadeia de entrada $w$:

    1. Faça uma varredura na fita e *rejeite* se algum 0 for encontrado à direita de algum 1.
    2. Faça uma varredura nos 0s sobre a fita 1 até o primeiro 1. Ao mesmo tempo, copie os 0s para a fita 2.
    3. Faça uma varredura nos 1s sobre a fita 1 até o final da entrada. Para cada 1 lido sobre a fita 1, corte um 0 sobre a fita 2. Se todos os 0s estiverem cortados antes que todos os 1s sejam lidos, *rejeite*.
    4. Se todos os 0s tiverem sido cortados, *aceite*. Se restar algum 0, *rejeite*."

    Cada um dos quatro estágios usa $O(n)$ passos, portanto o tempo total de execução é $O(n)$ — linear, o melhor possível, já que são necessários $n$ passos apenas para ler a entrada.

    **Resumo.** Produzimos uma MT de uma única fita $M_1$ que decide $A$ em tempo $O(n^2)$ e uma MT de uma única fita mais rápida $M_2$ que decide $A$ em tempo $O(n\log n)$ (o melhor possível para uma única fita). Exibimos uma MT de duas fitas $M_3$ que decide $A$ em tempo $O(n)$. Logo, a complexidade de tempo de $A$ em uma MT de uma única fita é $O(n\log n)$ e em uma MT de duas fitas é $O(n)$ — a complexidade de $A$ depende do **modelo de computação escolhido**.

    Isso destaca uma diferença importante entre a teoria da complexidade e a teoria da computabilidade: na teoria da computabilidade, a tese de Church-Turing implica que todos os modelos razoáveis de computação são equivalentes — decidem a mesma classe de linguagens. Na teoria da complexidade, a escolha do modelo **afeta** a complexidade de tempo das linguagens. Felizmente, requisitos de tempo não diferem enormemente para os modelos determinísticos típicos (diferem apenas por fatores polinomiais, como visto a seguir).

??? note "Fotos do livro-texto (análise completa de $M_1$, $M_2$ e $M_3$ para $A = 0^k1^k$)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20193.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20194.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20195.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20196.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20197.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20198.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20199.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20200.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20201.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20202.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20203.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20204.webp)

## Relações de complexidade entre modelos computacionais

A escolha do modelo computacional pode, em princípio, afetar a complexidade de tempo de uma linguagem — mas, na prática, os principais modelos razoáveis diferem apenas por fatores polinomiais.

**Teorema.** Para $t(n) \geq n$, toda MT multifita de tempo $t(n)$ tem uma MT de fita única equivalente de tempo $O(t^2(n))$.

*Ideia da prova.* Lembre-se de que já mostramos (Teorema 3.13) como converter qualquer MT multifita em uma MT de uma única fita que a simula. Agora analisamos aquela simulação para determinar quanto tempo adicional ela requer: mostramos que simular cada passo da máquina multifita usa, no máximo, $O(t(n))$ passos na máquina de uma única fita. Logo, o tempo total usado é $O(t^2(n))$ passos.

*Prova.* Seja $M$ uma MT de $k$ fitas que roda em tempo $t(n)$. Construímos uma MT de uma única fita $S$ que roda em tempo $O(t^2(n))$.

A máquina $S$ opera simulando $M$ (Teorema 3.13): $S$ usa sua única fita para representar o conteúdo sobre todas as $k$ fitas de $M$, armazenadas consecutivamente, com as posições das cabeças de $M$ marcadas sobre as células apropriadas. Inicialmente, $S$ coloca sua fita no formato que representa todas as fitas de $M$ e, então, simula os passos de $M$. Para simular um passo, $S$ faz uma varredura em toda a informação armazenada na sua fita para determinar os símbolos sob as cabeças das fitas de $M$; então, $S$ faz outra passagem sobre sua fita para atualizar o conteúdo e as posições das cabeças. Se uma das cabeças de $M$ move-se para a direita sobre a porção anteriormente não lida de sua fita, $S$ tem de aumentar a quantidade de espaço alocado para essa fita, deslocando uma porção de sua própria fita uma célula para a direita.

Para cada passo de $M$, a máquina $S$ faz duas passagens sobre a porção ativa de sua fita (uma obtém a informação necessária para determinar o próximo movimento, a outra o realiza). O comprimento da porção ativa da fita de $S$ é, no máximo, a soma dos comprimentos das porções ativas das $k$ fitas de $M$; cada uma tem comprimento no máximo $t(n)$ (pois $M$ usa $t(n)$ células em $t(n)$ passos). Assim, uma varredura da porção ativa da fita de $S$ usa $O(t(n))$ passos, e simular cada um dos passos de $M$ custa $O(t(n))$ (duas varreduras e até $k$ deslocamentos, cada um $O(t(n))$).

O estágio inicial, onde $S$ coloca sua fita no formato apropriado, usa $O(n)$ passos. Depois disso, $S$ simula cada um dos $t(n)$ passos de $M$, utilizando $O(t(n))$ passos — essa parte da simulação usa $t(n) \times O(t(n)) = O(t^2(n))$ passos. A simulação inteira de $M$ usa $O(n) + O(t^2(n))$ passos. Assumindo $t(n) \geq n$ (razoável, já que $M$ não poderia nem ler a entrada toda em menos tempo), o tempo de execução de $S$ é $O(t^2(n))$.

O **tempo de execução de uma MT não-determinística** $N$ é a função $f: \mathbb{N} \rightarrow \mathbb{N}$ onde $f(n)$ é o número máximo de passos que $N$ usa em **qualquer** ramo de sua computação, sobre **qualquer** entrada de comprimento $n$ — contrastando com o caso determinístico, onde há um único ramo de computação por entrada, no não-determinístico a árvore de computação se ramifica, e $f(n)$ mede a altura dessa árvore (o ramo mais longo), não sua largura.

Essa definição é a base para caracterizar a complexidade de uma classe de problemas particularmente importante — a classe NP.

**Teorema.** Para $t(n) \geq n$, toda MT não-determinística de fita única de tempo $t(n)$ tem uma MT determinística de fita única equivalente de tempo $2^{O(t(n))}$.

*Prova.* Seja $N$ uma MT não-determinística rodando em tempo $t(n)$. Construímos uma MT determinística $D$ que simula $N$ (Teorema 3.16), fazendo uma busca na árvore de computação não-determinística de $N$.

Sobre uma entrada de comprimento $n$, todo ramo da árvore de computação não-determinística de $N$ tem um comprimento no máximo $t(n)$. Todo nó na árvore pode ter, no máximo, $b$ filhos, onde $b$ é o número máximo de escolhas legais dado pela função de transição de $N$. Portanto, o número total de folhas na árvore é, no máximo, $b^{t(n)}$.

A simulação prossegue explorando essa árvore por **busca em largura** (visita todos os nós de profundidade $d$ antes de visitar qualquer nó na profundidade $d+1$ — necessário para não ficar preso em um ramo infinito). O número total de nós na árvore é menor que duas vezes o número máximo de folhas, logo é $O(b^{t(n)})$. O tempo gasto para iniciar da raiz e descer a um nó é $O(t(n))$. Consequentemente, o tempo de execução de $D$ é $O(t(n))b^{t(n)} = 2^{O(t(n))}$.

A MT $D$ construída dessa forma tem três fitas (Teorema 3.16); convertê-la para uma MT de uma única fita, no máximo, eleva ao quadrado o tempo de execução (Teorema 7.8). Logo, o tempo de execução do simulador de uma única fita é $\left(2^{O(t(n))}\right)^2 = 2^{O(2t(n))} = 2^{O(t(n))}$, e o teorema está provado.

??? note "Fotos do livro-texto (prova da simulação multifita→1 fita, árvores de computação determinística/não-determinística, prova da simulação não-determinística→determinística)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20205.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20206.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20207.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20208.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20209.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20210.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20211.webp)

## Classe P

Diferenças **polinomiais** em tempo de execução são consideradas pequenas; diferenças **exponenciais** são consideradas grandes. Algoritmos de tempo exponencial costumam surgir de busca por força bruta, e raramente são úteis na prática. Um fato conveniente: todos os modelos computacionais determinísticos razoáveis são **polinomialmente equivalentes** — cada um pode simular qualquer outro com, no máximo, um aumento polinomial de tempo.

**Definição.** $P$ é a classe das linguagens decidíveis em tempo polinomial por uma MT determinística de fita única:

$$P = \bigcup_k \text{TIME}(n^k)$$

Aqui, $\text{TIME}(f(n)) = \{L \mid L$ é decidida por uma MT determinística em tempo $O(f(n))\}$ é uma **classe de complexidade de tempo determinístico**.

??? note "Imagem de referência (fórmula de $P$)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20212.webp)

Como $P$ é invariante sob todos os modelos polinomialmente equivalentes à MT determinística de fita única, ela é uma classe **matematicamente robusta**. $P$ corresponde, aproximadamente, à classe de problemas **realisticamente solúveis** em um computador: quando um problema está em $P$, existe um método que o resolve em tempo $n^k$ para alguma constante $k$.

!!! example "$P$ em ação"
    - **CAM** (caminho em grafo): $CAM = \{\langle G, s, t \rangle \mid G$ é um grafo direcionado com um caminho direcionado de $s$ a $t\}$. $CAM \in P$.

        *Ideia da prova.* Um algoritmo de força bruta busca entre todos os caminhos potenciais em $G$ (sequências de nós de comprimento no máximo $m$, onde $m$ é o número de nós em $G$) — mas o número de tais caminhos é aproximadamente $m^m$, exponencial, então esse algoritmo é lento demais. Em vez disso, usamos busca por largura: marcamos sucessivamente todos os nós em $G$ atingíveis a partir de $s$ por caminhos de comprimento 1, depois 2, depois 3, até $m$.

        *Prova.* $M$ = "Sobre a entrada $\langle G, s, t \rangle$ onde $G$ é um grafo direcionado com nós $s$ e $t$:

        1. Ponha uma marca sobre o nó $s$.
        2. Repita o seguinte até que nenhum nó adicional seja marcado:
        3. Faça uma varredura em todas as arestas de $G$. Se uma aresta $(a,b)$ for encontrada indo de um nó marcado $a$ para um nó não marcado $b$, marque o nó $b$.
        4. Se $t$ estiver marcado, *aceite*. Caso contrário, *rejeite*."

        Análise: os estágios 1 e 4 rodam uma única vez. O estágio 3 roda no máximo $m$ vezes, pois em cada vez (exceto a última) marca um nó adicional em $G$. Logo, o número total de estágios é no máximo $1+1+m$, tempo polinomial no tamanho de $G$.
    - **PRIM-ES** (coprimalidade): $PRIM\text{-}ES = \{\langle x, y \rangle \mid x, y$ são primos entre si$\}$. $PRIM\text{-}ES \in P$ (via o algoritmo de Euclides).

        *Ideia da prova.* Um algoritmo de força bruta busca entre todos os possíveis divisores de ambos os números — mas a magnitude de um número em binário é exponencial no comprimento de sua representação, então esse algoritmo também é exponencial. Em vez disso, usamos o **algoritmo euclideano** para computar o máximo divisor comum $\gcd(x,y)$ (o maior inteiro que divide ambos $x$ e $y$ — por exemplo, $\gcd(18,24)=6$); claramente $x$ e $y$ são primos entre si sse $\gcd(x,y)=1$.

        *Prova.* O algoritmo euclideano $E$:

        $E$ = "Sobre a entrada $\langle x, y \rangle$, onde $x$ e $y$ são números naturais em binário:

        1. Repita até que $y = 0$:
        2. Atribua $x \leftarrow x \bmod y$.
        3. Intercambie $x$ e $y$.
        4. Dê como saída $x$."

        O algoritmo $R$ resolve PRIM-ES usando $E$ como sub-rotina: $R$ = "Sobre a entrada $\langle x,y\rangle$: (1) Rode $E$ sobre $\langle x,y\rangle$. (2) Se o resultado for 1, *aceite*. Caso contrário, *rejeite*."

        Análise de tempo de $E$: toda execução do estágio 2 (exceto possivelmente a primeira) corta o valor de $x$ por no mínimo a metade — após o estágio 2, $x<y$; após o estágio 3, $x>y$ (números trocados); logo quando o estágio 2 roda de novo, $x>y$, e se $x/2 \geq y$ então $x \bmod y < y \leq x/2$, senão $x \bmod y = x-y < x/2$ — em ambos os casos $x$ cai pela metade. Como $x$ e $y$ são intercambiados a cada execução do estágio 3, cada um dos valores originais é reduzido pela metade uma vez sim, outra não. Assim, o número máximo de execuções dos estágios 2 e 3 é o menor entre $2\log_2 x$ e $2\log_2 y$ — proporcional ao comprimento das representações, ou seja, $O(n)$ estágios, cada um em tempo polinomial.
    - **Toda LLC está em $P$** — mesmo que o algoritmo direto da seção anterior (testar todas as derivações de comprimento $2n-1$) seja exponencial, existe um algoritmo polinomial (baseado em **programação dinâmica**, como o algoritmo CYK) para decidir pertinência em uma LLC.

        *Ideia da prova.* Já provamos que toda LLC é decidível, testando todas as derivações possíveis com $2n-1$ passos (onde $n = |w|$, válido porque $G$ está na forma normal de Chomsky). Mas o número de derivações com $k$ passos pode ser exponencial em $k$ — esse algoritmo não roda em tempo polinomial. Para obter um algoritmo polinomial, usamos **programação dinâmica**: acumulamos informação sobre subproblemas menores para resolver problemas maiores, guardando a solução de cada subproblema para resolvê-lo apenas uma vez. Aqui, os subproblemas são "a variável $A$ gera a subcadeia $w_iw_{i+1}\cdots w_j$?" — as soluções entram em uma tabela $n\times n$, onde a entrada $(i,j)$ (para $i\leq j$) contém a coleção de variáveis que geram essa subcadeia. O algoritmo preenche a tabela por comprimento de subcadeia crescente: para determinar se $A$ gera uma subcadeia de comprimento $k+1$ (já sabendo quem gera subcadeias até comprimento $k$), divide a subcadeia em duas partes não vazias das $k$ maneiras possíveis e, para cada divisão, examina cada regra $A\to BC$ checando (na tabela) se $B$ gera a primeira parte e $C$ a segunda.

        *Prova.* $D$ = "Sobre a entrada $w=w_1\cdots w_n$:

        1. Se $w=\varepsilon$ e $S\to\varepsilon$ for uma regra, *aceite*.
        2. Para $i=1$ até $n$:
        3. Para cada variável $A$:
        4. Teste se $A\to b$ é uma regra, onde $b=w_i$.
        5. Se for, coloque $A$ em $tabela(i,i)$.
        6. Para $l=2$ até $n$:
        7. Para $i=1$ até $n-l+1$:
        8. Faça $j=i+l-1$,
        9. Para $k=i$ até $j-1$:
        10. Para cada regra $A\to BC$:
        11. Se $tabela(i,k)$ contém $B$ e $tabela(k{+}1,j)$ contém $C$, ponha $A$ em $tabela(i,j)$.
        12. Se $S$ estiver em $tabela(1,n)$, *aceite*. Caso contrário, *rejeite*."

        Análise: cada estágio roda em tempo polinomial. Os estágios 4 e 5 rodam no máximo $nv$ vezes (v = número de variáveis, constante), ou $O(n)$. O estágio 6 roda no máximo $n$ vezes; a cada execução, o estágio 7 roda no máximo $n$ vezes; a cada execução do 7, os estágios 8 e 9 rodam no máximo $n$ vezes; a cada execução do 9, o estágio 10 roda $r$ vezes ($r$ = número de regras, constante). Portanto o *loop* mais interno (estágio 11) roda $O(n^3)$ vezes — $D$ executa $O(n^3)$ estágios no total, tempo polinomial.

??? note "Fotos do livro-texto (provas completas de CAM, PRIM-ES e toda LLC está em P)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20213.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20214.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20215.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20216.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20217.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20218.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20219.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20220.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20221.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20222.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20223.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20224.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20225.webp)

## Classe NP

Um **verificador** para uma linguagem $A$ é um algoritmo $V$ tal que $A = \{w \mid V$ aceita $\langle w, c \rangle$ para alguma cadeia $c\}$ — a cadeia $c$ é chamada **certificado**: uma evidência extra que, se fornecida, torna fácil checar que $w \in A$, mesmo que *encontrar* $c$ seja difícil. O tempo de um verificador é medido apenas em função do comprimento de $w$; um **verificador de tempo polinomial** roda em tempo polinomial em $|w|$. Uma linguagem é **polinomialmente verificável** se tem um verificador de tempo polinomial.

**Definição.** $NP$ é a classe das linguagens que têm verificadores de tempo polinomial.

!!! note "De onde vem o nome NP"
    $NP$ significa **tempo polinomial não-determinístico** — nome que vem de uma caracterização alternativa, equivalente, usando MTs *não-determinísticas* de tempo polinomial (em vez de verificadores). Por definição, $P \subseteq NP$ (todo problema decidível em tempo polinomial é, trivialmente, verificável em tempo polinomial — o certificado pode até ser ignorado).

Assim como $\text{TIME}(f(n))$, define-se $\text{NTIME}(f(n)) = \{L \mid L$ é decidida por uma MT não-determinística em tempo $O(f(n))\}$ — uma classe de complexidade de tempo **não-determinístico**. Com isso, $NP = \bigcup_k \text{NTIME}(n^k)$.

**Teorema.** Uma linguagem está em $NP$ se, e somente se, é decidida por alguma MT não-determinística de tempo polinomial.

*Ideia da prova.* Mostramos como converter um verificador de tempo polinomial para uma MTN de tempo polinomial equivalente e vice-versa. A MTN simula o verificador adivinhando o certificado. O verificador simula a MTN usando o ramo de computação de aceitação como o certificado.

*Prova.* Para a direção "para frente", suponha que $A \in NP$ e mostre que $A$ é decidida por uma MTN de tempo polinomial $N$. Seja $V$ o verificador de tempo polinomial para $A$, rodando em tempo $n^k$. Construa $N$:

$N$ = "Sobre a entrada $w$ de comprimento $n$:

1. Não-deterministicamente selecione uma cadeia $c$ de comprimento no máximo $n^k$.
2. Rode $V$ sobre a entrada $\langle w, c \rangle$.
3. Se $V$ aceita, *aceite*; caso contrário, *rejeite*."

Para a outra direção, assuma que $A$ seja decidida por uma MTN de tempo polinomial $N$ e construa um verificador de tempo polinomial $V$:

$V$ = "Sobre a entrada $\langle w, c \rangle$, onde $w$ e $c$ são cadeias:

1. Simule $N$ sobre a entrada $w$, tratando cada símbolo de $c$ como uma descrição da escolha não-determinística a fazer a cada passo (como na simulação não-determinística→determinística).
2. Se esse ramo da computação de $N$ aceita, *aceite*; caso contrário, *rejeite*."

!!! example "Problemas clássicos em NP"
    - **CAMHAM** (caminho hamiltoniano): $CAMHAM = \{\langle G, s, t \rangle \mid G$ é um grafo direcionado com um caminho hamiltoniano de $s$ a $t\}$ — um caminho direcionado que visita cada nó exatamente uma vez.

        *Prova (via MTN, versão alternativa à do verificador).* $N_1$ = "Sobre a entrada $\langle G,s,t\rangle$, onde $G$ é um grafo direcionado com nós $s$ e $t$:

        1. Escreva uma lista de $m$ números, $p_1,\ldots,p_m$ (onde $m$ é o número de nós em $G$), cada um selecionado não-deterministicamente entre 1 e $m$.
        2. Verifique se há repetições na lista. Se alguma for encontrada, *rejeite*.
        3. Teste se $s=p_1$ e $t=p_m$. Se um dos testes falhar, *rejeite*.
        4. Para cada $i$ entre 1 e $m-1$, verifique se $(p_i,p_{i+1})$ é uma aresta de $G$. Se alguma não for, *rejeite*. Caso contrário, todos os testes foram positivos, portanto, *aceite*."

        Análise: no estágio 1, a escolha não-determinística roda em tempo polinomial; nos estágios 2 e 3, cada parte é simples verificação; o estágio 4 também roda em tempo polinomial. Logo, o algoritmo roda em tempo polinomial não-determinístico.
    - **COMPOSTOS**: $COMPOSTOS = \{x \mid x = pq$ para inteiros $p, q > 1\}$ — ou seja, $x$ não é primo. O certificado é simplesmente um fator $p$.
    - **CLIQUE**: $CLIQUE = \{\langle G, k \rangle \mid G$ é um grafo não-direcionado com um $k$-clique$\}$, onde um **clique** é um subgrafo em que todo par de nós é conectado por uma aresta, e um **$k$-clique** é um clique com $k$ nós. $CLIQUE \in NP$: o certificado é o próprio conjunto de $k$ nós do clique.

        *Prova (verificador).* $V$ = "Sobre a entrada $\langle\langle G,k\rangle, c\rangle$: (1) Teste se $c$ é um conjunto de $k$ nós em $G$. (2) Teste se $G$ contém todas as arestas conectando nós em $c$. (3) Se ambos os testes retornam positivo, *aceite*; caso contrário, *rejeite*."

        *Prova alternativa (MTN).* $N$ = "Sobre a entrada $\langle G,k\rangle$, onde $G$ é um grafo: (1) Não-deterministicamente selecione um subconjunto $c$ de $k$ nós de $G$. (2) Teste se $G$ contém todas as arestas conectando nós em $c$. (3) Se sim, *aceite*; caso contrário, *rejeite*."
    - **SOMA-SUBC** (soma de subconjunto): $SOMA\text{-}SUBC = \{\langle S, t \rangle \mid S = \{x_1, \ldots, x_k\}$ e, para algum $\{y_1, \ldots, y_l\} \subseteq S$, $\sum y_i = t\}$. $SOMA\text{-}SUBC \in NP$: o certificado é o subconjunto que soma $t$.

        *Prova (verificador).* $V$ = "Sobre a entrada $\langle\langle S,t\rangle, c\rangle$: (1) Teste se $c$ é uma coleção de números que somam $t$. (2) Teste se $S$ contém todos os números em $c$. (3) Se ambos os testes retornem positivo, *aceite*; caso contrário, *rejeite*."

        *Prova alternativa (MTN).* $N$ = "Sobre a entrada $\langle S,t\rangle$: (1) Não-deterministicamente selecione um subconjunto $c$ dos números em $S$. (2) Teste se $c$ é uma coleção de números que somam $t$. (3) Se o teste der positivo, *aceite*; caso contrário, *rejeite*."

??? note "Fotos do livro-texto (classe NP, prova verificador↔MTN, CAMHAM, CLIQUE e SOMA-SUBC)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20226.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20227.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20228.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20229.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20230.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20231.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20232.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20233.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20234.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20235.webp)

$\text{coNP}$ é a classe que contém os complementos das linguagens em $NP$. Não se sabe se $\text{coNP} \neq NP$; intuitivamente, verificar que algo **não** está presente é, em geral, mais difícil do que verificar que **está**.

### P vs. NP

$P$ é a classe das linguagens cuja pertinência pode ser **decidida** rapidamente; $NP$ é a classe das linguagens cuja pertinência pode ser **verificada** rapidamente (dado um certificado). É perfeitamente possível, em princípio, que $P = NP$ — não se conhece nenhuma linguagem que esteja provadamente em $NP \setminus P$. Se $P \neq NP$, então $P$ é um subconjunto próprio de $NP$ (diagrama de Venn, $P$ dentro de $NP$); se $P = NP$, os dois círculos coincidem.

!!! warning "Um dos maiores problemas abertos da matemática"
    $P \overset{?}{=} NP$ é um dos problemas em aberto mais importantes da computação (e da matemática) — um dos sete Problemas do Milênio do Clay Mathematics Institute. Se $P = NP$, qualquer problema verificável em tempo polinomial seria também decidível em tempo polinomial — com consequências profundas (por exemplo, para a criptografia moderna).

O melhor método **conhecido** para resolver deterministicamente qualquer linguagem de $NP$ usa tempo exponencial:

$$NP \subseteq \text{EXPTIME} = \bigcup_k \text{TIME}(2^{n^k})$$

— sabe-se provar essa contenção, mas não se sabe se $NP$ está contida em uma classe de tempo determinístico estritamente menor que exponencial.

??? note "Fotos do livro-texto (diagrama de Venn P/NP e contenção NP ⊆ EXPTIME)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20236.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20237.webp)

Um avanço decisivo na compreensão de $P$ vs. $NP$ veio com a descoberta de uma nova classe: os problemas **NP-completos**.

## NP-Completude

Stephen Cook e Leonid Levin descobriram, independentemente, certos problemas em $NP$ cuja complexidade individual está ligada à da classe **inteira**: se existisse um algoritmo de tempo polinomial para qualquer um desses problemas, **todos** os problemas de $NP$ seriam polinomialmente solúveis. Esses problemas são chamados **NP-completos**, e provar que um problema é NP-completo é uma evidência muito forte de que ele **não** é solúvel em tempo polinomial.

O exemplo canônico é o problema **SAT** (satisfazibilidade booleana): determinar se uma fórmula booleana é satisfazível.

$$SAT = \{\langle \phi \rangle \mid \phi \text{ é uma fórmula booleana satisfazível}\}$$

### Redutibilidade em tempo polinomial

Uma **função computável em tempo polinomial** é uma função $f: \Sigma^* \rightarrow \Sigma^*$ tal que existe alguma máquina de Turing de tempo polinomial $M$ que para com exatamente $f(w)$ na sua fita, quando iniciada sobre qualquer entrada $w$.

**Definição formal.** A linguagem $A$ é **redutível por mapeamento em tempo polinomial** (ou simplesmente **redutível em tempo polinomial**) à linguagem $B$, em símbolos $A \leq_P B$, se existe uma função computável em tempo polinomial $f: \Sigma^* \rightarrow \Sigma^*$, onde para toda $w$: $w \in A \iff f(w) \in B$. A função $f$ é denominada **redução de tempo polinomial** de $A$ para $B$.

Uma redução de tempo polinomial converte o teste de pertinência em $A$ em um teste de pertinência em $B$ — se $A$ é redutível em tempo polinomial a uma linguagem já sabidamente solúvel em tempo polinomial, obtemos automaticamente uma solução polinomial para $A$.

**Teorema.** Se $A \leq_p B$ e $B \in P$, então $A \in P$.

*Prova.* Seja $M$ o algoritmo de tempo polinomial que decide $B$ e $f$ a redução de tempo polinomial de $A$ para $B$. Descrevemos um algoritmo de tempo polinomial $N$ que decide $A$:

$N$ = "Sobre a entrada $w$: (1) Compute $f(w)$. (2) Rode $M$ sobre a entrada $f(w)$ e dê como saída o que $M$ der como saída."

Temos $w \in A$ sempre que $f(w) \in B$, porque $f$ é uma redução de $A$ para $B$. Por conseguinte, $M$ aceita $f(w)$ sempre que $w \in A$. Além do mais, $N$ roda em tempo polinomial, pois cada um de seus dois estágios roda em tempo polinomial — o estágio 2 roda em tempo polinomial porque a composição de polinômios é um polinômio.

??? note "Fotos do livro-texto (definições e prova de redutibilidade em tempo polinomial)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20238.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20239.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20240.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20241.webp)

### 3SAT

É o caso especial do SAT em que toda fórmula está em **forma normal conjuntiva (FNC)** — uma conjunção de cláusulas, cada cláusula uma disjunção de literais, por exemplo:

```text
φ = (x1 ∨ ¬x2 ∨ x3) ∧ (¬x1 ∨ x2) ∧ ...
```

$$(x_1 \vee \overline{x_2} \vee \overline{x_3} \vee x_4) \wedge (x_3 \vee \overline{x_5} \vee x_6) \wedge (x_3 \vee \overline{x_6})$$

No **3SAT**, cada cláusula tem exatamente **3 literais** (forma 3-FNC):

$$(x_1 \vee \overline{x_2} \vee \overline{x_3}) \wedge (x_3 \vee \overline{x_5} \vee x_6) \wedge (x_3 \vee \overline{x_6} \vee x_4) \wedge (x_4 \vee x_5 \vee x_6)$$

**Teorema.** $3SAT \leq_p CLIQUE$.

*Ideia da prova.* A redução de tempo polinomial $f$ que mostramos de 3SAT para CLIQUE converte fórmulas para grafos. Nos grafos construídos, os cliques de um dado tamanho correspondem a atribuições que satisfazem à fórmula. Estruturas dentro do grafo são projetadas para imitar o comportamento das variáveis e cláusulas.

*Prova.* Seja $\phi$ uma fórmula com $k$ cláusulas tal como

$$\phi = (a_1 \vee b_1 \vee c_1) \wedge (a_2 \vee b_2 \vee c_2) \wedge \cdots \wedge (a_k \vee b_k \vee c_k)$$

A redução $f$ gera a cadeia $\langle G,k\rangle$, onde $G$ é um grafo não-direcionado definido da seguinte forma. Os nós em $G$ são organizados em $k$ grupos de três nós cada um chamados de **triplas**, $t_1,\ldots,t_k$. Cada tripla corresponde a uma das cláusulas em $\phi$, e cada nó em uma tripla corresponde a um literal na cláusula associada. Rotule cada nó de $G$ com seu literal correspondente em $\phi$.

As arestas de $G$ conectam todos os pares de nós em $G$, **exceto** dois tipos de pares: nenhuma aresta está presente entre nós na mesma tripla, e nenhuma aresta está presente entre dois nós com rótulos contraditórios, como $x_2$ e $\overline{x_2}$.

Por exemplo, para $\phi = (x_1 \vee x_1 \vee x_2) \wedge (\overline{x_1} \vee \overline{x_2} \vee \overline{x_2}) \wedge (\overline{x_1} \vee x_2 \vee x_2)$: três triplas, $\{x_1,x_1,x_2\}$, $\{\overline{x_1},\overline{x_2},\overline{x_2}\}$ e $\{\overline{x_1},x_2,x_2\}$, com arestas ligando todo par de nós de triplas diferentes exceto os pares com rótulos contraditórios ($x_1\leftrightarrow\overline{x_1}$, $x_2\leftrightarrow\overline{x_2}$).

Agora demonstramos por que essa construção funciona: $\phi$ é satisfazível sse $G$ tem um $k$-clique.

($\Rightarrow$) Suponha que $\phi$ tenha uma atribuição que a satisfaz. Nessa atribuição, pelo menos um literal é verdadeiro em cada cláusula. Em cada tripla de $G$, selecionamos um nó correspondendo a um literal verdadeiro na atribuição que satisfaz a fórmula (arbitrariamente, se houver mais de um). Os nós selecionados formam um $k$-clique: o número de nós selecionados é $k$ (um por tripla); cada par de nós selecionados é ligado por uma aresta, porque não poderiam ser da mesma tripla (selecionamos só um nó por tripla) nem ter rótulos contraditórios (os literais associados eram ambos verdadeiros na atribuição). Por conseguinte, $G$ contém um $k$-clique.

($\Leftarrow$) Suponha que $G$ tenha um $k$-clique. Nenhum par de nós do clique ocorre na mesma tripla (nós na mesma tripla não são conectados por arestas). Consequentemente, cada uma das $k$ triplas contém exatamente um dos $k$ nós do clique. Atribuímos valores-verdade às variáveis de $\phi$ de modo que cada literal que rotula um nó do clique torne-se verdadeiro — sempre possível, pois dois nós rotulados de maneira contraditória não são conectados por uma aresta e, portanto, não podem estar ambos no clique. Essa atribuição satisfaz $\phi$ porque cada tripla contém um nó do clique e, assim, cada cláusula contém um literal ao qual é atribuído VERDADEIRO. Logo, $\phi$ é satisfazível.

??? note "Fotos do livro-texto (3-FNC, ideia e prova completa da redução 3SAT ≤p CLIQUE)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20242.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20243.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20244.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20245.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20246.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20247.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20248.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20249.webp)

### Definição de NP-completude

Uma linguagem $B$ é **NP-completa** se $B \in NP$ **e** toda linguagem $A \in NP$ é redutível em tempo polinomial a $B$.

**Consequências imediatas:**

- Se $B$ é NP-completa e $B \in P$, então $P = NP$ (segue diretamente da definição de $\leq_p$: toda linguagem de $NP$ reduziria a $B$, e $B \in P$ propagaria essa solubilidade polinomial para toda $NP$).
- Se $B$ é NP-completa, $B \leq_p C$, e $C \in NP$, então $C$ também é NP-completa.

    *Prova.* Já sabemos que $C$ está em $NP$, portanto devemos mostrar que toda $A$ em $NP$ é redutível em tempo polinomial a $C$. Como $B$ é NP-completa, toda linguagem em $NP$ é redutível em tempo polinomial a $B$, e $B$, por sua vez, é redutível em tempo polinomial a $C$. Reduções em tempo polinomial se compõem: se $A$ for redutível em tempo polinomial a $B$ e $B$ for redutível em tempo polinomial a $C$, então $A$ é redutível em tempo polinomial a $C$. Logo, toda linguagem em $NP$ é redutível em tempo polinomial a $C$.

Essa segunda propriedade é o que torna a NP-completude "contagiosa": uma vez que se prova um primeiro problema NP-completo, basta reduzir qualquer outro problema de $NP$ *a partir dele* para provar que ele também é NP-completo.

??? note "Foto do livro-texto (prova de que B NP-completa + B≤C + C∈NP ⟹ C NP-completa)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20250.webp)

### O teorema de Cook-Levin

**Teorema (Cook-Levin).** SAT é NP-completo.

Isso significa que **qualquer** problema de $NP$ pode ser reduzido a SAT em tempo polinomial — e, em particular, $SAT \in P$ se e somente se $P = NP$. Foi este teorema que deu o pontapé inicial de toda a teoria de NP-completude.

*Ideia da prova.* Mostrar que SAT está em NP é fácil. A parte difícil da prova é mostrar que **qualquer** linguagem em NP é redutível em tempo polinomial a SAT. Para fazer isso, construímos uma redução de tempo polinomial para cada linguagem $A$ em NP para SAT. A redução para $A$ toma uma cadeia $w$ e produz uma fórmula booleana $\phi$ que simula a máquina NP para $A$ sobre a entrada $w$. Se a máquina aceita, $\phi$ tem uma atribuição que a satisfaz, correspondente à computação de aceitação; se não aceita, nenhuma atribuição satisfaz $\phi$. Consequentemente, $w$ está em $A$ se e somente se $\phi$ é satisfazível. A fórmula booleana pode conter as operações E, OU e NÃO, que formam a base para os circuitos usados em computadores eletrônicos — logo, não é surpreendente que se possa projetar uma fórmula booleana para simular uma máquina de Turing.

*Prova.* Primeiro, mostramos que SAT está em NP: uma máquina de tempo polinomial não-determinístico pode adivinhar uma atribuição para uma dada fórmula $\phi$ e aceitar se a atribuição satisfaz $\phi$.

A seguir, tomamos qualquer linguagem $A$ em NP e mostramos que $A$ é redutível em tempo polinomial a SAT. Seja $N$ uma MT não-determinística que decide $A$ em tempo $n^k$ para alguma constante $k$.

**Tableau.** Um **tableau** para $N$ sobre $w$ é uma tabela $n^k \times n^k$ cujas linhas são as configurações de um ramo da computação de $N$ sobre a entrada $w$:

```
# q0 w1 w2 ··· wn ⊔ ··· ⊔ #    (configuração inicial)
#                          #    (segunda configuração)
#                          #
         ⋮         ← janela (bloco 2×3)
#                          #    (nᵏ-ésima configuração)
```

Por convenção, cada configuração começa e termina com `#`, de modo que a primeira e a última colunas de um tableau são todas de `#`s. A primeira linha do tableau é a configuração inicial de $N$ sobre $w$, e cada linha segue da anterior conforme a função de transição de $N$. Um tableau é de **aceitação** se alguma linha dele for uma configuração de aceitação.

Todo tableau de aceitação para $N$ sobre $w$ corresponde a um ramo de computação de aceitação de $N$ sobre $w$. Portanto, o problema de determinar se $N$ aceita $w$ é equivalente ao problema de determinar se existe um tableau de aceitação para $N$ sobre $w$.

**Construção da fórmula $\phi$.** Sejam $Q$ e $\Gamma$ o conjunto de estados e o alfabeto de fita de $N$. Seja $C = Q \cup \Gamma \cup \{\#\}$. Para cada $i$ e $j$ entre 1 e $n^k$ e para cada $s$ em $C$, temos uma variável $x_{i,j,s}$.

Cada uma das $(n^k)^2$ entradas de um tableau é chamada **célula**. A célula na linha $i$ e coluna $j$ é denominada $célula[i,j]$ e contém um símbolo de $C$. Representamos o conteúdo das células com as variáveis de $\phi$: se $x_{i,j,s}$ toma o valor 1, isso significa que $célula[i,j]$ contém um $s$.

Projetamos $\phi$ de modo que uma atribuição às variáveis que satisfaça $\phi$ corresponda a um tableau de aceitação para $N$ sobre $w$. A fórmula $\phi$ é o E de quatro partes:

$$\phi = \phi_{\text{célula}} \wedge \phi_{\text{início}} \wedge \phi_{\text{movimento}} \wedge \phi_{\text{aceita}}$$

**$\phi_{\text{célula}}$** garante que a atribuição ligue exatamente uma variável para cada célula:

$$\phi_{\text{célula}} = \bigwedge_{1\leq i,j\leq n^k}\left[\left(\bigvee_{s\in C}x_{i,j,s}\right) \wedge \left(\bigwedge_{\substack{s,t\in C\\s\neq t}}(\overline{x_{i,j,s}}\vee\overline{x_{i,j,t}})\right)\right]$$

onde $\bigwedge$ e $\bigvee$ significam E e OU iterados (por exemplo, $\bigvee_{s\in C}x_{i,j,s}$ abrevia $x_{i,j,s_1}\vee x_{i,j,s_2}\vee\cdots\vee x_{i,j,s_l}$). A primeira parte de cada fragmento diz que pelo menos uma variável é ligada na célula correspondente; a segunda diz que não mais que uma é ligada. Qualquer atribuição que satisfaça $\phi$ (e, portanto, $\phi_{\text{célula}}$) tem exatamente uma variável ligada para toda célula — especificando um símbolo em cada célula da tabela. As partes $\phi_{\text{início}}$, $\phi_{\text{movimento}}$ e $\phi_{\text{aceita}}$ garantem que esses símbolos correspondam a um tableau de aceitação.

**$\phi_{\text{início}}$** garante que a primeira linha da tabela é a configuração inicial de $N$ sobre $w$, estipulando explicitamente que as variáveis correspondentes estão ligadas:

$$\phi_{\text{início}} = x_{1,1,\#} \wedge x_{1,2,q_0} \wedge x_{1,3,w_1} \wedge x_{1,4,w_2} \wedge \cdots \wedge x_{1,n+2,w_n} \wedge x_{1,n+3,\sqcup} \wedge \cdots \wedge x_{1,n^k-1,\sqcup} \wedge x_{1,n^k,\#}$$

**$\phi_{\text{aceita}}$** garante que uma configuração de aceitação ocorre no tableau: que $q_{aceita}$ aparece em alguma das células do tableau, estipulando que uma das variáveis correspondentes está ligada:

$$\phi_{\text{aceita}} = \bigvee_{1\leq i,j\leq n^k} x_{i,j,q_{aceita}}$$

**$\phi_{\text{movimento}}$** assegura que cada linha da tabela corresponde a uma configuração que segue legalmente da configuração da linha precedente conforme as regras de $N$, assegurando que cada **janela** $2\times3$ de células seja **legal**: uma janela $2\times3$ é legal se ela não viola as ações especificadas pela função de transição de $N$ — isto é, se ela pode aparecer quando uma configuração corretamente segue outra.

*Exemplo de janelas legais/ilegais.* Sejam $a,b,c$ símbolos do alfabeto de fita e $q_1,q_2$ estados de $N$, com $\delta(q_1,a)=\{(q_1,b,D)\}$ e $\delta(q_1,b)=\{(q_2,c,E),(q_2,a,D)\}$. São **legais**: (a) `[a q1 b / q2 a c]`, (b) `[a q1 b / a a q2]`, (c) `[a a q1 / a a b]` (pois não sabemos que símbolo está sob a cabeça à direita da linha superior — poderia ser um `a`, modificado por $q_1$ para `b`), (d) `[# b a / # b a]` (partes idênticas, cabeça não adjacente), (e) `[a b a / a b q2]`, (f) `[b b b / c b b]`. São **ilegais**: na janela (a) da Figura 7.40, o símbolo central na linha superior não pode mudar porque nenhum estado era adjacente a ele; na (b), a função de transição especifica que o `b` é modificado para `c`, não para `a`; na (c), dois estados aparecem na linha inferior.

**Afirmativa.** Se a linha superior da tabela for a configuração inicial e toda janela na tabela for legal, cada linha da tabela é uma configuração que segue legalmente da precedente.

*Prova da afirmativa.* Consideramos quaisquer duas configurações adjacentes na tabela (superior e inferior). Na configuração superior, toda célula que não é adjacente a um símbolo de estado e que não contém `#` é a célula central superior em uma janela cuja linha superior não contém nenhum estado — esse símbolo deve, portanto, aparecer imutável na posição central inferior da janela, logo aparece na mesma posição na configuração inferior. A janela contendo o símbolo de estado na célula central superior garante que as três posições correspondentes sejam atualizadas consistentemente com a função de transição. Consequentemente, se a configuração superior for uma configuração legal, o mesmo acontece com a inferior, e a inferior segue a superior conforme as regras de $N$ (prova que depende crucialmente da escolha de um tamanho de janela $2\times3$).

Voltando à construção de $\phi_{\text{movimento}}$: ela estipula que todas as janelas no tableau são legais. Cada janela contém seis células, que podem ser inicializadas de um número fixo de maneiras para originar uma janela legal:

$$\phi_{\text{movimento}} = \bigwedge_{1<i\leq n^k,\ 1<j<n^k} (\text{a janela } (i,j) \text{ é legal})$$

Substituindo "a janela $(i,j)$ é legal" pela fórmula, escrevendo o conteúdo das seis células de uma janela como $a_1,\ldots,a_6$:

$$\bigvee_{\substack{a_1,\ldots,a_6\\\text{é uma janela legal}}} (x_{i,j-1,a_1}\wedge x_{i,j,a_2}\wedge x_{i,j+1,a_3}\wedge x_{i+1,j-1,a_4}\wedge x_{i+1,j,a_5}\wedge x_{i+1,j+1,a_6})$$

**Análise de complexidade.** O tableau é uma tabela $n^k\times n^k$, logo contém $n^{2k}$ células; cada célula tem $l$ variáveis associadas (onde $l=|C|$ depende só de $N$, não de $n$) — o número total de variáveis é $O(n^{2k})$. $\phi_{\text{célula}}$ tem um fragmento de tamanho fixo para cada célula, logo $O(n^{2k})$; $\phi_{\text{início}}$ tem um fragmento por célula da linha superior, $O(n^k)$; $\phi_{\text{movimento}}$ e $\phi_{\text{aceita}}$ têm cada uma um fragmento de tamanho fixo por célula, $O(n^{2k})$. Consequentemente, o tamanho total de $\phi$ é $O(n^{2k})$ — polinomial em $n$. Pela natureza altamente repetitiva da fórmula (fragmentos quase idênticos, diferindo só nos índices), é fácil construir uma redução que produz $\phi$ em tempo polinomial a partir da entrada $w$.

Assim, concluímos a prova do teorema de Cook-Levin, mostrando que SAT é NP-completa. Mostrar a NP-completude de outras linguagens geralmente **não** requer uma prova tão longa — basta uma redução de tempo polinomial a partir de uma linguagem que já se sabe NP-completa. Usamos 3SAT (caso especial de SAT com três literais por cláusula) para esse propósito a seguir, o que exige primeiro mostrar que 3SAT propriamente dita é NP-completa (como corolário do teorema de Cook-Levin).

??? note "Fotos do livro-texto (prova completa do teorema de Cook-Levin: tableau, φ_célula, φ_início, φ_aceita, φ_movimento, janelas legais/ilegais, análise de complexidade)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20251.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20252.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20253.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20254.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20255.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20256.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20257.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20258.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20259.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20260.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20261.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20262.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20263.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20264.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20265.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20266.webp)

**Corolário.** 3SAT também é NP-completo — restringir SAT a cláusulas de exatamente 3 literais não perde poder expressivo, pois qualquer cláusula com um número diferente de literais pode ser reescrita (com variáveis auxiliares) como um conjunto equivalente de cláusulas de 3 literais.

*Prova.* Obviamente 3SAT está em NP, portanto só precisamos provar que todas as linguagens em NP se reduzem a 3SAT em tempo polinomial — modificando a prova do teorema de Cook-Levin de modo que produza diretamente uma fórmula na forma normal conjuntiva com três literais por cláusula.

Aquela prova já produz uma fórmula quase na FNC: $\phi_{\text{célula}}$ é um grande E de subfórmulas, cada uma um grande OU e um grande E de OUs — já está na FNC. $\phi_{\text{início}}$ é um grande E de variáveis — tomando cada variável como uma cláusula de tamanho 1, está na FNC. $\phi_{\text{aceita}}$ é um grande OU de variáveis — uma única cláusula. $\phi_{\text{movimento}}$ é a única que não está na FNC, mas é um grande E de subfórmulas, cada uma um OU de Es (descrevendo as janelas legais) — pelas leis distributivas, podemos substituir um OU de Es por um E de OUs equivalente, aumentando o tamanho de cada subfórmula mas só por um fator constante (o tamanho de cada subfórmula depende só de $N$). O resultado é uma fórmula na FNC.

Para converter para três literais por cláusula: em cada cláusula que correntemente tem um ou dois literais, replicamos um dos literais até que o número total seja três. Em cada cláusula com mais de três literais, dividimo-la em várias cláusulas com variáveis extras — por exemplo, substituímos $(a_1\vee a_2\vee a_3\vee a_4)$ por $(a_1\vee a_2\vee z)\wedge(\overline{z}\vee a_3\vee a_4)$, onde $z$ é uma nova variável (se alguma valoração dos $a_i$ satisfaz a cláusula original, encontramos uma valoração de $z$ que satisfaz as duas novas cláusulas). Em geral, para uma cláusula com $l$ literais $(a_1\vee a_2\vee\cdots\vee a_l)$, substituímos pelas $l-2$ cláusulas:

$$(a_1\vee a_2\vee z_1)\wedge(\overline{z_1}\vee a_3\vee z_2)\wedge(\overline{z_2}\vee a_4\vee z_3)\wedge\cdots\wedge(\overline{z_{l-3}}\vee a_{l-1}\vee a_l)$$

Podemos facilmente verificar que a nova fórmula é satisfazível sse a fórmula original o era — portanto, a prova está completa.

??? note "Fotos do livro-texto (prova de que 3SAT é NP-completo)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20267.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20268.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20269.webp)

## Problemas NP-completos adicionais

A estratégia geral para mostrar que uma linguagem é NP-completa é exibir uma redução de tempo polinomial **a partir de 3SAT** (ou de outro problema já conhecido como NP-completo). Ao construir essa redução, procura-se por estruturas — às vezes chamadas de **engrenagens** (*gadgets*) — capazes de simular variáveis e cláusulas de fórmulas booleanas dentro do problema de destino.

**CLIQUE é NP-completa.** Como já mostramos $3SAT \leq_p CLIQUE$, e 3SAT é NP-completa, CLIQUE também é (pela propriedade de propagação da NP-completude).

**COB-VERT (cobertura de vértices).** $COB\text{-}VERT = \{\langle G, k \rangle \mid G$ é um grafo não-direcionado com uma cobertura de vértices de $k$ nós$\}$ — um conjunto de $k$ nós que toca toda aresta do grafo.

**Teorema.** COB-VERT é NP-completa.

*Ideia da prova.* COB-VERT está em NP trivialmente (certificado = a própria cobertura). Para a segunda parte, mostramos $3SAT \leq_p COB\text{-}VERT$: a redução converte uma 3-fnc-fórmula $\phi$ em um grafo $G$ e um número $k$, de modo que $\phi$ seja satisfazível sempre que $G$ tenha uma cobertura de vértices com $k$ nós — sem saber se $\phi$ é satisfazível. $G$ simula $\phi$ através de duas **engrenagens**:

- **Engrenagem de variáveis**: para cada variável, dois nós conectados por uma aresta (rotulados $x$ e $\overline{x}$) — como a aresta precisa ser coberta, pelo menos um dos dois nós entra na cobertura, correspondendo às duas atribuições de verdade possíveis.
- **Engrenagem de cláusulas**: para cada cláusula, uma **tripla** de três nós rotulados com os três literais da cláusula, totalmente conectados entre si e também conectados aos nós das engrenagens de variáveis com rótulo idêntico. Uma cobertura de vértices precisa incluir pelo menos dois dos três nós da tripla (para cobrir as três arestas internas) — exatamente dois, se um nó da engrenagem de variáveis correspondente ajudar a cobrir uma aresta externa (ou seja, se o literal associado satisfizer a cláusula), senão os três seriam necessários.

*Prova.* A redução mapeia $\phi$ (com $m$ variáveis e $l$ cláusulas) para $G$ e $k = m + 2l$: para cada variável $x$, uma aresta conectando os nós $x$ e $\overline{x}$ (escolher $x$ para a cobertura corresponde a VERDADEIRO, $\overline{x}$ a FALSO); para cada cláusula, uma tripla de três nós rotulados com os três literais, conectados entre si e aos nós de variável com rótulo idêntico. O número total de nós em $G$ é $2m+3l$.

Por exemplo, para $\phi = (x_1\vee x_1\vee x_2)\wedge(\overline{x_1}\vee\overline{x_2}\vee\overline{x_2})\wedge(\overline{x_1}\vee x_2\vee x_2)$, temos $k=8$ e um grafo com as engrenagens $\{x_1,\overline{x_1}\}$, $\{x_2,\overline{x_2}\}$ e as três triplas de cláusula, cada uma ligada aos nós de variável correspondentes.

**$\phi$ satisfazível $\Rightarrow$ $G$ tem cobertura de $k$ nós.** Dada uma atribuição que satisfaz $\phi$: colocamos na cobertura os nós das engrenagens de variáveis correspondentes aos literais verdadeiros; selecionamos um literal verdadeiro em cada cláusula e colocamos os dois nós remanescentes de cada tripla na cobertura. Total: $k$ nós. Eles cobrem todas as arestas: as engrenagens de variáveis são cobertas, as três arestas internas de cada tripla são cobertas, e as arestas entre engrenagens de variáveis e cláusulas são cobertas.

**$G$ tem cobertura de $k$ nós $\Rightarrow$ $\phi$ satisfazível.** A cobertura tem de conter um nó em cada engrenagem de variável e dois em cada tripla (para cobrir todas as arestas necessárias) — isso esgota os $k$ nós. Atribuímos VERDADEIRO aos literais cujos nós de variável estão na cobertura. Como cada uma das três arestas entre uma engrenagem de cláusula e as engrenagens de variáveis é coberta e só dois nós da tripla estão na cobertura, pelo menos uma dessas arestas tem de ser coberta por um nó de engrenagem de variável — logo essa atribuição satisfaz a cláusula correspondente, e portanto $\phi$.

??? note "Fotos do livro-texto (ideia e prova completa de COB-VERT NP-completo, com exemplo de grafo construído)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20270.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20271.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20272.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20273.webp)

**CAMHAM é NP-completo.**

*Ideia da prova.* Já mostramos que CAMHAM está em NP. Para mostrar que todo problema NP é redutível a CAMHAM, mostramos $3SAT \leq_p CAMHAM$: convertemos 3-fnc-fórmulas para grafos nos quais caminhos hamiltonianos correspondem a atribuições que satisfazem às fórmulas. A **engrenagem de variáveis** é uma estrutura em formato de **diamante** que pode ser percorrida em uma de duas maneiras (ziguezague ou zaguezigue), correspondendo às duas atribuições de valor-verdade. A **engrenagem de cláusulas** é um nó; assegurar que o caminho passa por cada nó de cláusula corresponde a assegurar que cada cláusula seja satisfeita.

*Prova.* Para cada 3-fnc-fórmula $\phi = (a_1\vee b_1\vee c_1)\wedge\cdots\wedge(a_k\vee b_k\vee c_k)$ com $l$ variáveis $x_1,\ldots,x_l$, construímos um grafo direcionado $G$ com dois nós especiais $s$ e $t$, tal que existe um caminho hamiltoniano de $s$ a $t$ sse $\phi$ é satisfazível.

**Construção de $G$.** Cada variável $x_i$ vira uma estrutura em **formato de diamante**: uma linha horizontal de $3k+1$ nós (mais os dois nós nos vértices superior/inferior do diamante), conectados em pares por arestas correndo em **ambas** as direções (permitindo atravessar a linha da esquerda para a direita ou vice-versa). Os $3k$ nós horizontais são agrupados em $k$ pares adjacentes (um para cada cláusula $c_j$), com nós separadores extras entre os pares. Cada cláusula vira um único nó $c_j$. Os diamantes são empilhados verticalmente ($s$ no topo, $t$ embaixo, cada diamante conectando ao próximo), com os $k$ nós de cláusula soltos ao lado.

**Conectando diamantes a cláusulas.** Se a variável $x_i$ aparece (não negada) na cláusula $c_j$, adicionamos duas arestas do $j$-ésimo par de nós no $i$-ésimo diamante ao nó $c_j$ (uma entrando, uma saindo, formando um "desvio" que sai da linha horizontal, visita $c_j$, e retorna). Se $\overline{x_i}$ aparece em $c_j$, adicionamos duas arestas análogas, mas na direção oposta do par.

**$\phi$ satisfazível $\Rightarrow$ caminho hamiltoniano.** Suponha $\phi$ satisfazível. Ignorando os nós-cláusula, o caminho começa em $s$, passa por cada diamante (ziguezagueando da esquerda para a direita se $x_i$ = VERDADEIRO, zaguezigueando da direita para a esquerda se $x_i$ = FALSO) e termina em $t$. Para cobrir os nós-cláusula: em cada cláusula $c_j$, selecionamos um literal verdadeiro — digamos $x_i$ — e desviamos no $j$-ésimo par do $i$-ésimo diamante para visitar $c_j$ e retornar (possível porque as arestas de/para $c_j$ estão na direção correta, já que o caminho ziguezagueia por esse diamante quando $x_i$=VERDADEIRO, ou zaguezigueia quando usamos $\overline{x_i}$=VERDADEIRO). Se vários literais da cláusula são verdadeiros, só um desvio é tomado. Isso constrói o caminho hamiltoniano desejado.

**Caminho hamiltoniano $\Rightarrow$ $\phi$ satisfazível.** Dado um caminho hamiltoniano de $s$ a $t$ que seja **normal** (passa pelos diamantes de cima para baixo, na ordem, exceto pelos desvios aos nós-cláusula): atribuímos VERDADEIRO a $x_i$ se o caminho ziguezagueia pelo diamante correspondente, FALSO se zaguezigueia. Como cada nó-cláusula aparece no caminho, observando de qual diamante vem o desvio determinamos qual literal da cláusula é VERDADEIRO — essa atribuição satisfaz $\phi$.

**Todo caminho hamiltoniano é normal.** A normalidade só poderia falhar se o caminho entrasse em uma cláusula vindo de um diamante mas retornasse para outro diamante diferente — mas uma análise cuidadosa dos nós separadores mostra que isso deixaria algum nó do diamante original inacessível (sem aresta de entrada disponível), contradizendo a hamiltonicidade. Logo, um caminho hamiltoniano tem de ser normal. Essa redução opera claramente em tempo polinomial, e a prova está completa.

??? note "Fotos do livro-texto (prova completa de CAMHAM NP-completo: engrenagem de variável em diamante, engrenagem de cláusula, conexões, prova de normalidade)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20274.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20275.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20276.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20277.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20278.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20279.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20280.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20281.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20282.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20283.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20284.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20285.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20286.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20287.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20288.webp)

**CAMHAMN é NP-completo** — a versão não-direcionada de CAMHAM (grafo não-direcionado com caminho hamiltoniano de $s$ a $t$), provada NP-completa por uma redução direta a partir de CAMHAM (substituindo cada nó do grafo direcionado por três nós encadeados no grafo não-direcionado, de forma a preservar a direcionalidade original).

*Prova.* A redução toma um grafo direcionado $G$ com nós $s$ e $t$ e constrói um grafo não-direcionado $G'$ com nós $s'$ e $t'$, tal que $G$ tem um caminho hamiltoniano de $s$ para $t$ sse $G'$ tem um caminho hamiltoniano de $s'$ para $t'$.

Cada nó $u$ de $G$, exceto $s$ e $t$, é substituído por uma **tripla** de nós $u^{\text{entra}}$, $u^{\text{meio}}$ e $u^{\text{sai}}$ em $G'$; $s$ e $t$ são substituídos por $s^{\text{sai}}$ e $t^{\text{entra}}$. As arestas de $G'$ são de dois tipos: (1) conectam $u^{\text{meio}}$ com $u^{\text{entra}}$ e $u^{\text{meio}}$ com $u^{\text{sai}}$; (2) uma aresta conecta $u^{\text{sai}}$ com $v^{\text{entra}}$ se uma aresta vai de $u$ para $v$ em $G$.

Mostramos que $G$ tem um caminho hamiltoniano de $s$ para $t$ sse $G'$ tem um caminho hamiltoniano de $s^{\text{sai}}$ para $t^{\text{entra}}$. Se $G$ tem o caminho $s,u_1,u_2,\ldots,u_k,t$, então $G'$ tem o caminho $s^{\text{sai}}, u_1^{\text{entra}}, u_1^{\text{meio}}, u_1^{\text{sai}}, u_2^{\text{entra}}, u_2^{\text{meio}}, u_2^{\text{sai}}, \ldots, t^{\text{entra}}$.

Reciprocamente, qualquer caminho hamiltoniano em $G'$ de $s^{\text{sai}}$ a $t^{\text{entra}}$ tem de ir de uma tripla de nós a outra tripla, exceto pelo início e fim — como faz o caminho $P'$ acima. Seguindo o caminho a partir de $s^{\text{sai}}$: o nó seguinte deve ser $u_i^{\text{entra}}$ para algum $i$ (só esses nós são conectados a $s^{\text{sai}}$); o seguinte deve ser $u_i^{\text{meio}}$ (não há outra maneira de incluir $u_i^{\text{meio}}$ no caminho hamiltoniano); depois $u_i^{\text{sai}}$ (único outro nó ao qual $u_i^{\text{meio}}$ está conectado); o nó seguinte deve ser $u_j^{\text{entra}}$ para algum $j$ (nenhum outro nó disponível está conectado a $u_i^{\text{sai}}$). O argumento se repete até que $t^{\text{entra}}$ seja atingido — completando a prova, pois cada um desses caminhos tem um caminho hamiltoniano correspondente em $G$.

??? note "Fotos do livro-texto (prova de CAMHAMN NP-completo via redução de CAMHAM)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20289.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20290.webp)

**SOMA-SUBC é NP-completo.**

*Ideia da prova.* Já sabemos que SOMA-SUBC está em NP. Provamos que todas as linguagens em NP são redutíveis em tempo polinomial a SOMA-SUBC reduzindo a linguagem NP-completa 3SAT a ela. Dada uma 3-fnc-fórmula $\phi$, construímos uma instância do problema SOMA-SUBC que contém uma subcoleção cuja soma é o alvo $t$ se e somente se $\phi$ é satisfazível — chame essa subcoleção de $T$.

Para conseguir essa redução, encontramos estruturas do problema SOMA-SUBC que representem variáveis e cláusulas. A instância que construímos contém números de grande magnitude apresentados em **notação decimal**. Representamos **variáveis** por pares de números, e **cláusulas** por certas posições nas representações decimais dos números.

Representamos a variável $x_i$ por dois números, $y_i$ e $z_i$: provamos que ou $y_i$ ou $z_i$ deve estar em $T$ para cada $i$, o que estabelece a codificação para o valor-verdade de $x_i$ na atribuição que satisfaz a fórmula. Cada posição de cláusula contém um certo valor no alvo $t$, o que impõe um requisito no subconjunto $T$: provamos que esse requisito é o mesmo que aquele da cláusula correspondente — a saber, que a um dos literais nessa cláusula é atribuído VERDADEIRO.

*Prova.* Já sabemos que $SOMA\text{-}SUBC \in NP$, portanto agora mostramos que $3SAT \leq_p SOMA\text{-}SUBC$.

Seja $\phi$ uma fórmula booleana com as variáveis $x_1,\ldots,x_l$ e as cláusulas $c_1,\ldots,c_k$. A redução converte $\phi$ para uma instância do problema SOMA-SUBC $\langle S,t\rangle$, na qual os elementos de $S$ e o número $t$ são as linhas da tabela abaixo, expressos em notação decimal ordinária. As linhas acima da linha dupla são rotuladas $y_1,z_1,y_2,z_2,\ldots,y_l,z_l$ e $g_1,h_1,g_2,h_2,\ldots,g_k,h_k$ e compreendem os elementos de $S$. A linha abaixo da linha dupla é $t$.

$S$ contém um par de números, $y_i,z_i$, para cada variável $x_i$ em $\phi$. A representação decimal desses números está dada em duas partes: a parte da esquerda compreende um 1 seguido de $l-i$ 0s; a parte da direita contém um dígito para cada cláusula, onde o $j$-ésimo dígito de $y_i$ é 1 se a cláusula $c_j$ contém o literal $x_i$ e o $j$-ésimo dígito de $z_i$ é 1 se a cláusula $c_j$ contém o literal $\overline{x_i}$ (dígitos não especificados são 0).

Adicionalmente, $S$ contém um par de números, $g_j,h_j$, para cada cláusula $c_j$ — esses dois números são iguais e consistem de um 1 seguido por $k-j$ 0s. Finalmente, o número alvo $t$, na linha inferior da tabela, consiste de $l$ 1s seguidos por $k$ 3s.

$$\begin{array}{r|cccc|cccc}
 & 1 & 2 & \cdots & l & c_1 & c_2 & \cdots & c_k \\\hline
y_1 & 1 & 0 & \cdots & 0 & 1 & 0 & \cdots & 0 \\
z_1 & 1 & 0 & \cdots & 0 & 0 & 0 & \cdots & 0 \\
y_2 &  & 1 & \cdots & 0 & 0 & 1 & \cdots & 0 \\
z_2 &  & 1 & \cdots & 0 & 1 & 0 & \cdots & 0 \\
\vdots &  &  & \ddots & \vdots & \vdots &  &  & \vdots \\
y_l &  &  &  & 1 & 0 & 0 & \cdots & 0 \\
z_l &  &  &  & 1 & 0 & 0 & \cdots & 0 \\\hline
g_1 &  &  &  &  & 1 & 0 & \cdots & 0 \\
h_1 &  &  &  &  & 1 & 0 & \cdots & 0 \\
g_2 &  &  &  &  &  & 1 & \cdots & 0 \\
h_2 &  &  &  &  &  & 1 & \cdots & 0 \\
\vdots &  &  &  &  &  &  & \ddots & \vdots \\
g_k &  &  &  &  &  &  &  & 1 \\
h_k &  &  &  &  &  &  &  & 1 \\\hline
t & 1 & 1 & \cdots & 1 & 3 & 3 & \cdots & 3
\end{array}$$

**Por que a construção funciona.** $\phi$ é satisfazível sse algum subconjunto de $S$ soma $t$.

($\Rightarrow$) Suponha $\phi$ satisfazível. Construímos um subconjunto de $S$: selecionamos $y_i$ se $x_i$ é atribuído VERDADEIRO na atribuição que satisfaz a fórmula, ou $z_i$ se $x_i$ é FALSO. Somando o que foi selecionado até então, obtemos um 1 em cada um dos primeiros $l$ dígitos (pois selecionamos ou $y_i$ ou $z_i$ para cada $i$). Além disso, cada um dos últimos $k$ dígitos é um número entre 1 e 3, porque cada cláusula é satisfeita e, portanto, contém entre 1 e 3 literais verdadeiros. Selecionamos ainda uma quantidade suficiente dos números $g$ e $h$ para trazer cada um dos últimos $k$ dígitos a 3 — atingindo o alvo $t$.

($\Leftarrow$) Suponha que um subconjunto de $S$ tenha $t$ como soma. Primeiro, todos os dígitos de membros de $S$ são 0 ou 1; além disso, cada coluna da tabela contém no máximo cinco 1s — logo nunca ocorre um "vai-um" para a próxima coluna quando um subconjunto de $S$ é somado. Para obter um 1 em cada uma das $l$ primeiras colunas, o subconjunto deve ter $y_i$ ou $z_i$ para cada $i$, mas não ambos. Construímos a atribuição: se o subconjunto contém $y_i$, atribuímos VERDADEIRO a $x_i$; caso contrário, FALSO. Essa atribuição deve satisfazer $\phi$, porque em cada uma das $k$ colunas finais a soma é sempre 3: na coluna $c_j$, podem vir no máximo 2 de $g_j$ e $h_j$ — logo, pelo menos 1 nessa coluna deve vir de algum $y_i$ ou $z_i$ do subconjunto. Se for $y_i$, então $x_i$ aparece em $c_j$ e é atribuído VERDADEIRO, satisfazendo $c_j$; se for $z_i$, então $\overline{x_i}$ ocorre em $c_j$ e $x_i$ é atribuído FALSO, satisfazendo $c_j$ também. Portanto, $\phi$ é satisfazível.

A tabela tem tamanho em torno de $(k+l)^2$, e cada entrada pode ser facilmente calculada para qualquer $\phi$ — assim, o tempo total da redução é $O(n^2)$.

??? note "Fotos do livro-texto (prova completa de SOMA-SUBC NP-completo via redução de 3SAT)"
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20291.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20292.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20293.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20294.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20295.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20296.webp)
    ![image.png](../../../assets/faculdade/periodo4/informatica-teorica/image%20297.webp)

!!! tip "O quadro geral"
    Centenas de problemas práticos — escalonamento, roteamento, alocação de recursos, design de circuitos — já foram mostrados NP-completos. Na prática, isso significa que, para esses problemas, não se busca mais um algoritmo exato e eficiente para o caso geral, e sim heurísticas, aproximações, ou algoritmos exatos para casos especiais restritos.
