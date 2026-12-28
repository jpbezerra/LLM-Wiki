# INTRODUÇÃO, ABSTRAÇÃO E DESEMPENHO

Um **computador** é formado pela combinação de **hardware** (HW) — a parte física da máquina, como chips, monitores e teclado — e **software** (SW) — os programas e dados que rodam sobre esse hardware, como sistemas operacionais, compiladores e editores de texto. Nenhum dos dois é útil isoladamente: o hardware sem software não sabe o que fazer, e o software sem hardware não tem onde executar.

## Classes de computadores

Computadores modernos se dividem, grosso modo, em três grandes classes, cada uma otimizada para um conjunto diferente de restrições:

| Classe | Características | Prioridades de projeto |
|---|---|---|
| **Desktop** | Computador pessoal de desempenho genérico. | Bom desempenho a baixo custo; flexibilidade, versatilidade e conectividade. |
| **Servidores** | Executam aplicações mais complexas, atendendo muitos usuários simultaneamente; inclui a classe dos supercomputadores. | Grande poder de armazenamento e processamento. |
| **Embarcados** | Sistemas de computação integrados a dispositivos maiores (celulares, carros, televisões) com forte integração com o hardware. | Robustez (usados em aplicações críticas); otimizados para bom desempenho com custo e energia reduzidos. |

## Arquitetura x Organização

Um ponto central para estudar computadores é distinguir dois níveis de descrição que, no dia a dia, costumam ser confundidos:

!!! note "Arquitetura"
    Refere-se aos atributos do sistema **visíveis ao programador**, que têm impacto direto na execução lógica de um programa — o conjunto de instruções (ISA), os modos de endereçamento e as estruturas de dados que o hardware suporta.

!!! note "Organização"
    Refere-se à **implementação física**: como os componentes de hardware estão estruturados e conectados para cumprir a arquitetura — a estrutura interna, os detalhes físicos (circuitos, pipeline, cache, ALU etc.) e a eficiência prática dessa implementação.

Uma consequência importante dessa distinção é que **uma arquitetura pode sobreviver por décadas**, mesmo enquanto a organização que a implementa muda completamente com a evolução da tecnologia — é o caso, por exemplo, da arquitetura x86, cuja ISA se mantém compatível há muitos anos, apesar de suas implementações internas terem mudado radicalmente.

### Estilos de design para arquiteturas de ISA

Dentro da arquitetura, um ponto central é o estilo do **conjunto de instruções (ISA)**, que tradicionalmente se divide em duas grandes filosofias:

| | RISC (*Reduced Instruction Set Computer*) | CISC (*Complex Instruction Set Computer*) |
|---|---|---|
| **Filosofia** | Conjunto reduzido e simplificado de instruções. | Conjunto de instruções complexo, com operações elaboradas. |
| **Tamanho/duração das instruções** | Geralmente do mesmo tamanho, executadas em um único ciclo de clock. | Instruções podem variar em tamanho e duração. |
| **Hardware** | Simples; compensa com otimizações de software (compilador). | Complexo, para decodificar e executar instruções elaboradas. |
| **Exemplo** | MIPS | Intel x86 |

### Modos de endereçamento

Os **modos de endereçamento** dizem respeito a como a CPU identifica o endereço dos dados necessários para uma instrução — são parte da arquitetura do conjunto de instruções (ISA) e determinam a lógica para localizar dados na memória ou em registradores durante a execução.

| Modo | Como funciona | Uso típico |
|---|---|---|
| **Imediato** | O operando está diretamente embutido na instrução. | Simples e rápido, mas limitado pelo tamanho do campo de operando; usado quando o dado é conhecido no momento da codificação (constantes). |
| **Direto** | O endereço efetivo é especificado diretamente na instrução. | Acessar posições de memória específicas, em sistemas com memória mapeada diretamente. |
| **Indireto** | O endereço efetivo é obtido a partir do conteúdo de um registrador ou posição de memória que contém o endereço do operando. | Acesso a matrizes ou listas encadeadas. |
| **Por registrador** | A instrução especifica diretamente o registrador que contém o dado. | Operações aritméticas/lógicas entre valores já em registradores. |
| **Base + deslocamento** | O endereço efetivo é calculado somando um offset a um registrador base. | Acessar arrays ou elementos na memória. |
| **Indexado** | O endereço do operando é calculado somando o valor de um registrador de índice a um deslocamento constante. | Acesso a elementos em arrays/matrizes, navegação em estruturas de dados. |
| **Relativo** | O endereço é calculado com base no valor atual do *program counter*. | Usado principalmente em branches (desvios condicionais: `beq`, `bne` etc.). |
| **Por pilha (stack)** | Os dados são manipulados diretamente na pilha. | Gerenciamento de variáveis locais. |
| **Implícito** | Os operandos estão implícitos, não especificados diretamente. | Operações aritméticas e de controle em arquiteturas complexas. |
| **Pseudo-direto** | Caso especial de endereçamento implícito, em que parte do endereço é fornecida diretamente e outra parte é derivada do program counter. | Instruções de salto incondicional. |

!!! example "Exemplos em Assembly (MIPS/x86)"
    **Imediato**
    ```nasm
    addi $to, $zero, 10 ; adicionando 10 em $t0
    ; o 10 é diretamente fornecido na instrução
    ```

    **Direto**
    ```nasm
    lw $t0, 0x10010000
    ; carrega o valor na memória no endereço absoluto
    ; 0x10010000 em $t0
    ```

    **Indireto**
    ```nasm
    mov eax, [ebx]
    ; o conteúdo do registrador ebx é tratado como o endereço,
    ; e o valor armazenado nesse endereço é movido para eax
    ```

    **Por registrador**
    ```nasm
    add $t0, $t1, $t2 ; $t0 = $t1 + $t2
    ; especifica os registradores $t1 e $t2
    ```

    **Base + deslocamento**
    ```nasm
    lw $t0 , 4($t1)
    ; carrega a memória a partir do endereço $t1 + 4
    ```

    **Indexado**
    ```nasm
    mov eax, [ebx + esi*4]
    ; Acessa o endereço `ebx` somado ao índice `esi`
    ; multiplicado por 4
    ; (tamanho de um elemento, no caso de um array de inteiros)
    ```

    **Relativo**
    ```nasm
    beq $t0, $t1, label
    ; se $t0 == $t1, desvia para "label"
    ```

    **Por pilha**
    ```nasm
    push eax  ; Armazena o valor de `eax` no topo da pilha
    pop ebx
    ; Recupera o valor do topo da pilha para `ebx`
    ; o valor é retirado da pilha
    ```

    **Implícito**
    ```nasm
    mul ebx
    ; Multiplica o valor em `ebx` pelo valor em `eax`
    ; o resultado é armazenado implicitamente em `eax`
    ```

    **Pseudo-direto**
    ```nasm
    j 0x00400000
    ; salta para o endereço pseudo-direto
    ; especificado
    ```

## Modelo de um computador

Independentemente da classe, todo computador segue, em essência, o mesmo modelo de componentes interconectados: CPU, memória principal, armazenamento secundário (disco rígido, CD/DVD, pen drive etc.) e dispositivos de entrada/saída, todos ligados por um canal de comunicação comum (o **barramento**).

??? note "Foto do quadro (modelo de componentes de um computador)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image.webp)

### CPU

A **CPU** (*Central Processing Unit*, Unidade Central de Processamento) é o "cérebro" do computador, implementado fisicamente em um chip (microprocessador). De forma contínua, a CPU realiza três operações básicas, em ciclo: **Busca** (busca a instrução na memória principal) → **Decodifica** (determina o que é a instrução) → **Executa** (processa a instrução) → volta a buscar a próxima instrução.

??? note "Foto do slide (ciclo busca-decodifica-executa)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%201.webp)

A CPU é composta internamente por três unidades principais:

- **Unidade de Controle (CU)** — coordena e gerencia a execução das instruções: interpreta as instruções do programa e envia sinais de controle para as demais partes da CPU e para os dispositivos do sistema. É responsável por decodificar as instruções, controlar o fluxo de dados entre registradores, ALU e memória, e coordenar a execução do programa como um todo.
- **Unidade Lógica e Aritmética (ALU)** — realiza operações aritméticas e lógicas: cálculos matemáticos e comparações lógicas.
- **Registradores** — pequenas áreas de memória de alta velocidade, usadas para armazenar dados temporários e intermediários durante a execução dos programas. Servem para armazenar resultados de cálculos da ALU, endereços de memória ou instruções em processo de execução, e se integram ao *program counter* (que mantém o endereço da próxima instrução a executar); registradores de propósito geral armazenam operandos de instruções.

??? note "Foto do slide (unidades internas da CPU)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%202.webp)

A CPU busca programas e dados residentes na memória, e armazena dados de volta na memória, continuamente.

#### Cache

A **cache** é um tipo de memória de alta velocidade, usada para armazenar temporariamente dados e instruções que o processador acessa com frequência, com a função de reduzir o tempo necessário para acessar dados na memória principal. Funciona como uma camada intermediária entre o processador e a memória principal, armazenando dados acessados frequentemente ou recentemente. Quando a CPU precisa de um dado, ela primeiro busca na cache (**cache hit**) e, só se não o encontrar lá, busca na memória principal (**cache miss**).

A cache é organizada em níveis, cada um com um trade-off diferente entre velocidade e capacidade:

| Nível | Localização | Velocidade | Capacidade típica | Observação |
|---|---|---|---|---|
| **L1** | Dentro do núcleo da CPU | Muito rápida | 16 KB – 128 KB | Dividida em cache de dados e cache de instruções. |
| **L2** | Dentro ou próxima do núcleo | Mais lenta que L1 | 256 KB – alguns MB | Armazena dados acessados com menor frequência que os da L1. |
| **L3** | Compartilhada entre todos os núcleos | Mais lenta que L2 | Vários MB | Serve como camada de suporte para as caches L1 e L2. |

!!! note "Processadores multicore"
    São aqueles em que há mais de um núcleo (CPU) no mesmo chip, cada um podendo executar instruções de forma independente e simultânea.

### Memória principal (RAM)

A **memória principal (RAM)** armazena os programas e dados que estão sendo usados ativamente pela CPU. É mais rápida que as memórias secundárias, porém mais volátil (perde os dados quando falta energia) e mais cara por byte armazenado.

#### SRAM x DRAM

Ambas são tipos de memória volátil (RAM) — ou seja, perdem os dados quando não há energia — mas com implementações físicas e trade-offs bem diferentes:

| | SRAM (*Static RAM*) | DRAM (*Dynamic RAM*) |
|---|---|---|
| **Armazenamento de um bit** | Um flip-flop de transistores. | Um capacitor, controlado por um transistor. |
| **Necessidade de atualização** | Não precisa ser atualizada — mantém os dados enquanto houver energia. | Precisa ser constantemente atualizada (*refresh*), pois os capacitores perdem carga com o tempo. |
| **Velocidade e custo** | Extremamente rápida; mais cara; baixo consumo de energia durante a operação. | Mais lenta; consome mais energia; mais barata. |
| **Uso típico** | Memória cache (L1, L2, L3) e registradores internos de alta performance. | Memória principal (RAM) de computadores e dispositivos móveis; buffers em placas de vídeo e sistemas embarcados. |

#### Segmentos da memória RAM

A memória RAM alocada a um programa em execução é organizada, tipicamente, em segmentos com propósitos distintos:

- **Código** — área onde estão armazenadas as instruções executáveis do programa: o código de máquina gerado pelo compilador, que será executado pela CPU. Geralmente é somente leitura, e inclui as instruções de funções e métodos do programa (uso comum em `if`, `while` e chamadas de função).
- **Pilha** — área de memória usada para armazenar dados temporários e estruturas locais, gerenciada automaticamente pelo sistema. Trabalha no estilo **LIFO**, armazenando variáveis locais, endereços de retorno de funções e parâmetros de funções; cresce e diminui conforme as funções são chamadas e retornam. É muito usada em declarações de variáveis locais e em funções recursivas (uso extensivo da pilha). Cresce **para baixo** (para endereços menores), e possui um registrador especial, o *stack pointer*, que aponta para o endereço de memória do topo da pilha.
- **Heap** — área usada para alocar dados dinâmicos durante a execução do programa, com o programador controlando explicitamente a alocação e a liberação (via `malloc`/`free` em C, ou `new`/`delete` em C++, por exemplo). O tamanho pode variar dinamicamente, mas o uso descontrolado pode levar a *memory leaks* (vazamentos de memória). Cresce **para cima** (para endereços maiores), e é tipicamente usada na criação de estruturas como listas, árvores etc.
- **Dados (Data Segment)**:
    - **Dados estáticos** — contêm variáveis globais e estáticas declaradas no programa, cujo tempo de vida é igual ao da execução do programa inteiro.
    - **Dados iniciais e não iniciais** — o **BSS** (*Block Started by Symbol*) armazena variáveis globais e estáticas **não** inicializadas; o **Data Segment** propriamente dito armazena variáveis globais e estáticas **já** inicializadas.

### Armazenamento secundário

São os tipos de memória usados para armazenamento de **longa duração** de dados e programas — ao contrário da RAM, retêm os dados mesmo sem energia.

#### SSD x HD

| | HD (*Hard Disk Drive*) | SSD (*Solid State Drive*) |
|---|---|---|
| **Tecnologia** | Magnética: um braço mecânico com cabeça de leitura/gravação e discos girando em alta velocidade; o braço se move fisicamente para localizar os dados. | Memória flash (chips NAND); não possui partes móveis. |
| **Acesso** | Lento, pois depende de movimento mecânico. | Eletrônico, resultando em maior velocidade e confiabilidade. |
| **Capacidade e custo** | Geralmente alta capacidade e baratos. | Geralmente mais caros, com capacidade inferior ao HD pelo mesmo preço. |

#### SATA x PATA

São padrões de interface usados para conectar dispositivos de armazenamento (HDs, SSDs) à placa-mãe:

- **PATA** (*Parallel Advanced Technology Attachment*) — utiliza transmissão paralela de dados, com vários bits transferidos simultaneamente em diferentes fios. Comum em computadores mais antigos.
- **SATA** (*Serial Advanced Technology Attachment*) — utiliza transmissão serial, enviando dados bit a bit por um único canal. Substituiu o PATA, com velocidade de transferência muito superior.

### Dispositivos de E/S e redes

Os **dispositivos de entrada/saída (E/S)** incluem mouse, teclado, monitor de vídeo, entre outros periféricos pelos quais o computador interage com o mundo externo. As **redes** permitem a comunicação e o compartilhamento de recursos entre computadores:

- **LAN** (*Local Area Network*) — rede Ethernet dentro de um prédio ou empresa.
- **WAN** (*Wide Area Network*) — redes de longa distância, como a própria internet.
- **Wireless Network** — redes sem fio, como Wi-Fi e Bluetooth.

### Exemplos ilustrativos

Exercício de fixação proposto no material original do curso: "Estabeleça um comparativo entre memória principal, secundária e cache quanto ao custo, capacidade de armazenamento e velocidade de acesso."

??? note "Foto do slide (enunciado do exercício)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%203.webp)

A memória principal (RAM) possui, tipicamente, um custo médio por GB, velocidade de acesso alta (dezenas a centenas de ns) e capacidade de armazenamento média (alguns GB). A memória secundária tem custo por GB baixo, velocidade de acesso baixa (alguns ms) e capacidade de armazenamento alta (dezenas de GB a TB). Já a memória cache tem custo por GB alto, velocidade de acesso altíssima (alguns ns) e capacidade baixíssima (KB a alguns MB) — ilustrando a clássica pirâmide de trade-off entre velocidade, custo e capacidade na hierarquia de memória.

Outro exercício de fixação do material original: "Quais os componentes internos a CPU? Qual a finalidade de cada um deles?"

??? note "Foto do slide (enunciado do exercício)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%204.webp)

A Unidade de Controle (CU) controla o fluxo de dados dentro da CPU e entre a CPU e os demais componentes, interpretando e decodificando as instruções; a Unidade Lógica e Aritmética (ALU) realiza as operações lógicas e aritméticas; e os registradores guardam informações e dados temporários durante a execução.

Um terceiro exercício do material original: "Cite e caracterize as três categorias de computadores."

??? note "Foto do slide (enunciado do exercício)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%205.webp)

Reforçando a classificação vista anteriormente: desktops são computadores de uso pessoal com bom custo-benefício; servidores têm alta capacidade de armazenamento e processamento; e sistemas embarcados são computadores especializados, integrados a outros dispositivos.

## Desempenho

Avaliar o desempenho de um computador exige cuidado com a métrica escolhida, já que diferentes métricas capturam aspectos diferentes do problema:

- **Tempo de resposta** — tempo necessário para completar uma tarefa.
- **Throughput** — total de trabalho realizado por unidade de tempo.

Em geral, são necessárias métricas e conjuntos de aplicações (benchmarks) diferentes para fazer comparações justas entre sistemas. Por exemplo:

- **Substituir o processador por um mais rápido** tende a melhorar o throughput, pois mais tarefas são completadas por unidade de tempo.
- **Adicionar mais processadores** não altera o tempo de execução de uma única tarefa, mas permite que mais tarefas sejam executadas simultaneamente (melhorando o throughput); se a demanda já estava muito alta, isso também pode melhorar o tempo de resposta.

### Tempo de resposta e desempenho relativo

A noção de **desempenho** é definida como o inverso do tempo de execução:

$$\text{Performance}_X = \frac{1}{\text{Execution time}_X}$$

Ou seja, quanto menor o tempo de resposta, melhor o desempenho. Se X tem melhor desempenho que Y, então:

$$\text{Performance}_X > \text{Performance}_Y \;\Longrightarrow\; \frac{1}{\text{Execution time}_X} > \frac{1}{\text{Execution time}_Y} \;\Longrightarrow\; \text{Execution time}_Y > \text{Execution time}_X$$

Para comparar o desempenho de diferentes computadores de forma quantitativa, usamos a razão entre seus desempenhos (ou, de forma equivalente, a razão inversa entre seus tempos de execução). Se X é `n` vezes mais rápido que Y:

$$\frac{\text{Performance}_X}{\text{Performance}_Y} = n$$

E, de forma equivalente — se X é `n` vezes mais rápido que Y, então Y tem tempo de resposta `n` vezes maior que X:

$$\frac{\text{Performance}_X}{\text{Performance}_Y} = \frac{\text{Execution time}_Y}{\text{Execution time}_X} = n$$

??? note "Fotos do livro-texto (dedução das fórmulas de desempenho)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%206.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%207.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%208.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%209.webp)

!!! example
    Se um computador A executa um programa em 10s e B executa em 15s, quão mais rápido é A em relação a B?

    ??? note "Foto do slide (enunciado do exercício)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2010.webp)

    Para saber quantas vezes o computador A é mais rápido que o B, calculamos:

    $$
    \frac{\text{Performance}_A}{\text{Performance}_B}
    $$

    O que é equivalente a:

    $$
    \frac{\text{Execution time}_B}{\text{Execution time}_A}
    $$

    Como o tempo de execução de B é 15 s e o de A é 10 s, o resultado é 15/10 = 1,5. Logo, **A é 1,5 vezes mais rápido que B**.

!!! example "Mais exemplos"
    **1.** Exercício: deseja-se comparar o desempenho de dois computadores, M1 e M2. As seguintes medidas foram obtidas:

    | Program | Time on M1 | Time on M2 |
    |---|---|---|
    | 1 | 2.0 seconds | 1.5 seconds |
    | 2 | 5.0 seconds | 10.0 seconds |

    Que computador é mais rápido para cada programa? Quantas vezes mais rápido ele é?

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2011.webp)

    Para o programa 1, o computador 2 é mais rápido: `performance_M2/performance_M1 = tempo_M1/tempo_M2 = 2/1,5 ≈ 1,33` — M2 é 1,33 vezes mais rápido que M1.

    Para o programa 2, o computador 1 é mais rápido: `performance_M1/performance_M2 = tempo_M2/tempo_M1 = 10/5 = 2` — M1 é 2 vezes mais rápido que M2.

    De forma geral (considerando o tempo total somado dos dois programas), o computador 1 é mais rápido: `performance_M1/performance_M2 = tempo_M2/tempo_M1 = 11,5/7 ≈ 1,64` — M1 é, em média, 1,64 vezes mais rápido que M2.

    **2.** Suponha que sabemos que uma aplicação que usa dispositivo móvel pessoal e a nuvem é limitada pelo desempenho da rede. Para as seguintes alterações, indique o que acontece com o throughput e o tempo de resposta (aumenta, diminui ou nada):

    - Um canal extra de rede é adicionado entre o dispositivo móvel e a nuvem, aumentando a vazão da rede e reduzindo o atraso para obter acesso a ela.
    - Mais memória é adicionada ao computador.

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2012.webp)

    Um canal extra de rede diminui o tempo de resposta e aumenta o throughput, pois com mais rede o tempo de resposta é mais curto e mais trabalho é realizado por unidade de tempo. Já adicionar mais memória, nesse cenário, não altera nenhuma das duas variáveis, pois o dispositivo é limitado pelo desempenho da rede (o gargalo não está na memória).

    **3.** O desempenho do computador C é 4 vezes mais rápido que o computador B, que executa uma dada aplicação em 28s. Em quanto tempo o computador C executará a mesma aplicação?

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2013.webp)

    Temos `performance_C/performance_B = 4`, logo `tempo_B/tempo_C = 4`. Como `tempo_B = 28`, então `28/tempo_C = 4`, e portanto `tempo_C = 7` segundos.

### CPU time

O **CPU time** é o tempo gasto pela CPU processando uma determinada tarefa — não inclui o tempo de E/S nem o tempo de execução de outros programas concorrentes. Programas diferentes são afetados de forma diferente pelo desempenho da CPU e do sistema, e o CPU time pode ser dividido em:

- **User CPU Time** — tempo de CPU gasto executando o próprio programa.
- **System CPU Time** — tempo de CPU gasto pelo sistema operacional realizando tarefas em nome do programa.

Além da velocidade bruta do processador, o desempenho de uma aplicação também depende do conjunto de instruções, da escolha da linguagem de implementação e da eficiência do compilador usado.

### Clock do sistema

As operações realizadas pelo processador são controladas por um **clock do sistema**. Normalmente, as operações começam com um pulso de clock: durante cada ciclo de clock, ocorre a transferência de dados e a computação, e o novo estado só é efetivamente atualizado perto do fim do ciclo (logo antes do próximo pulso).

??? note "Foto do livro-texto (pulsos de clock e atualização de estado)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2014.webp)

Em nível básico, a velocidade do processador é ditada pela frequência de pulso produzida pelo clock, medida em ciclos por segundo (**Hertz**, Hz):

- **Período de clock** — tempo entre pulsos (duração de um ciclo), por exemplo 0,25 ns (picossegundos).
- **Taxa de clock (frequência de clock)** — taxa de pulso, por exemplo 1 GHz = 1 bilhão de pulsos por segundo; é o inverso do período de clock.

### CPU time e ciclos de clock

A relação entre ciclos de clock, período de clock e CPU time é dada por:

$$\text{CPU execution time for a program} = \text{CPU clock cycles for a program} \times \text{Clock cycle time}$$

De forma equivalente, usando a taxa de clock em vez do período:

$$\text{CPU execution time for a program} = \frac{\text{CPU clock cycles for a program}}{\text{Clock rate}}$$

??? note "Fotos do livro-texto (fórmulas de CPU time)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2015.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2016.webp)

Essa fórmula mostra que o desempenho pode ser melhorado tanto **reduzindo o número de ciclos de clock** necessários para o programa quanto **aumentando a frequência do clock**.

!!! example
    Um programa executa em 10s em um computador A, cuja freq. de clock é 2GHz. Um arquiteto de computadores deseja construir um computador B, que deverá executar esse mesmo programa em 6 segundos. O projeto observou que um incremento substancial da frequência do clock é possível, mas isso afetará todo o resto do projeto da CPU, levando o computador B a necessitar de 1,2 vezes mais ciclos de clock que o computador A para este programa. Qual deve ser a frequência de clock a ser adotada para se alcançar o objetivo desejado?

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2017.webp)

    O computador B precisa que seu número de ciclos de clock seja 1,2 vezes o de A:

    - Ciclos de clock de A: `10 s (tempo de exec.) × 2 GHz (freq.) = 10 × 2 × 10⁹ = 2 × 10¹⁰`.
    - Logo, os ciclos de clock de B são `2,4 × 10¹⁰`.

    Com o tempo de execução e os ciclos de clock de B em mãos, calculamos sua frequência:

    - Frequência de clock de B: `2,4 × 10¹⁰ / 6 s = 0,4 × 10¹⁰ = 4 × 10⁹`.
    - Logo, **B precisa de uma frequência de clock de 4 GHz**.

### Número de ciclos e número de instruções

A partir da taxa de clock e do tempo de execução, obtemos o número de ciclos; e, a partir do número de ciclos e da CPI (ciclos por instrução), o número de instruções:

$$\text{Number of Cycles} = \text{Clock Rate (Hz)} \times \text{Execution Time (seconds)}$$

$$\text{Number of Instructions} = \frac{\text{Number of Cycles}}{\text{CPI}}$$

??? note "Fotos do livro-texto (fórmulas de ciclos e instruções)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2018.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2019.webp)

### Desempenho de instrução (CPI)

O tempo de execução de um programa depende do número de instruções executadas, algo que a fórmula simples de ciclos de clock da CPU, por si só, não captura. A fórmula completa para o número de ciclos de clock da CPU na execução de um programa é:

$$\text{CPU clock cycles} = \text{Instructions for a program} \times \text{Average clock cycles per instruction}$$

??? note "Foto do livro-texto (fórmula de ciclos de clock da CPU)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2020.webp)

!!! note "CPI"
    **CPI** (*Cycles Per Instruction*) é a média do número de ciclos de todas as instruções executadas em um programa, determinada pelo hardware. Permite comparar diferentes implementações da mesma ISA.

    Sendo o processador controlado por um clock com frequência constante `f`, e `I` o número de instruções de máquina executadas pelo programa, a CPI é dada por:

    $$CPI = \frac{\sum_{i=1}^{n} CPI_i \times I_i}{I}$$

    O número de ciclos pode variar de acordo com o tipo de instrução `i` (load, store, branch, jump etc.). A CPI também pode ser expressa como:

    $$CPI = \frac{\text{CPU clock cycles}}{\text{Instruction count}}$$

    ou, equivalentemente, em função do tempo de execução e do tempo de ciclo de clock:

    $$CPI = \frac{\text{Execution Time}}{\text{Instruction Count} \times \text{Clock Cycle Time}}$$

    ??? note "Fotos do livro-texto (fórmulas de CPI)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2021.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2022.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2023.webp)

### Desempenho de CPU

O tempo de processador necessário para executar um dado programa é dado por:

$$T = I \times CPI \times \tau$$

(em que `I` é o número de instruções, `CPI` os ciclos por instrução e `τ` o tempo de ciclo de clock).

??? note "Foto do livro-texto (fórmula T = I × CPI × τ)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2024.webp)

Com os três fatores que impactam o desempenho do sistema — clock do sistema, CPI e número de instruções — chegamos à equação completa do CPU Time:

$$\text{CPU time} = \text{Instruction count} \times CPI \times \text{Clock cycle time} = \frac{\text{Instruction count} \times CPI}{\text{Clock rate}}$$

??? note "Foto do livro-texto (equação completa do CPU time)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2025.webp)

!!! example
    Suponha duas implementações da mesma ISA: o computador A tem um tempo de ciclo de clock de 250ps e CPI igual a 2 para um dado programa; o computador B tem um tempo de ciclo de clock de 500ps e CPI 1,2 para o mesmo programa. Qual computador é mais rápido para este programa? Quão rápido ele é em relação ao outro?

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2026.webp)

    - `Tempo_A = instr. × 2 × 250 ps = instr. × 500 ps`
    - `Tempo_B = instr. × 1,2 × 500 ps = instr. × 600 ps`

    Dados os tempos de A e B, A é mais rápido, pois seu tempo é `instr. × 500 ps`, enquanto o de B é `instr. × 600 ps`:

    - `performance_A / performance_B = n`
    - `tempo_B / tempo_A = n`
    - `instr. × 600 ps / instr. × 500 ps = 1,2`

    **A é 1,2 vezes mais rápido que B.**

!!! example "Comparando sequências de código"
    Um projetista de compilador está tentando decidir entre duas sequências de código para um dado computador. Os projetistas de HW apresentaram as seguintes informações — CPI de cada classe de instrução:

    | | A | B | C |
    |---|---|---|---|
    | CPI | 1 | 2 | 3 |

    Para uma sentença particular em uma linguagem de alto nível, o projetista do compilador propôs duas sequências de código, com as seguintes quantidades de instruções de cada classe:

    | Code sequence | A | B | C |
    |---|---|---|---|
    | 1 | 2 | 1 | 2 |
    | 2 | 4 | 1 | 1 |

    Qual sequência de código executa mais instruções? Qual será mais rápida? Qual o CPI de cada sequência?

    ??? note "Fotos do slide (enunciado e tabelas)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2027.webp)

    A sequência de código que executa mais instruções é a sequência 2 (executa 6 instruções, contra 5 da sequência 1).

    Número de ciclos de cada sequência (Seq 2 é mais rápida que a 1):

    $$\text{CPU clock cycles} = \sum_{i=1}^{n}(CPI_i \times C_i)$$

    $$\text{CPU clock cycles}_1 = (2 \times 1) + (1 \times 2) + (2 \times 3) = 2 + 2 + 6 = 10 \text{ cycles}$$

    $$\text{CPU clock cycles}_2 = (4 \times 1) + (1 \times 2) + (1 \times 3) = 4 + 2 + 3 = 9 \text{ cycles}$$

    ??? note "Foto do slide (cálculo dos ciclos de cada sequência)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2028.webp)

    No entanto, a sequência 2 precisa de **menos ciclos** no total para completar suas instruções — ou seja, ter mais instruções não implica necessariamente ser mais lenta, pois o CPI de cada instrução pesa no resultado final.

    $$CPI_1 = \frac{\text{CPU clock cycles}_1}{\text{Instruction count}_1} = \frac{10}{5} = 2{,}0$$

    $$CPI_2 = \frac{\text{CPU clock cycles}_2}{\text{Instruction count}_2} = \frac{9}{6} = 1{,}5$$

    ??? note "Foto do slide (cálculo do CPI de cada sequência)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2029.webp)

### IPS, tempo de execução e outras métricas

$$IPS = \frac{\text{Clock Rate (Hz)}}{CPI}$$

Juntando todas essas medidas básicas de desempenho, chegamos à fórmula geral do tempo de execução:

$$\text{Time} = \frac{\text{Seconds}}{\text{Program}} = \frac{\text{Instructions}}{\text{Program}} \times \frac{\text{Clock cycles}}{\text{Instruction}} \times \frac{\text{Seconds}}{\text{Clock cycle}}$$

??? note "Fotos do livro-texto (fórmulas de IPS e tempo de execução)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2030.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2031.webp)

!!! example
    Uma dada aplicação escrita em Java executa em 15s em um processador (desktop). Um novo compilador Java é lançado e requer apenas 60% da quantidade de instruções do compilador anterior. Entretanto, ele aumenta o CPI por 1,1. Quão rápido podemos esperar que a aplicação execute usando o novo compilador?

    a. $\dfrac{15 \times 0.6}{1.1} = 8{,}2$ sec
    b. $15 \times 0.6 \times 1.1 = 9{,}9$ sec
    c. $\dfrac{15 \times 1.1}{0.6} = 27{,}5$ sec

    A resposta correta é a **(b)**: com o compilador antigo, $T_A = I_A \times CPI_A \times \tau$; com o novo, $T_N = 0{,}6\,I_A \times 1{,}1\,CPI_A \times \tau$. Isolando `τ` nas duas equações e substituindo, chega-se a $T_N = T_A \times 0{,}6 \times 1{,}1 = 15 \times 0{,}6 \times 1{,}1 = 9{,}9s$.

    ??? note "Fotos do slide (enunciado e dedução)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2032.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2033.webp)

#### MIPS e MFLOPS

**MIPS** (milhões de instruções por segundo) é uma medida comum de desempenho de processador:

$$Tx\,MIPS = \frac{I}{T \times 10^6} = \frac{f}{CPI \times 10^6}$$

**MFLOPS**, voltada para instruções de ponto flutuante:

$$\text{Taxa MFLOPS} = \frac{\text{Número de operações de ponto flutuante executadas em um programa}}{\text{Tempo de execução} \times 10^6}$$

??? note "Foto do slide (fórmulas de MIPS e MFLOPS)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2034.webp)

Onde `f` é a frequência de clock, `I` é o número de instruções e `T` é o tempo de execução.

!!! example
    Considere um programa que resulta na execução de 2 milhões de instruções em um processador de 400 MHz. O programa consiste em quatro tipos principais de instruções. A mistura de instruções e o CPI para cada tipo de instrução estão na tabela. Qual a taxa MIPS alcançada?

    | Tipo de instrução | CPI | Número de instruções (%) |
    |---|---|---|
    | Aritmética e lógica | 1 | 60% |
    | Load/store com acerto de cache | 2 | 18% |
    | Desvio | 4 | 12% |
    | Referência de memória com falha de cache | 8 | 10% |

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2035.webp)

    Cálculo do CPI médio:

    $$CPI = 0{,}6 + (2 \times 0{,}18) + (4 \times 0{,}12) + (8 \times 0{,}1) = 2{,}24$$

    ??? note "Foto do slide (cálculo do CPI médio)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2036.webp)

    Taxa MIPS:

    $$Tx\,MIPS = \frac{I}{T \times 10^6} = \frac{f}{CPI \times 10^6} = \frac{400 \times 10^6}{2{,}24 \times 10^6} \approx 178$$

    ??? note "Foto do slide (cálculo da taxa MIPS)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2037.webp)

#### Benchmarks

MIPS e MFLOPS podem ser métricas inadequadas para avaliar o desempenho de processadores, principalmente devido às diferenças entre conjuntos de instruções (RISC vs. CISC): a taxa de execução de instruções não é um critério justo para comparar arquiteturas diferentes. Por exemplo, para a instrução de alto nível `A = B + C`, uma arquitetura CISC pode executá-la com uma única instrução (`add mem(B), mem(C), mem(A)`), enquanto uma arquitetura RISC precisa de quatro (`load mem(B), reg(1)`; `load mem(C), reg(2)`; `add reg(1), reg(2), reg(3)`; `store reg(3), mem(A)`) — e, ainda assim, ambas as máquinas podem executar a instrução original em aproximadamente o mesmo tempo. Se esse exemplo fosse representativo, a máquina CISC teria 1 MIPS e a RISC 4 MIPS — mas ambas realizam a mesma atividade de alto nível no mesmo tempo! Além disso, o desempenho de um processador em um dado programa pode não ser útil para prever como ele se comportará em um tipo de aplicação muito diferente. Por isso, a partir de 1980, a medição de desempenho passou a usar um conjunto de programas (**benchmarks**) que representam a carga típica de um trabalho real.

??? note "Fotos do slide (exemplo CISC vs. RISC e motivação para benchmarks)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2038.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2039.webp)

Por isso, usam-se **programas benchmark** — programas de referência, escolhidos para representar cargas de trabalho reais, e executados de fato nos sistemas sendo comparados. As características desejadas de um bom programa benchmark são:

- Ser escrito em uma linguagem de alto nível.
- Representar um tipo particular de estilo de programação.
- Poder ser medido com facilidade.
- Ter ampla distribuição (ser representativo de muitos usos reais).

!!! example
    Quando está executando um programa particular, o computador A atinge 100 MIPS e o B atinge 75 MIPS. Entretanto, A demora 60s para executar o programa ao passo que B leva apenas 45s. Como isso é possível? Qual a porcentagem de instruções a mais que A tem de executar em relação a B?

    ??? note "Fotos do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2040.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2041.webp)

    - Instruções_A = `100 × 10⁶ × 60 = 6.000` milhões.
    - Instruções_B = `75 × 10⁶ × 45 = 3.375` milhões.

    O computador A executa mais instruções que B — isso provavelmente se explica por A e B possuírem arquiteturas diferentes, que implementam instruções de modos diferentes.

    `(6.000 - 3.375) / 3.375 = 0,778 = 77,8%`.

### Lei de Amdahl

Projetistas de sistemas estão constantemente procurando melhorar o desempenho, aperfeiçoando ou mudando projetos. Em todos os casos, é importante observar que o *speedup* obtido em **um** aspecto do projeto **não** resulta, necessariamente, em uma melhoria proporcional no desempenho total do sistema.

!!! warning "Armadilha comum"
    Esperar que a melhoria de um único aspecto de um computador aumente o desempenho geral por uma quantidade proporcional ao tamanho dessa melhoria.

A **Lei de Amdahl** formaliza essa intuição: a possível melhoria de desempenho obtida com uma dada otimização é limitada pelo quanto essa otimização é efetivamente utilizada:

$$\text{TempoExecuçãoApósMelhoria} = \frac{\text{TempoExecuçãoAfetadoPelaMelhoria}}{\text{QtdeMelhoria}} + \text{TempoExecuçãoNãoAfetado}$$

??? note "Foto do livro-texto (fórmula da Lei de Amdahl)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2042.webp)

!!! example
    Suponha que um programa é executado em 100 segundos em um computador, com operações de multiplicação sendo responsáveis por 80 segundos desse tempo. Quanto eu tenho que melhorar a velocidade de multiplicação, se eu quero que meu programa seja executado cinco vezes mais rápido?

    $$\text{TempoExecuçãoApósMelhoria} = \frac{80}{N} + (100 - 80)$$

    Como queremos o desempenho 5 vezes mais rápido, o tempo pós-melhoria deve ser 20s:

    $$20 = \frac{80}{N} + 20 \;\Longrightarrow\; 0 = \frac{80}{N}$$

    Logo, **não se consegue alcançar o objetivo**, pois a multiplicação corresponde apenas a 80s do total — não há valor de `N` que zere essa fração.

    ??? note "Fotos do slide (enunciado e dedução)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2043.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2044.webp)

    Conclusão: **não é possível** fazer melhorias suficientes para executar esse programa 5 vezes mais rápido, dada a fração do tempo que a otimização em questão consegue afetar.

Generalizando para processamento paralelo: considere um programa rodando em um único processador, de modo que uma fração `(1 - f)` do tempo de execução envolva um código inerentemente serial, e uma fração `f` envolva código infinitamente paralelizável sem overhead de escalonamento. Sendo `T` o tempo total do programa em um único processador, o *speedup* usando um processador paralelo com `N` processadores, explorando totalmente a parte paralela do programa, é:

$$\text{Speedup} = \frac{\text{tempo para executar programa em um único processador}}{\text{tempo para executar programa em N processadores paralelos}} = \frac{T(1-f) + Tf}{T(1-f) + \frac{Tf}{N}} = \frac{1}{(1-f) + \frac{f}{N}}$$

Quando `f` é pequeno, o uso de processadores paralelos tem pouco efeito; quando $N \to \infty$, o *speedup* é limitado por $1/(1-f)$.

??? note "Foto do slide (dedução do speedup com N processadores)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2045.webp)

De forma geral, a Lei de Amdahl também pode ser expressa em termos de desempenho/tempo de execução antes e depois da melhoria:

$$\text{Speedup} = \frac{\text{Desempenho após melhoria}}{\text{Desempenho antes da melhoria}} = \frac{\text{Tempo de execução antes da melhoria}}{\text{Tempo de execução após melhoria}}$$

Supondo que o recurso do sistema seja usado durante uma fração de tempo `f` antes da melhoria, e que a quantidade de melhoria desse recurso seja $SU_f$:

$$\text{Speedup} = \frac{1}{(1-f) + \dfrac{f}{SU_f}}$$

??? note "Foto do slide (fórmula geral do speedup)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2046.webp)

!!! example
    Suponha que uma tarefa utilize muitas operações de ponto flutuante, que consomem 40% do tempo. Com um novo projeto de HW, o módulo de ponto flutuante é agilizado por um fator de `K`. Qual o speedup geral?

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2047.webp)

    $$\text{Speedup} = \frac{1}{(1-f) + \dfrac{f}{SU_f}} = \frac{1}{0{,}6 + \dfrac{0{,}4}{K}}$$

    ??? note "Foto do slide (substituição na fórmula)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2048.webp)

A Lei de Amdahl ilustra bem os problemas enfrentados pela indústria no desenvolvimento de máquinas multicore com um número cada vez maior de processadores: o software que roda nessas máquinas precisa ser adaptado para um ambiente de execução altamente paralelo, caso contrário a fração sequencial do programa (que não se beneficia do paralelismo) acaba dominando o tempo de execução, limitando o ganho possível.
