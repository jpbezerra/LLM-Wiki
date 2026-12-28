# BUSCA E BUSCA ADVERSARIAL

## Resolução de Problemas de Busca

A resolução de problemas em IA é o processo de encontrar uma sequência de ações que leve de um estado inicial a um estado objetivo desejado. A formulação precisa do problema é o primeiro passo crítico — e costuma ser subestimada.

### Componentes de um problema de busca

Um problema de busca é formalmente definido por quatro componentes essenciais:

- **Espaço de Estados**: o conjunto de todos os estados alcançáveis a partir do estado inicial através de qualquer sequência de ações. Pode ser visualizado como um grafo onde os nós são estados e as arestas são ações.
- **Estado Inicial**: o estado em que o agente se encontra antes de realizar qualquer ação.
- **Ações (Operadores)**: o conjunto de operações disponíveis ao agente que causam uma transição de estado.
- **Teste de Término (Objetivo)**: uma condição que determina se um estado é o estado objetivo — podendo ser específico ou uma propriedade abstrata.

### Custo e solução

- **Custo do caminho**: uma função numérica que atribui um custo a cada caminho, geralmente a soma dos custos das ações individuais ao longo dele. Funções de custo diferentes podem levar a soluções ótimas diferentes.
- **Solução**: uma sequência de ações (caminho) que leva do estado inicial a um estado que satisfaz o teste de término.
- **Custo total**: envolve o custo de busca (tempo e memória gastos para *encontrar* a solução) somado ao custo do caminho (custo para *executar* a solução encontrada). Existe um trade-off entre encontrar a solução ótima e o esforço computacional gasto para achá-la.

### Processo de busca

É o processo computacional que explora o espaço de estados para encontrar a solução, através da construção de uma árvore de busca sobreposta ao espaço de estados. A distinção crucial é entre os nós já explorados e a **fronteira** — a lista de nós a serem expandidos; inicialmente, a fronteira contém apenas o estado inicial.

**Algoritmo de Geração e Teste:**

1. Selecionar o primeiro nó (estado) da fronteira. Se a fronteira estiver vazia, o algoritmo termina com falha.
2. Testar se o nó selecionado é um estado objetivo. Se sim, retorná-lo (a busca termina com sucesso).
3. Gerar um novo conjunto de estados aplicando as ações disponíveis ao estado selecionado.
4. Inserir os nós gerados na fronteira, de acordo com a estratégia de busca usada, e voltar ao passo 1.

Na implementação, o espaço de estados pode ser representado como uma árvore onde estados são nós e operações são arcos. Os nós da estrutura de dados da busca contêm mais informação que o estado puro — eles possuem três componentes: o **estado** (configuração correspondente ao nó), a **lista de estados** daquele caminho até aqui, e o **custo do nó desde a raiz** $g(n)$. O pseudocódigo genérico (parametrizado por uma `Função-Insere`, que controla a ordem de inserção de nós na fronteira) é:

```
função Busca-Genérica (problema formulado, Função-Insere)
    retorna uma solução ou falha
    fronteira ← Estado-Inicial(problema)
    loop do
        se fronteira está vazia então retorna falha
        nó ← Remove-Primeiro(fronteira)
        se Teste-Término(problema, nó) tiver sucesso
            então retorna nó
        fronteira ← Função-Insere(fronteira, Ações(nó))
    end
```

??? note "Imagem de referência (pseudocódigo da Busca-Genérica)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20208.webp)

### Métodos de busca

#### Critérios de avaliação

Toda estratégia de busca é julgada por quatro critérios:

- **Completude**: a estratégia sempre encontra uma solução quando ela existe?
- **Qualidade (Otimalidade)**: a estratégia encontra a solução de menor custo de caminho, quando existem soluções?
- **Custo do tempo**: quanto tempo se gasta para encontrar a primeira solução?
- **Custo de memória**: quanta memória é necessária para realizar a busca?

#### Busca exaustiva (cega, não informada)

Esses algoritmos não possuem nenhuma informação sobre o quão próximo um estado está do objetivo — eles apenas sabem gerar sucessores e testar o objetivo.

**BFS (Busca em Largura)**: expande o nó mais raso da fronteira — implementada por `Busca-Genérica(problema, Insere-no-Fim)`.

??? note "Imagem de referência (pseudocódigo e ordem de expansão da BFS)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20209.webp)

A fronteira é implementada como uma fila (FIFO), e a ordem de expansão segue Raiz → Nível 1 → Nível 2 → ... É **completa** (encontra a solução se ela existir e o fator de ramificação for finito) e **ótima apenas se todos os custos das ações forem iguais** — garantindo, nesse caso, encontrar a solução com o menor número de passos.

**Busca de Custo Uniforme**: expande o nó com o menor custo de caminho acumulado $g(n)$ na fronteira — implementada por `Busca-Genérica(problema, Insere-Ordem-Crescente)`. Por exemplo, para viajar da cidade S à cidade G com três rotas possíveis (via A, custo 11; via B, custo 10; via C, custo 15), o algoritmo expande os nós em ordem crescente de custo acumulado até encontrar a rota mais barata.

??? note "Imagem de referência (pseudocódigo e exemplo de busca de custo uniforme entre cidades S e G)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20210.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20211.webp)

Ao contrário da BFS, ela leva em conta custos de arestas variados. É ótima desde que os custos das ações sejam não negativos ($g$ nunca decresce ao longo de um caminho) — se houvesse custos negativos, o algoritmo precisaria explorar exaustivamente para garantir que um caminho longo não se tornasse barato subitamente.

**DFS (Busca em Profundidade)**: expande o nó no nível mais profundo da árvore atual. Note que o "nó terminal" (o último nó expandido em um ramo, por exemplo por atingir o limite de profundidade) não é necessariamente o estado final/objetivo buscado.

??? note "Imagem de referência (árvores ilustrando nós terminais do DFS)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20212.webp)

A fronteira é uma pilha (LIFO), o que faz do DFS um algoritmo muito eficiente em memória ($O(b \cdot m)$, onde $b$ é o fator de ramificação e $m$ a profundidade máxima), pois armazena apenas o caminho atual e os irmãos dos nós nesse caminho. Em contrapartida, **não é completo** (pode entrar em loops infinitos ou descer caminhos infinitos sem solução) e **não é ótimo** (pode encontrar uma solução longa antes de uma curta).

#### Busca heurística (informada)

Utiliza conhecimento específico do problema para estimar qual nó é mais promissor, tornando a busca mais eficiente. A base dessa abordagem é a **função heurística** $h(n)$, que estima o custo do caminho mais barato do nó $n$ até o objetivo. Uma heurística é **admissível** se nunca superestima o custo real para atingir o objetivo.

**Busca Gulosa (*Greedy*)**: expande o nó que parece estar mais próximo do objetivo — ou seja, minimiza $h(n)$. O exemplo clássico (AIMA) é o mapa da Romênia, onde a heurística $h(n)$ é a distância em linha reta de cada cidade até Bucareste (ex: Arad=366, Sibiu=253, Fagaras=178, Rimnicu=193, Oradea=380, Bucareste=0).

??? note "Imagem de referência (mapa da Romênia com distâncias e tabela de heurísticas até Bucareste)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20213.webp)

Partindo de Arad, a Busca Gulosa sempre escolhe o filho com menor $h$: expande Sibiu ($h=253$) em vez de Timisoara ($h=329$) ou Zerind ($h=374$); a partir de Sibiu, expande Fagaras ($h=178$); e a partir de Fagaras, expande Bucharest ($h=0$), terminando a busca.

??? note "Imagem de referência (árvore de busca da Busca Gulosa no exemplo da Romênia)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20214.webp)

É semelhante ao DFS no sentido de seguir um único caminho promissor. **Não é ótima** (pode cair em mínimos locais ou escolher caminhos que parecem curtos, mas não são, no total) e **não é completa** (sujeita a loops). O custo de tempo e memória é $O(b^d)$, pois guarda todos os nós expandidos na memória.

**Algoritmo A\* (A-Star)**: o algoritmo de busca mais popular, combinando a robustez da busca de custo uniforme ($g$) com a eficiência da busca gulosa ($h$). No mesmo exemplo da Romênia (reaproveitando o mapa e a tabela de heurísticas apresentados acima), o A* usa $f(n) = g(n) + h(n)$ — por exemplo, em Sibiu, $f = g(140) + h(253) = 393$; em Rimnicu, $f = g(220) + h(193) = 413$ — explorando os nós na ordem de menor $f$ total até alcançar Bucharest com o caminho de fato mais curto, e não apenas o que "parece" mais próximo.

??? note "Imagem de referência (mapa/tabela de heurísticas reaproveitados e árvore de busca do A*, com valores de f = g + h)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20213.webp)

    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20215.webp)

A função de avaliação é $f(n) = g(n) + h(n)$, onde $g(n)$ é o custo real do início até $n$, $h(n)$ é o custo estimado de $n$ até o objetivo, e $f(n)$ é o custo total estimado da solução passando por $n$.

!!! tip "Admissibilidade garante otimalidade"
    Se $h(n)$ for admissível, o A\* é **ótimo e completo**, pois $f(n)$ é admissível também — $f$ nunca superestima o custo real da melhor solução através de $n$, já que $g$ guarda o valor exato do caminho já percorrido. O A\* expande o menor número de nós necessário entre os algoritmos que usam a mesma heurística, explorando apenas nós onde $f(n) \leq C^*$ (o custo da solução ótima).

**Construção e aprendizado de heurísticas**: a eficiência do A\* depende diretamente da qualidade da heurística $h(n)$ — quanto mais próxima do custo real, mais direta é a busca. Formalmente, uma heurística é admissível se $0 \leq h(n) \leq h^*(n)$, onde $h^*(n)$ é o custo real do caminho ótimo de $n$ até o objetivo. Se $h(n)$ superestimar o custo real, o algoritmo pode achar que um caminho promissor é muito caro e escolher um caminho pior, perdendo a otimalidade. Se $h(n) = 0$ para todo $n$, o A\* se degenera na própria Busca de Custo Uniforme.

**Dominância**: se, para todo nó $n$ de um grafo, $h_2(n) \geq h_1(n)$, dizemos que $h_2$ **domina** $h_1$. O A\* usando $h_2$ (a heurística dominante) expandirá menos nós do que usando $h_1$, pois $h_2$ guia a busca de forma mais estreita em direção ao objetivo, descartando caminhos inúteis mais cedo. O limite perfeito é quando $h(n)$ é exatamente igual ao custo real — nesse caso a busca vai direto ao objetivo, sem erros.

**Estratégias para criar heurísticas:**

- **Relaxamento do problema**: uma forma de inventar heurísticas admissíveis é relaxar as restrições do problema original — o custo da solução exata para o problema relaxado é uma boa heurística para o problema original. No exemplo do jogo dos 8 números, o operador original diz que "um número pode mover-se de A para B se A é adjacente a B **e** B está vazio" (busca exaustiva $\approx 3^{22}$ estados possíveis). Relaxando essa restrição, obtêm-se operadores mais permissivos: (1) "um número pode mover-se de A para B se A é adjacente a B" (heurística $h_2$); (2) "um número pode mover-se de A para B se B está vazio"; (3) "um número pode mover-se de A para B" sem restrição alguma (heurística $h_1$).

    ??? note "Imagem de referência (operadores relaxados do jogo dos 8 números)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20216.webp)

    Duas heurísticas derivadas desses relaxamentos: $h_1$ = número de elementos fora do lugar (ex: $h_1=7$); $h_2$ = soma das distâncias de cada número à posição final (ex: $h_2 = 2+3+3+2+4+2+0+2=18$), comparando o estado inicial ao estado objetivo.

    ??? note "Imagem de referência (estado inicial e objetivo do jogo dos 8 números, com cálculo de h1 e h2)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20217.webp)

- **Heurística composta (maximização)**: se há várias heurísticas admissíveis e nenhuma domina as outras em todos os estados, pode-se criar uma super-heurística escolhendo o valor máximo entre elas a cada passo:

    $$h(n) = \max(h_1(n), h_2(n), \dots, h_m(n))$$

    ??? note "Imagem de referência (fórmula da heurística composta por maximização)"
        ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20218.webp)

    Como todas são admissíveis, o máximo entre elas também será admissível, e dominará todas as individuais.

- **Aprendizagem de Máquina para heurísticas**: quando não é possível definir $h(n)$ analiticamente, usam-se métodos de aprendizado indutivo. Primeiro, gera-se dados resolvendo muitos problemas de exemplo (talvez usando busca cega ou reversa) para coletar pares (estado, custo real); depois, um algoritmo de aprendizado supervisionado treina sobre esses dados para aprender uma função $\hat{h}(n)$ que prevê o custo. A conexão com redes neurais é direta: o objetivo do aprendizado supervisionado é aproximar uma função desconhecida a partir de exemplos — nesse caso, a rede seria treinada para aproximar a função de custo real $h^*(n)$, usando as características do estado como entrada e o custo real como saída desejada.

## Busca Adversarial

Trata de ambientes com múltiplos agentes competindo entre si — jogos.

### Agentes autônomos em ambientes competitivos

Um agente deve ser capaz de tomar decisões para alcançar um objetivo em um ambiente. Em problemas de busca simples, o agente sabe o efeito exato de suas ações: se ele planeja ir do estado $S_i$ para $S_f$, assume que chegará lá. A busca adversarial introduz um elemento crítico de incerteza: o **oponente**. O agente não tem controle sobre as ações do outro agente, portanto o planejamento não pode ser uma sequência fixa de ações, mas sim uma **estratégia** que especifica qual ação tomar em resposta a qualquer movimento possível do oponente.

### Jogos

Jogos são abstrações de situações de conflito. A IA clássica foca em um subconjunto específico de jogos para manter a tratabilidade computacional:

- **Two-Player**: geralmente chamados de MAX (o agente) e MIN (o oponente).
- **Turn-taking**: os jogadores jogam alternadamente.
- **Zero-sum**: o ganho de um é exatamente a perda do outro.
- **Informação perfeita**: o ambiente é totalmente observável.

A complexidade dos jogos é imensa — no xadrez, por exemplo, o número de estados possíveis é astronômico, tornando impossível a busca exaustiva até o fim do jogo na maioria dos casos.

Um problema de busca adversarial é formalmente definido por:

- **Estado Inicial**: configuração inicial do tabuleiro e indicação de quem joga primeiro.
- **Operadores**: as jogadas legais disponíveis em um determinado estado.
- **Estado Final**: condições que determinam o fim do jogo.
- **Função de Utilidade (Payoff)**: valor numérico atribuído aos estados terminais.

O objetivo do agente pode ser formalizado como o aprendizado de uma função alvo $V: \text{Board} \to \mathbb{R}$, que mapeia qualquer estado do tabuleiro para um valor real: se o estado $b$ é final e vitorioso, $V(b) = 100$; se é derrota, $V(b) = -100$; para estados intermediários, $V(b)$ deve refletir a probabilidade de vitória assumindo um jogo ótimo de ambos os lados.

### Algoritmo Minimax

É a base da tomada de decisão em jogos de soma zero. A premissa central é: "eu jogo para maximizar minha pontuação, assumindo que meu oponente jogará para minimizá-la".

**Funcionamento**: o algoritmo realiza uma busca em profundidade na árvore de jogo, gerando-a até os estados terminais (ou até um limite de profundidade), aplica a função de utilidade nas folhas, e propaga os valores para cima (*backtracking*) — se o nível é de MAX (minha vez), o valor do nó é o máximo dos valores dos filhos; se é de MIN (vez do oponente), é o mínimo.

O valor Minimax de um nó é definido recursivamente:

- $\text{Minimax-Value}(n) = \text{Utility}(n)$ se $n$ é terminal.
- $\text{Minimax-Value}(n) = \max(\text{sucessores})$ se $n$ é um nó MAX.
- $\text{Minimax-Value}(n) = \min(\text{sucessores})$ se $n$ é um nó MIN.

O algoritmo é **ótimo** (encontra a melhor estratégia, assumindo que o oponente também joga de forma ótima) e **completo** (encontra a solução se ela existir). No entanto, sua complexidade é $O(b^m)$, onde $b$ é o fator de ramificação e $m$ a profundidade máxima da árvore — impraticável para jogos reais como o xadrez.

### Otimizações do Minimax

Como a busca completa é impossível em jogos complexos, usam-se duas técnicas principais para tornar o problema tratável:

**Alpha-Beta Pruning**: melhora a eficiência do Minimax sem alterar o resultado final. A ideia é parar de avaliar um ramo da árvore assim que se prova que ele é pior do que uma opção já examinada anteriormente.

- **Alfa ($\alpha$)**: o valor da melhor escolha (mais alta) que o jogador MAX já encontrou ao longo do caminho ou acima dele.
- **Beta ($\beta$)**: o valor da melhor escolha (mais baixa) que o jogador MIN já encontrou.
- **Corte**: se em algum ponto $\alpha \geq \beta$, o jogador atual não precisa considerar mais aquele ramo, pois já existe a garantia de que aquela linha de jogo não será escolhida (nem pelo próprio jogador, nem pelo oponente).

**Função de Avaliação Heurística**: em vez de buscar até o fim do jogo, a busca é cortada em uma profundidade $d$ limitada. Como não temos a utilidade real (vitória/derrota) nesses nós intermediários, usa-se uma **função de avaliação** (ou heurística) para estimar a "bondade" do estado — basicamente uma função $\hat{V}(b)$ que aproxima a função real $V(b)$. Uma forma comum é a combinação linear de características do tabuleiro:

$$\hat{V}(b) = w_0 + w_1x_1 + w_2x_2 + \dots + w_nx_n$$

??? note "Imagem de referência (fórmula da função de avaliação heurística linear)"
    ![image.png](../../../assets/faculdade/periodo5/aprendizagem-de-maquina-e-ciencia-de-dados/image%20219.webp)

Onde $x_i$ são características e $w_i$ são pesos que indicam a importância de cada feature. Esses pesos podem ser aprendidos automaticamente — por exemplo, usando o algoritmo LMS (*Least Mean Squares*) para ajustá-los jogando partidas contra si mesmo e minimizando o erro entre a avaliação estimada e o resultado real do jogo.
