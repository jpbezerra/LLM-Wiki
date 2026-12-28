# ARQUITETURA DE UM PROCESSADOR

## Linguagem de máquina

Para que o hardware consiga entender e executar instruções escritas por um programador, é necessário percorrer uma série de etapas de tradução: um **programa em linguagem de alto nível** (ex.: C) é passado por um **compilador**, que o transforma em um **programa em linguagem assembly** (ex.: MIPS); este, por sua vez, passa por um **montador** (*assembler*), que gera o **programa em linguagem de máquina** (MIPS, em binário); por fim, esse programa é **interpretado** diretamente pelo **hardware**.

??? note "Foto do slide (cadeia de tradução: alto nível → assembly → máquina → hardware)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2049.webp)

### ISA

A **ISA** (*Instruction Set Architecture*) é a interface entre o software e o hardware, que instrui o hardware sobre como executar cada operação. Computadores diferentes podem ter ISAs diferentes — e é justamente essa interface que define a "arquitetura" no sentido discutido anteriormente.

#### ISA do MIPS

O MIPS é um exemplo clássico de arquitetura **RISC**, muito utilizada em sistemas embarcados, com as seguintes características de projeto:

- **Todas as instruções possuem 3 operandos.** A simplicidade favorece a regularidade: hardware para um número variável de operandos é mais complexo do que um hardware com número fixo de operandos.
- **Cada instrução faz apenas uma operação.**
- **Todos os registradores têm 32 bits** — 32 bits é uma **palavra** (*word*) no MIPS.
- **O número de registradores é reduzido: 32.** Isso impacta o tamanho da instrução — um número grande de registradores pode penalizar o desempenho (o ciclo de clock), já que, de forma geral, quanto menor o número de registradores, mais rápido o acesso a eles.

Por convenção, os registradores são usados assim: `$s0, $s1, $s2, ..., $s7` armazenam variáveis dos programas, e `$t0, $t1, $t2, ..., $t9` guardam valores temporários.

??? note "Foto do slide (convenção de nomes dos registradores)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2050.webp)

**Operações aritméticas:**

Um código em C como `a = b + c; d = a - e;` se traduz, em pseudo-assembly MIPS, para `add a, b, c` / `sub d, a, e`. De forma mais geral, `f = (g + h) - (i + j);` vira `add t0, g, h` (`t0 = g + h`), `add t1, i, j` (`t1 = i + j`), `sub f, t0, t1` (`f = t0 - t1`). A categoria "Arithmetic" da linguagem assembly MIPS inclui `add` (`add a,b,c` → `a = b + c`) e `subtract` (`sub a,b,c` → `a = b - c`), sempre com três operandos — essas instruções são representações simbólicas do que o processador MIPS de fato entende.

??? note "Fotos do slide (exemplos de tradução para assembly MIPS)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2051.webp)

Para melhorar o desempenho, os operandos de uma instrução aritmética devem estar em registradores, já que o acesso a eles é muito mais rápido do que o acesso à memória principal.

**Operandos na memória:**

Estruturas mais complexas podem conter mais elementos do que a quantidade de registradores disponíveis no computador — por isso, essas estruturas são mantidas na memória. Porém, operações aritméticas, por exemplo, só executam sobre dados em registradores; por isso, o MIPS possui instruções específicas de transferência de dados entre memória e registradores.

Para acessar uma palavra na memória, a instrução precisa informar o endereço de memória correspondente. A memória é tratada como um grande array unidimensional, com o endereço atuando como índice para esse array, começando em 0. As instruções de transferência são: da memória para o registrador, **load word** (`lw`); do registrador para a memória, **store word** (`sw`); o endereço é formado por um registrador base (que contém o endereço inicial) somado a um deslocamento (*offset*): `lw r, offset(end_inicial)` carrega o conteúdo de `offset + end_inicial` no registrador `r`; `sw r, offset(end_inicial)` armazena o conteúdo do registrador `r` em `offset + end_inicial`.

??? note "Foto do slide (lw/sw com offset)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2052.webp)

**Endereços de memória — Big Endian vs. Little Endian:**

O endereço de uma palavra coincide com o endereço de um dos bytes que a compõem. No MIPS, que é **Big Endian** (*big end*), o endereço da palavra é definido como o endereço do byte mais à esquerda. Já em uma arquitetura **Little Endian**, o endereço da palavra é definido como o endereço do byte mais à direita.

!!! example "Indexação de arrays na memória"
    Para um vetor de inteiros de 32 bits chamado `a`, com `End(a[0]) = 10` e `End(a[1]) = 14`, o endereço de um elemento qualquer é dado por `End(a[i]) = End-inicial + i × 4` (cada inteiro ocupa 4 bytes).

    Em código C, `a[12] = h + a[8];` (com `h` em `$s2` e o endereço-base de `a` em `$s3`) se traduz em assembly MIPS como:

    ```
    lw   $t0, 32($s3)      # índice 8 requer offset de 32 (4 × 8)
    add  $t0, $s2, $t0
    sw   $t0, 48($s3)      # índice 12 requer offset de 48 (4 × 12)
    ```

    ??? note "Fotos do slide (indexação de array e tradução para assembly)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2053.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2054.webp)

**Operandos imediatos:**

Até aqui, carregar uma constante exigia uma operação `load` a partir da memória (`lw $t0, AddrConstant4($s1)` seguido de `add $s3, $s3, $t0`). O MIPS apresenta uma instrução de adição imediata, **`addi`**, para evitar essa instrução de load — mais rápida e que usa menos energia do que as instruções carregadas da memória. Por exemplo, para adicionar o valor 4 àquele armazenado em `$s3`: `addi $s3, $s3, 4  # $s3 = $s3 + 4`. Esse é um exemplo do princípio de projeto **"fazer o caso comum rápido"**.

??? note "Foto do slide (addi como alternativa ao load)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2055.webp)

Os operandos desse tipo de instrução são: destino, fonte e constante. O MIPS também possui um registrador especial constante com valor 0: `$zero`.

## Base numérica

O computador utiliza a **base binária**: o bit pode assumir dois estados — 0, para nível lógico baixo, e 1, para nível lógico alto. O **bit** é o nome dado ao dígito de um número na base binária; o **MSB** (*Most Significant Bit*) é o bit de maior peso associado; o **LSB** (*Least Significant Bit*) é o bit de menor peso; e **palavra** (*word*) é o nome dado ao conjunto de bits utilizado para representar um número (por exemplo, `10110010` é uma palavra de 8 bits).

??? note "Foto do slide (MSB, LSB e palavra)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2056.webp)

Palavras de 32 bits permitem representar `2^32` sequências de bits distintas. Números positivos, nessa representação, são chamados de **números sem sinal**.

### Conversão de base

Algoritmo geral — dado um número `K`, inteiro, que deve ser convertido para um número `R` na base `b2`:

1. Verifique se `K < b2`. Neste caso, `K` pode ser expresso diretamente na base `b2`. Caso contrário, vá para o próximo passo.
2. Faça `K = K / b2`. O resto da divisão será denotado `Rn` (anote-o), com `n` sendo o número de iterações, iniciando em 0.
3. Verifique se `K < b2`. Neste caso, o algoritmo finaliza: `R` é igual à sequência de dígitos formada por `K` seguido de `Rn` até `R0`. Caso contrário, retorne ao passo 2.

??? note "Foto do slide (algoritmo de conversão de base)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2057.webp)

A conversão de decimal para binário é feita por um algoritmo de **divisões sucessivas** por 2, coletando-se os restos.

!!! example
    **1.** Transformar 13 em binário: `13 / 2 = resto 1`, `6 / 2 = resto 0`, `3 / 2 = resto 1`, `1 < 2 → resto 1`. Lendo os restos da última divisão para a primeira: **13 em binário = 1101**.

    **2.** Transformar 15 em binário: `15 / 2 = resto 1`, `7 / 2 = resto 1`, `3 / 2 = resto 1`, `1 < 2 → resto 1`. **15 em binário = 1111**.

### Representação de números negativos

Existem duas representações comuns de números negativos em base binária:

**Magnitude e sinal** — cada número tem um bit adicional para indicar o sinal (o bit mais significativo, MSB), enquanto o resto da representação permanece inalterado. Por exemplo: `10100₂ = -4` (o primeiro bit é o bit de sinal).

??? note "Foto do slide (bit de sinal em magnitude e sinal)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2058.webp)

!!! warning "Problemas da representação de magnitude e sinal"
    Há duas representações distintas para o zero (+0 e -0), e a soma de um número com seu "inverso" nem sempre resulta em zero.

**Complemento de dois** — resolve os problemas da representação anterior. Define que o inverso de um número é aquele que, somado ao original, resulta em zero. O MSB é usado para representar o sinal do número; para uma representação com `n` bits, o bit de sinal deve ser ponderado em `-2^(n-1)`:

$$(x_{31} \square -2^{31}) + (x_{30} \square 2^{30}) + (x_{29} \square 2^{29}) + \ldots + (x_1 \square 2^1) + (x_0 \square 2^0)$$

$$1000\,0000\,0000\,0000\,0000\,0000\,0000\,0000_{\text{two}} = -2{,}147{,}483{,}648_{\text{ten}}$$

??? note "Foto do livro-texto (ponderação dos bits em complemento de dois)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2059.webp)

!!! example
    Qual o valor decimal deste número de 32 bits que utiliza complemento de dois? `1111 1111 1111 1111 1111 1111 1111 1100₂`

    $$(1 \square -2^{31}) + (1 \square 2^{30}) + (1 \square 2^{29}) + \ldots + (1 \square 2^2) + (0 \square 2^1) + (0 \square 2^0)$$

    $$= -2^{31} + 2^{30} + 2^{29} + \ldots + 2^2 + 0 + 0$$

    $$= -2{,}147{,}483{,}648_{\text{ten}} + 2{,}147{,}483{,}644_{\text{ten}}$$

    $$= -4_{\text{ten}}$$

    ??? note "Fotos do livro-texto (enunciado e resolução)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2060.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2061.webp)

**Algoritmo para representar um número negativo em complemento de dois:**

1. Representar o número positivo.
2. Inverter os bits.
3. Somar 1 à palavra invertida.

??? note "Foto do slide (algoritmo do complemento de dois)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2062.webp)

!!! example
    Representar o número **-34** em binário:

    1. Representar o número positivo: `34 / 2 = resto 0`, `17 / 2 = resto 1`, `8 / 2 = resto 0`, `4 / 2 = resto 0`, `2 / 2 = resto 0`. `34` em binário é `100010`; representando em complemento de dois (com bit de sinal), fica `0100010` (positivo).
    2. Inverter os bits: `1011101`.
    3. Somar 1 à palavra invertida: `1011101 + 1 = 1011110` (somando `1 + 1`, o resultado é `0` e sobe o carry para o próximo bit à esquerda).

#### Operações aritméticas com complemento de dois

!!! example
    **1.** `7 - 5`:

    - 7 em binário: `7 / 2 = resto 1`, `3 / 2 = resto 1`, `1 < 2 → resto 1` → com o MSB, fica `0111`.
    - 5 em binário: `5 / 2 = resto 1`, `2 / 2 = resto 0`, denominador 1 → com o MSB, fica `0101`.
    - Transformar 5 em -5: `0101 → 1010 → 1010 + 1 = 1011`.
    - `7 + (-5)`: `0111 + 1011 = 0010 = 2`.

    **2.** `13 - 45` → `0001101 - 0101101`:

    - Transformar 45 em -45: `1010011`.
    - `13 + (-45) = 0001101 + 1010011 = 1100000 = -32`.

## Extensão de sinal

**Extensão de sinal** é o processo de mudar o número de bits de uma representação, acrescentando posições de bits à esquerda (repetindo o bit de sinal). Por exemplo, estendendo uma palavra de 16 bits para 32 bits: o valor `2` (`0000 0000 0000 0010₂`) ganha 16 zeros à esquerda; já o valor `-2` (`1111 1111 1111 1110₂`) ganha 16 uns à esquerda, preservando o valor.

!!! example
    Qual o valor decimal da seguinte palavra binária de 64 bits representada em complemento de dois? `1111 1111 1111 1111 1111 1111 1111 1111 1111 1111 1111 1111 1111 1111 1111 1000₂`

    a) -4
    b) -8
    c) -16
    d) 18.446.744.073.709.551.609

    ??? note "Fotos do slide (extensão de sinal e enunciado do exercício)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2063.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2064.webp)

    Primeiro invertem-se os bits: `0000...0111 + 1 → 0000...1000 = 8`; como o número original era negativo, o resultado final é **-8**.

## Formatos das instruções

As instruções são mantidas no computador como uma série de sinais eletrônicos, que podem ser representados como números — cada parte da instrução pode ser considerada um número individual. Cada registrador é mapeado e possui um número específico (de 0 a 31):

| Nome | Número | Uso |
|---|---|---|
| `$zero` | 0 | O valor constante 0 |
| `$at` | 1 | Temporário do montador |
| `$v0`-`$v1` | 2-3 | Valores para resultados de função e avaliação de expressão |
| `$a0`-`$a3` | 4-7 | Argumentos |
| `$t0`-`$t7` | 8-15 | Temporários |
| `$s0`-`$s7` | 16-23 | Temporários salvos |
| `$t8`-`$t9` | 24-25 | Temporários |
| `$k0`-`$k1` | 26-27 | Reservado para kernel do SO |
| `$gp` | 28 | Ponteiro global |
| `$sp` | 29 | Stack Pointer |
| `$fp` | 30 | Frame Pointer |
| `$ra` | 31 | Endereço de retorno |

??? note "Foto do slide (tabela de registradores do MIPS)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2065.webp)

O MIPS define cinco formatos principais de instrução:

**Instruções tipo R** (registrador) — campos de 6, 5, 5, 5, 5 e 6 bits: `op | rs | rt | rd | shamt | funct`.

??? note "Foto do slide (formato R)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2066.webp)

| Campo | Significado |
|---|---|
| `op` | *Opcode* (código da operação); pode ser `000000` para operações aritméticas. |
| `rs` | Registrador que contém o 1º operando fonte (*register source 1*). |
| `rt` | Registrador que contém o 2º operando fonte (*register target*, *register source 2*). |
| `rd` | Registrador destino, que recebe o resultado (*register destination*). |
| `shamt` | Campo usado em operações de deslocamento de bits, como `sll` e `srl` (*shift amount*). |
| `funct` | Especifica a operação exata a ser realizada, usado em conjunto com o `opcode` (*function code*). |

Por exemplo, a instrução `sub $s0, $t0, $t1` é codificada como `op=0, rs=8 ($t0), rt=9 ($t1), rd=16 ($s0), shamt=0, funct=34`.

??? note "Foto do slide (exemplo de codificação tipo R)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2067.webp)

**Instruções tipo I** (imediato) — campos de 6, 5, 5 e 16 bits: `op | rs | rt | constant`.

??? note "Foto do slide (formato I)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2068.webp)

| Campo | Significado |
|---|---|
| `op` | *Opcode* da operação. |
| `rs` | Registrador que contém o 1º operando fonte. |
| `rt` | Registrador que contém o 2º operando — aqui, o registrador de destino (*register target*, *register destination*). |
| `constant`/`immediate` | Valor numérico literal embutido diretamente na instrução, usado como operando. |

Por exemplo, `addi $s1, $s2, 8` é codificada como `op=8, rs=18 ($s2), rt=17 ($s1), constant=8`; e `lw $t0, 32($s3)` como `op=35, rs=19 ($s3), rt=8 ($t0), constant=32`.

??? note "Fotos do slide (exemplos de codificação tipo I)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2069.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2070.webp)

**Instruções tipo J** (jump) — campos de 6 e 26 bits: `Opcode | Pseudo-Address`.

??? note "Foto do slide (formato J)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2071.webp)

| Campo | Significado |
|---|---|
| `op` | *Opcode* da operação. |
| `pseudo-address`/`address` | Endereço relativo ao destino de uma instrução de salto. |

**Instruções tipo FR e FI** — análogas às instruções tipo R e I, respectivamente, mas voltadas para operações de ponto flutuante. O formato FR tem campos `opcode | fmt | ft | fs | fd | funct` (bits 31, 26-25, 21-20, 16-15, 11-10, 6-5, 0); o formato FI tem campos `opcode | fmt | ft | imediato`.

??? note "Fotos do livro-texto (formatos FR e FI)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2072.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2073.webp)

!!! note
    Todos os formatos de instrução do MIPS possuem a **mesma quantidade total de bits** (32 bits), apenas organizados de formas diferentes nos campos internos — o que, como visto na seção de pipeline, simplifica bastante o hardware de busca e decodificação.

## Operações lógicas

As operações lógicas permitem a manipulação bit a bit dos dados:

| Logical operations | C operators | Java operators | MIPS instructions |
|---|---|---|---|
| Shift left | `<<` | `<<` | `sll` |
| Shift right | `>>` | `>>>` | `srl` |
| Bit-by-bit AND | `&` | `&` | `and`, `andi` |
| Bit-by-bit OR | `\|` | `\|` | `or`, `ori` |
| Bit-by-bit NOT | `~` | `~` | `nor` |

??? note "Foto do livro-texto (tabela de operações lógicas)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2074.webp)

**Operações de deslocamento (shifts)** afetam a localização dos bits em um dado, permitindo deslocá-los para a direita ou para a esquerda. Por exemplo, deslocando `1110000001010110` em uma posição: para a **direita**, o resultado é `0111000000101011` (descartando o último bit, preenchendo com 0 à esquerda); para a **esquerda**, `1100000010101100` (descartando o primeiro bit, preenchendo com 0 à direita) — em ambos os casos, o preenchimento usa 0's na quantidade de bits deslocados.

??? note "Foto do slide (exemplo de shift à esquerda e à direita)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2075.webp)

- Deslocar `i` bits para a **esquerda** é equivalente a multiplicar o valor por `2^i`.
- Deslocar `i` bits para a **direita** é equivalente a dividir o valor por `2^i`.

**Outras operações lógicas** incluem `and`, `andi`, `or`, `ori`, `nor`, `xor`, `xori`. Para simplificar o conjunto de instruções, o MIPS não implementa um `not` dedicado — basta fazer `A nor $zero`, que produz o mesmo resultado.

## Controle de fluxo

- **Condicionais** (`beq`, `bne`, `bgt`, `bge`) — são instruções do tipo I, em que a constante é um endereço de deslocamento. Esse deslocamento é aplicado ao program counter: se a condição é verdadeira, o PC passa a guardar o endereço do deslocamento × 4, somado ao próprio valor atual do PC.
- **Loop** (`j`) — acompanhado de um endereço de destino, permite realizar loops ou saltos para outras labels.
- **Comparativos** (`slt`, *set less than*) — testa se um valor é menor que outro, retornando 0 ou 1.
- **Controle de procedimentos** (`jr` e `jal`):
    - **`jal`** (*jump and link*) — usado para chamadas de função (procedimento/sub-rotina). Salta para um endereço específico e salva o endereço de retorno (o endereço imediatamente após a instrução `jal`) no registrador `$ra` (*return address*). Há uma convenção de que os registradores `$a0`–`$a3` são usados como parâmetros, e os registradores `$v0` e `$v1` são usados como valores de retorno. Como os argumentos disponíveis em registradores são limitados, argumentos adicionais precisam ser armazenados na pilha, usando `$sp`: o **stack pointer** (`$sp`) é o ponteiro para o endereço mais recente alocado, sendo ajustado por uma palavra para cada registrador salvo ou restaurado. A pilha cresce no sentido de endereços mais altos para mais baixos — ou seja, coloca-se valores na pilha subtraindo `$sp`, e retira-se valores adicionando a `$sp`.

        ??? note "Foto do slide ($sp e crescimento da pilha)"
            ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2076.webp)

        !!! example
            ```nasm
            exemplo: #label do procedimento
            	addi $sp, $sp, –12 ; ajusta o sp para empilhar 3 palavras
            	sw $t1, 8($sp) ; salva o reg. $t1 na pilha
            	sw $t0, 4($sp) ; salva o reg. $t0 na pilha
            	sw $s0, 0($sp) ; salva o reg. $s0 na pilha

            	; corpo do procedimento
            	add $t0,$a0,$a1 ; register $t0 contém g + h
            	add $t1,$a2,$a3 ; register $t1 contém i + j
            	sub $s0,$t0,$t1 ; f = $t0 – $t1, (g + h)–(i + j)

            	; coloca o valor de retorno do proc. no reg. $v0
            	add $v0,$s0,$zero ; returns f ($v0 = $s0 + 0)

            	; restaurar os valores dos registradores salvos na pilha
            	lw $s0, 0($sp) ; restaura o $s0
            	lw $t0, 4($sp) ; restaura o $t0
            	lw $s1, 8($sp) ; restaura o $s1
            	add $sp,$sp,12 ; atualiza o sp (pop três palavras)

            	; retorna
            	jr $ra
            ```

    - **`jr`** (*jump register*) — realiza um salto baseado no valor contido em um registrador. Normalmente usada para retornar de chamadas de funções e para simular `switch`-`case` (funcionalidade de controle de fluxo).

        !!! example "Simulando switch-case com jr"
            ```nasm
            .data
            	jTable: .word L0,L1,L2,L3 ; tabela de Labels

            .text
            	la $t4, jTable ; $t4 = endereço base da tabela de desvios
            	; Definindo as variáveis
            	li $s1, 15 ; g = $s1 = 15
            	li $s2, 20 ; h = $s2 = 20
            	li $s3, 10 ; i = $s3 = 10
            	li $s4, 5 ; j = $s4 = 5
            	li $s5, 2 ; k = $s5 = 2 supondo que k é igual a 2

            	;testa se o valor de k está entre 0 e 3.
            	slt $t3,$s5,$zero ; teste se k < 0
            	bne $t3,$zero,Exit ; se k < 0 vá para Exit
            	slti $st3, $s5, 4 ; teste se k < 4
            	beq $t3,$zero,Exit ; se k>3 vá para Exit

            	; Calculando o endereço correto do Label
            	sll $t1, $s5, 2 ; calcula o shift (em bytes) p/ o end. base da tabela de end.
            	add $t1, $t1, $t4 ; $t1 será o endereço do label 2 na jTable
            	lw $t0, 0($t1) ; $t0 é onde está o label desejado $t0 = tabela[k]
            	jr $t0 ; desvia com base no conteúdo de $t0 (selecao do label)

            	L0: add $s0, $s3, $s4 ; Se K = 0 então f = i + j
            	j EXIT ; fim deste case, desvia para EXIT
            	L1: add $s0, $s1, $s2 ; Se K = 1 então f = g + h
            	j EXIT ; fim deste case, desvia para EXIT
            	L2: sub $s0, $s1, $s2 ; Se K = 2 então f = g - h
            	j EXIT ; fim deste case, desvia para EXIT
            	L3: sub $s0, $s3, $s4 ; Se K = 3 então f = i – j
            	EXIT: ; sai do switch
            ```

### Suporte a procedimentos

Existe um problema chamado ***register spilling***, que ocorre quando o número de registradores de um processador é insuficiente para armazenar todas as variáveis de um programa em execução. Quando isso acontece, algumas variáveis precisam ser armazenadas na memória (normalmente na pilha), o que é muito mais lento do que acessar registradores.

Para evitar esse problema, usa-se a convenção de que os **registradores temporários** `$t0`–`$t9` guardam valores temporários e podem ser usados livremente, enquanto os **registradores salvos** `$s0`–`$s7` devem guardar constantes ou valores importantes que precisam ser preservados ao longo de um procedimento. Também é fundamental reutilizar sempre que possível os registradores temporários; os registradores salvos podem ser mantidos na pilha, ou simplesmente não alterados.

Nesse contexto, existe o conceito de ***program working set* (PW)**: o subconjunto de dados e variáveis que estão sendo ativamente utilizados por um programa em um dado momento. O PW é essencial porque um PW pequeno significa que menos registradores estão sendo utilizados simultaneamente; além disso, manter um PW estável e previsível ajuda o compilador a antecipar melhor o uso de registradores.

### Procedimentos aninhados

É preciso ter cuidado com a sobrescrita de valores de registradores — especialmente o `$ra` — quando um procedimento chama outro. Para isso, é necessário colocar na pilha os valores de todos os registradores importantes, de forma que, ao retornar de um procedimento secundário, os valores corretos possam ser recuperados.

!!! example "Fatorial recursivo"
    ```nasm
    fatorial:

    	; Primeiro salva $ra e $a0 na pilha
    	addi $sp, $sp, –8 ; ajusta a pilha para 2 itens
    	sw $ra, 4($sp) ; save o end. retorno na pilha
    	sw $a0, 0($sp) ; salva o argmento n ($a0) na pilha

    	; testa caso básico (n<1)
    	slti $t0,$a0,1 ; testa se n < 1
    	beq $t0,$zero,L1 ; se n >= 1, desvia para L1

    	; se n<1, fatorial coloca 1 em $v0 , atualiza a pilha e retorna
    	addi $v0,$zero,1 ; retorna 1
    	addi $sp,$sp,8 ; retira 2 itens da pilha
    	jr $ra ; return para quem chamou

    	; quando n>=1
    	L1: addi $a0,$a0,–1 ; n >= 1: argument gets (n – 1)
    	jal fatorial ; chama fatorial com (n –1)

    	; Fatorial retorna: restaurar os antigos valores de $a0 e $ra
    	lw $a0, 0($sp) ; restaura o argumento n ($a0)
    	lw $ra, 4($sp) ; restaura o end. retorno $ra
    	addi $sp, $sp, 8 ; ajusta o sp (retirada de 2 itens)

    	; novo valor de $v0 = $a0 * $v0
    	mul $v0,$a0,$v0 ; retorna * fact (n – 1)

    	; return a quem chamou o procedimento
    	jr $ra
    ```

## Sincronização

É preciso que dois ou mais processadores estejam sincronizados a fim de evitar **condições de corrida** e garantir que apenas um processador acesse uma região da memória por vez. Condições de corrida ocorrem quando dois processadores (ou threads) tentam acessar e modificar a mesma região de memória sem coordenação — por exemplo, P1 escreve na memória enquanto P2 tenta ler o mesmo endereço simultaneamente. Para garantir a sincronização, é preciso implementar e usar **operações atômicas**, que não podem ser interrompidas por outros processadores.

O MIPS oferece as instruções `ll` (*load linked*) e `sc` (*store conditional*) para esse fim:

- **`ll rt, offset(rs)`** — lê o valor da memória no endereço `offset + rs` e indica que será feita uma operação atômica com esse valor, marcando o endereço como monitorado.
- **`sc rt, offset(rs)`** — tenta armazenar um valor em um endereço monitorado anteriormente por um `ll`. O armazenamento só é bem-sucedido se nenhum outro processador tiver modificado o endereço monitorado desde o `ll`; retorna 1 se a operação foi bem-sucedida, e 0 caso tenha falhado (outro processador já acessou/modificou o endereço).

!!! example
    Se fizermos `ll $s0, 0($t1)`, outro processador modificar o endereço monitorado, e então tentarmos `sc $s1, 0($t1)`, a operação retornará `0`. Se nada tiver modificado o endereço, dependendo de como o monitoramento de hardware é gerenciado, pode retornar 0 ou 1.

Utilizando essas instruções, é possível implementar o **swap atômico** — uma operação muito utilizada em sistemas de multiprocessamento para trocar o conteúdo de um endereço de memória compartilhada por um valor em um registrador, de forma atômica. Essa operação é importante para evitar condições de corrida: basicamente, uma troca de valores entre memória e registrador, sem interrupções, de forma que nenhum outro processador ou thread possa interferir entre as etapas de carregar, verificar e armazenar.

!!! example "Swap atômico"
    ```nasm
    try:
        add $t0, $zero, $s4   ; Coloca o valor a ser escrito em $t0
        ll $t1, 0($s1)        ; Load Linked: carrega Mem[$s1] em $t1
        sc $t0, 0($s1)        ; Store Conditional: tenta armazenar $t0 em Mem[$s1]
        beq $t0, $zero, try   ; Se falhou (sc retorna 0), tenta novamente
        add $s4, $zero, $t1   ; Move o valor antigo de Mem[$s1] para $s4
    ```

## Tradução e inicialização

Um programa em alto nível (ex. C) passa por quatro fases lógicas até sua execução: o **Compiler** transforma o `C program` em `Assembly language program`; o **Assembler** o transforma em um módulo objeto em linguagem de máquina (`Object: Machine language module`) — precisando determinar o endereço de todos os labels, construindo uma tabela de símbolos, já que muitos compiladores produzem módulos-objeto diretamente; o **Linker** combina esse módulo com rotinas de biblioteca já compiladas (`Object: Library routine`), resolvendo todos os labels não definidos e gerando um `Executable: Machine language program` (processo chamado de *static linking*); por fim, o **Loader** coloca o programa executável na `Memory`, pronto para ser executado.

??? note "Foto do slide (fases de tradução: compilador → assembler → linker → loader)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2077.webp)

## Processador

### Datapath

O **datapath** é a representação funcional que mostra como os dados fluem e são processados dentro da CPU, de acordo com cada instrução. É composto por dois tipos de elementos:

- **Elementos combinacionais** — como portas AND (`Y = A & B`), somadores (`Y = A + B`), multiplexadores (`Y = S ? I1 : I0`) e a ALU (`Y = F(A, B)`). Processam dados sem armazenar informação entre ciclos de clock.

    ??? note "Foto do slide (símbolos dos elementos combinacionais)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2078.webp)

- **Elementos sequenciais/de estado** — como registradores, memória, o PC etc. Armazenam valores entre ciclos de clock.

O clock define quando o sinal pode ser lido e escrito.

#### Datapath completo (ciclo único)

O datapath completo de ciclo único integra os elementos vistos até aqui: o **PC** alimenta a **memória de instrução**, cujos campos são decodificados e distribuídos — para o banco de **registradores** (`Registers`, com duas portas de leitura e uma de escrita), para a extensão de sinal (`Sign-extend`) do campo imediato, e para a unidade de **controle** (que gera os sinais `RegDst`, `Jump`, `Branch`, `MemRead`, `MemtoReg`, `ALUOp`, `MemWrite`, `ALUSrc`, `RegWrite`). A **ALU** opera sobre os valores lidos dos registradores (ou sobre o imediato estendido, via um mux controlado por `ALUSrc`), produzindo o `ALU result` e o sinal `Zero` (usado em desvios); seu controle vem de um bloco dedicado, a **ALU control**. O resultado da ALU serve de endereço para a **memória de dados** (`Data memory`, com leitura e escrita), cujo valor lido pode retornar ao banco de registradores (via mux `MemtoReg`). Em paralelo, o cálculo do próximo PC soma 4 ao PC atual, podendo desviar somando o deslocamento de branch (deslocado 2 bits à esquerda, `Shift left 2`) quando `Branch` e `Zero` estão ativos, ou saltar para o endereço de jump (campo da instrução deslocado 2 bits) quando `Jump` está ativo — essas opções são selecionadas por multiplexadores em cascata.

??? note "Foto do livro-texto (datapath completo de ciclo único)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2079.webp)

O datapath possui memórias de instrução e de dados **separadas**, pois o processador opera em um único ciclo e não pode usar uma memória de porta única para dois acessos simultâneos dentro do mesmo ciclo. O bloco *shift left 2* serve para multiplicar um valor por 4, necessário para calcular endereços de branch corretamente (`beq`, `bne`). O bloco *registers* é usado para armazenar e recuperar valores necessários para cálculos e manipulação de dados — ou seja, para instruções R e I, que usam registradores e valores imediatos/controle de fluxo.

#### Controle da ALU

A ALU lida com as instruções `lw`, `sw`, `beq`, `add`, `sub`, `and`, `or`, `nor`, `slt` e `j` (o `j` é visto em mais detalhe depois; o restante desta seção vale sobretudo para as demais). Dependendo da classe da instrução, a ALU é usada para operações diferentes: em `Load`/`Store`, soma; em `Branch`, subtrai; em instruções de **Formato R**, a operação depende do campo `FUNCT` (6 bits) — como detalhado na tabela mais abaixo.

??? note "Foto do slide (resumo: operação da ALU por classe de instrução)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2080.webp)

A ALU recebe como entrada um sinal de 4 bits chamado **ALUControl**, que indica qual operação será executada. Esse sinal é gerado por uma pequena unidade de controle (a **ALU Control Unit**, ou **ALU Decoder**), que recebe como entradas o campo `funct` da instrução e o **ALUOp** (um campo de controle de 2 bits, produzido pela unidade de controle principal, cujo valor depende do tipo de instrução recebida):

| ALUOp | Instrução | Operação |
|---|---|---|
| `00` | `lw`, `sw` | add |
| `01` | `beq` | sub |
| `10` | Instrução tipo R | Depende do `funct` |
| `11` | Operação personalizada | Depende da arquitetura |

A saída dessa unidade de controle (o ALU Decoder) é justamente o **ALUControl**:

| ALUControl | Instrução |
|---|---|
| `0000` | and |
| `0001` | or |
| `0010` | add |
| `0110` | sub |
| `0111` | slt |
| `1100` | nor |

A tabela completa dos sinais relevantes é:

| Instrução | ALUOp | funct | Ação desejada da ALU | ALUControl |
|---|---|---|---|---|
| `lw` | 00 | XXXXXX | add | 0010 |
| `sw` | 00 | XXXXXX | add | 0010 |
| `beq` | 01 | XXXXXX | sub | 0110 |
| `add` | 10 | 100000 | add | 0010 |
| `sub` | 10 | 100010 | sub | 0110 |
| `and` | 10 | 100100 | and | 0000 |
| `or` | 10 | 100101 | or | 0001 |
| `slt` | 10 | 101010 | slt | 0111 |
| `nor` | 10 | 100111 | nor | 1100 |

O caminho completo de sinais até a ALU é: o `opcode` (`Instruction[31-26]`) alimenta a unidade de **Control**, que gera o `ALUOp`; o campo `funct` (`Instruction[5-0]`) segue até a **ALU control**; e ambos os sinais, combinados, produzem o `ALUControl` final que entra na ALU — exatamente o caminho resumido nas tabelas acima.

??? note "Foto do livro-texto (caminho dos sinais de controle até a ALU, no datapath completo)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2081.webp)

#### Unidade de Controle

A **Unidade de Controle** gera todos os sinais necessários com base no `opcode` da instrução. Esses sinais controlam os fluxos de dados e as operações do processador. Os principais sinais são:

**RegDst** — controla o MUX que seleciona qual registrador será escrito no banco de registradores.

| RegDst | Campo utilizado | Bits | Tipo de instrução |
|---|---|---|---|
| 0 | `rt` | [20:16] | I |
| 1 | `rd` | [15:11] | R |

**Branch** — indica se a instrução é de branch e controla o MUX do PC, determinando se a próxima instrução virá de forma sequencial ou "saltada".

| Branch | Descrição |
|---|---|
| 0 | O PC não é alterado para o endereço de branch. |
| 1 | O PC é alterado para o endereço de branch se o resultado da ALU for Zero. |

!!! note
    O PC só é atualizado quando `ALUResult` é Zero, porque, no `beq`, se `rs` e `rt` forem iguais, então `rs - rd = 0`, já que a ALU implementa o `beq` como uma subtração.

**MemRead** — habilita a leitura de dados da memória de dados.

| MemRead | Tipo de instrução | Descrição |
|---|---|---|
| 0 | Todas, exceto load | Nenhuma leitura na memória é realizada. |
| 1 | Instruções de load | Habilita a leitura da memória de dados. |

**MemtoReg** — controla o MUX que seleciona o valor a ser escrito no banco de registradores.

| MemtoReg | Tipo de instrução | Descrição |
|---|---|---|
| 0 | Tipo R e I (exceto load) | O dado a ser escrito vem da saída da ALU. |
| 1 | Apenas load | O dado a ser escrito vem da memória de dados. |

!!! note
    Instruções tipo J não são consideradas aqui, pois não gravam no banco de registradores valores vindos da memória ou da ALU.

**ALUOp** — define a operação geral da ALU (tabela já vista acima).

**MemWrite** — habilita a escrita de dados na memória de dados.

| MemWrite | Tipo de instrução | Descrição |
|---|---|---|
| 0 | Todas, exceto store | Nenhuma escrita na memória é realizada. |
| 1 | Instruções de store | Habilita a escrita na memória de dados. |

**ALUSrc** — controla o MUX que seleciona a segunda entrada da ALU.

| ALUSrc | Tipo de instrução | Descrição |
|---|---|---|
| 0 | Tipo R e Tipo I (branch) | O segundo operando vem do banco de registradores (campo `rt`). |
| 1 | Tipo I (load/store, imediato) | O segundo operando vem do valor imediato (com extensão de sinal). |

**RegWrite** — habilita a escrita no banco de registradores.

| RegWrite | Tipo de instrução | Descrição | Motivo |
|---|---|---|---|
| 0 | Tipo I (store) | Nenhum registrador é escrito. | Apenas escreve na memória, sem alterar registradores. |
| 0 | Tipo I (branch) | Nenhum registrador é escrito. | Apenas altera o PC, não escreve em registradores. |
| 0 | Tipo J (jump) | Nenhum registrador é escrito. | Apenas altera o PC, não escreve em registradores. |
| 1 | Tipo R | Habilita a escrita no registrador de destino. | O resultado da ALU é gravado no registrador destino. |
| 1 | Tipo I (imediato) | Habilita a escrita no registrador de destino. | O resultado da ALU é gravado no registrador destino. |
| 1 | Tipo I (load) | Habilita a escrita no registrador de destino. | O valor da memória é gravado no registrador destino. |
| 1 | Tipo J (Jump and Link) | Habilita a escrita no registrador de destino. | Escreve o endereço de retorno no registrador `$ra`. |

**Jump** — indica se a instrução é de salto incondicional (`j`) e controla o valor do PC diretamente.

| Jump | Descrição |
|---|---|
| 0 | O PC segue o fluxo normal (somado a 4, ou atualizado por branch). |
| 1 | O PC é alterado para o endereço especificado na instrução `j`. |

Até aqui, estamos considerando que todas as instruções executam em um único ciclo de clock, de tamanho fixo. Isso é ineficiente, pois há instruções bem rápidas que acabam tendo de ser executadas de forma mais lenta, já que o ciclo de clock precisa acomodar as instruções mais demoradas. Essa ineficiência é resolvida pela técnica de **pipeline**.

## Pipeline

**Pipeline** é a técnica em que múltiplas instruções têm sua execução sobreposta no tempo.

!!! example "Analogia da lavanderia: sem pipeline x com pipeline"
    A analogia clássica é a de quatro pessoas (A, B, C, D) lavando roupa, cada uma com quatro tarefas em sequência — lavar, secar, dobrar e guardar — entre 6 PM e 2 AM.

    **Sem pipeline**: cada pessoa só começa sua lavagem depois que a pessoa anterior terminou todas as quatro tarefas; as tarefas não se sobrepõem no tempo, e o processo todo leva até 2 AM.

    **Com pipeline**: assim que a primeira pessoa termina de *lavar*, a segunda já pode começar a lavar enquanto a primeira seca — as tarefas se sobrepõem, e todo o processo termina bem mais cedo (por volta de 9 PM), mesmo sem acelerar nenhuma tarefa individual.

    ??? note "Fotos do slide (lavanderia sem pipeline e com pipeline)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2082.webp)

        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2083.webp)

Essa técnica é baseada em **5 estágios**, chamados de ciclos de instrução:

1. **IF** (*Instruction Fetch*) — buscar a instrução na memória.
2. **ID** (*Instruction Decode*) — decodificar a instrução e ler os registradores.
3. **EX** (*Execution*) — executar a operação (na ALU) ou calcular um endereço.
4. **MEM** (*Memory Access*) — acessar o operando na memória, buscando (`lw`) ou armazenando (`sw`).
5. **WB** (*Write Back*) — escrever o resultado de volta no registrador.

### Desempenho do pipeline

Comparação entre a versão com pipeline e a versão de ciclo único (*single-cycle*): no **single-cycle**, cada instrução (`lw $1,100($0)`, `lw $2,200($0)`, `lw $3,300($0)`) ocupa um ciclo de clock inteiro de 800ps (tempo ditado pelo estágio mais lento), totalizando os cinco sub-estágios (*Instruction fetch*, *Reg*, *ALU*, *Data access*, *Reg*) em sequência, sem sobreposição entre instruções. No **pipeline**, todos os estágios usam o mesmo ciclo de clock, dado pela operação mais demorada (200ps nesse exemplo) — reduzindo bastante o tempo total, já que as instruções se sobrepõem.

$$\text{Time between instructions}_{\text{pipelined}} = \frac{\text{Time between instructions}_{\text{nonpipelined}}}{\text{Number of pipe stages}}$$

Com condições ideais e um grande número de instruções, o *speedup* é aproximadamente igual ao número de estágios. Se os estágios não estão balanceados, o *speedup* será menor do que o número de estágios, e o tempo por instrução excederá o mínimo possível. Em resumo, o pipeline **aumenta o throughput de instruções** (métrica relevante quando programas executam bilhões de instruções), mas **não reduz o tempo de execução de uma instrução individual**.

??? note "Fotos do slide (comparação single-cycle vs. pipeline e fórmula de speedup)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2084.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2085.webp)

Além disso, a própria ISA do MIPS foi **projetada tendo o pipeline em mente**:

- Todas as instruções têm o mesmo tamanho, facilitando o IF e o ID.
- Poucos e regulares formatos de instrução, permitindo decodificar a instrução e ler registradores em um único passo.
- Acesso à memória apenas em operações de load e store, permitindo calcular o endereço no EX e acessar a memória no MEM.
- Alinhamento dos operandos em memória, de forma que o acesso à memória gaste apenas um ciclo.

### Hazards

**Hazards** são conflitos que impedem o início da próxima instrução no próximo ciclo de clock. Existem três tipos principais.

#### Hazards estruturais

Ocorrem quando duas ou mais instruções já no pipeline precisam do mesmo recurso simultaneamente, gerando uma competição por esse recurso. Para resolver esse problema, é preciso que as memórias de instruções e de dados estejam separadas, permitindo que os estágios de IF e de MEM ocorram ao mesmo tempo. Refere-se, fundamentalmente, a uma limitação do hardware, que não pode buscar instruções ao mesmo tempo que acessa dados na memória — a não ser que existam unidades de memória separadas para cada finalidade.

#### Hazards de dados

Ocorrem quando há um conflito no acesso a um operando, na memória ou em um registrador. Existem três tipos de conflito:

- **Read After Write (RAW)** — ocorre quando uma instrução precisa ler um valor que ainda não foi escrito pela instrução anterior; é uma dependência verdadeira, pois a instrução seguinte tenta ler um registrador antes de o valor correto ter sido escrito. Exemplo: guardar o resultado de um `add` em `$t1` (`add $t1, $t2, $t3`) e precisar dele logo em seguida em um `sub` (`sub $t4, $t1, $t2`).
- **Write After Write (WAW)** — ocorre quando duas instruções tentam escrever no mesmo registrador, e a segunda pode sobrescrever o valor antes que a primeira tenha concluído sua escrita; é uma dependência de escrita, um conflito na ordem de escrita de um registrador. Exemplo: um `mul` seguido de um `add` usando o mesmo registrador de destino (`mul $t1, $t4, $t5; add $t1, $t2, $t3`).
- **Write After Read (WAR)** — ocorre quando uma instrução tenta escrever em um registrador antes que outra instrução termine de lê-lo; é uma dependência de anti-fluxo, um conflito entre leitura e escrita em um registrador. Exemplo: em um `sub` seguido de um `add`, o `add` pode acabar lendo o valor já atualizado pelo `sub` (`sub $t2, $t5, $t6; add $t1, $t2, $t3`).

**Soluções para hazards de dados:**

- **Forwarding (Bypassing)** — em vez de esperar que o dado seja gravado no banco de registradores (no estágio WB), o resultado é encaminhado diretamente da saída da ALU (ou de outro estágio) para onde ele é necessário. Assim, o resultado gerado no estágio EX pela instrução anterior é passado diretamente para o estágio EX da instrução atual. Minimiza *stalls* (atrasos) no pipeline, mas exige conexões extras na unidade de processamento. Exemplo: em `add $s0, $t0, $t1` seguido de `sub $t2, $s0, $t3`, o resultado calculado no estágio EX da primeira instrução (quando ela está, por exemplo, em MEM) é encaminhado diretamente para o estágio EX da segunda instrução, que está em ID nesse mesmo ciclo.

    ??? note "Foto do slide (forwarding entre add e sub)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2086.webp)

- **Stalling (Pipeline Bubble)** — o pipeline é pausado até que o dado necessário esteja disponível, causando um *stall* proposital; uma "bolha" (instrução vazia) é inserida no pipeline para evitar conflitos. Como causa stalls propositais, reduz o throughput (eficiência do pipeline).
- **Reordenação de instruções** — o compilador (ou o próprio processador) rearranja as instruções para evitar dependências diretas entre instruções consecutivas. Por exemplo, a sequência original:
    ```
    lw $t1, 0($t0)
    lw $t2, 4($t0)     ; stall (depende de $t2 logo em seguida)
    add $t3, $t1, $t2
    sw $t3, 12($t0)
    lw $t4, 8($t0)      ; stall (depende de $t4 logo em seguida)
    add $t5, $t1, $t4
    sw $t5, 16($t0)
    ```
    pode ser reordenada para antecipar o `lw $t4` logo após o `lw $t2`, eliminando os stalls:
    ```
    lw $t1, 0($t0)
    lw $t2, 4($t0)
    lw $t4, 8($t0)      ; antecipado — elimina o stall seguinte
    add $t3, $t1, $t2
    sw $t3, 12($t0)
    add $t5, $t1, $t4
    sw $t5, 16($t0)
    ```

    ??? note "Foto do slide (reordenação de instruções)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2087.webp)

    Instruções independentes podem ser executadas entre a instrução produtora e a instrução consumidora do dado. Reduz stalls sem necessidade de hardware adicional.

- **Especulação e execução out-of-order** — em arquiteturas avançadas, o processador pode executar instruções fora de ordem, desde que as dependências sejam respeitadas. Os resultados são armazenados em buffers temporários até poderem ser escritos no registrador de destino. Exige, porém, hardware complexo para controle e *reorder buffers*.

#### Hazards de controle

Ocorrem quando há uma alteração no fluxo de controle do programa, como em instruções de branch ou jump, fazendo com que o processador não saiba qual é o próximo endereço correto do PC até que o branch (ou salto) seja resolvido. Isso ocorre mais especificamente na fase de IF: nesse estágio, o processador busca a próxima instrução com base no valor atual do PC, e, caso a instrução seja de branch ou jump, pode acabar buscando instruções incorretas antes que o branch/jump seja resolvido nos estágios EX ou MEM.

**Soluções para hazards de controle:**

- **Pipeline Stall** — o pipeline é pausado até que o destino do branch seja resolvido. Simples de implementar, mas reduz o desempenho.
- **Branch prediction** — o processador faz uma previsão sobre se o branch será tomado ou não, e continua executando com base nessa previsão. Se a previsão estiver correta, o pipeline continua normalmente; se estiver errada, as instruções incorretas já buscadas são descartadas (*flush*). Existem duas grandes abordagens:
    - **Previsão estática** — aplica uma regra predefinida para decidir se o branch será tomado:
        - **Not taken** — prevê que o desvio não vai acontecer; ocorre stall no pipeline se a predição for incorreta. Exemplo: para `add $4,$5,$6 / beq $1,$2,40 / lw $3,300($0)`, se a **predição for correta** (o branch de fato não é tomado), o pipeline segue fluindo normalmente, sem perda de desempenho; se a **predição for incorreta**, as instruções buscadas erroneamente após o `beq` (como `or $7,$8,$9`) precisam ser descartadas, inserindo *bubbles* (bolhas) no pipeline até a instrução correta ser buscada — um custo adicional de cerca de 400ps no exemplo.

            ??? note "Fotos do slide (predição correta vs. incorreta)"
                ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2088.webp)

        - **Taken** — prevê que o desvio sempre vai acontecer; ocorre stall se a predição for incorreta.
        - **Baseada no tipo de branch** — aplica regras específicas dependendo do tipo: branches "para a frente" têm previsão padrão de não tomado; branches "para trás" têm previsão padrão de tomado — essa regra se justifica por causa de loops, já que branches que apontam para trás geralmente indicam loops, executados várias vezes antes de sair.
    - **Previsão dinâmica** — o processador usa um histórico de execuções anteriores para prever se o branch será tomado; mais eficiente, mas requer hardware adicional.
- **Delay slots** — o compilador insere uma instrução independente imediatamente após o branch, chamada de *delay slot*, que é sempre executada, independentemente de o branch ter sido tomado ou não. Utiliza melhor o pipeline, mas depende de o compilador encontrar instruções úteis para ocupar o *delay slot*.
- **Early branch resolution** — o destino e a condição do branch são calculados mais cedo no pipeline (no estágio ID, em vez do EX), reduzindo o impacto do hazard, mas exigindo mudanças no datapath para calcular o branch já no ID.
- **Predication** — em vez de usar instruções de branch, o processador executa ambas as alternativas (tomado e não tomado) e descarta a incorreta depois que a condição é avaliada. Elimina totalmente o hazard de controle, mas consome mais recursos do processador.

### Unidade de processamento do MIPS (com pipeline)

Com 5 estágios, até 5 instruções podem estar em execução simultaneamente, durante um único ciclo de clock. Em geral, instruções e dados se movem da esquerda para a direita no datapath — com exceções na fase de WB e na atualização do PC. O datapath é dividido em cinco regiões, separadas pelos registradores de pipeline, uma para cada estágio: **IF** (busca de instrução), **ID** (decodificação da instrução e leitura do banco de registradores), **EX** (execução/cálculo de endereço), **MEM** (acesso à memória) e **WB** (escrita de volta no registrador).

??? note "Foto do slide (datapath dividido nos 5 estágios do pipeline)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2089.webp)

Para que essas instruções sejam processadas simultaneamente, é necessária a presença de **registradores de pipeline** entre os estágios, para armazenar informações produzidas no ciclo anterior, de modo a não perdê-las.

**Registradores no pipeline — operações de load e store:**

Os estágios **IF** e **ID** são idênticos para `lw` e `sw`:

- **IF — Busca de instrução**: busca a instrução na memória usando o PC; coloca-a no registrador de pipeline `IF/ID`; o PC é incrementado de 4 e também salvo em `IF/ID`, para uso em caso de `beq`.
- **ID — Decodificação da instrução e leitura de registradores**: fornece o offset (16 bits estendidos) e os números dos registradores; os valores são armazenados em `ID/EX`, junto com o PC incrementado.

Para a instrução **`lw`**:

- **EX — Execução**: lê o conteúdo dos registradores e o sinal estendido que estão em `ID/EX`; soma-os; o resultado é colocado no registrador em `EX/MEM`.
- **MEM — Acesso à memória**: lê os dados da memória usando o endereço que está em `EX/MEM`; carrega o dado em `MEM/WB`.
- **WB — Write Back**: lê o dado em `MEM/WB`; escreve no registrador. Um bug possível aqui é usar o número de registrador de escrita errado — por isso é preciso preservar esse número e propagá-lo pelo pipeline (`ID/EX → EX/MEM → MEM/WB`) até ser usado em WB.

Para a instrução **`sw`**:

- **EX — Execução**: idêntico ao load (lê os registradores e o sinal estendido em `ID/EX`, soma-os, resultado em `EX/MEM`) — mas, diferente do load, o valor do 2º registrador também é colocado em `EX/MEM`, para ser usado no próximo estágio.
- **MEM — Acesso à memória**: escreve o dado em memória — o dado foi lido em ID e propagado por `ID/EX → EX/MEM`.
- **WB — Write Back**: para a instrução de store, nada acontece nesse estágio.

??? note "Fotos do slide (datapath destacado em cada estágio, para lw e sw)"
    IF (comum a lw e sw, mostrado para as duas colunas da tabela original): ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2090.webp) ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2090.webp)

    ID (comum a lw e sw, mostrado para as duas colunas da tabela original): ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2091.webp) ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2091.webp)

    EX (lw):

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2092.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2093.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2094.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2096.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2097.webp)

    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2098.webp)

Unidade de processamento corrigida para load — um datapath com todos os registradores de pipeline (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`) explícitos, incluindo o campo do registrador de escrita (destacado) propagado até o estágio WB:

??? note "Foto do slide (datapath completo com registradores de pipeline)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2095.webp)

#### Controle do pipeline

É preciso adicionar controle à unidade de processamento com pipeline, configurando os valores de controle em cada estágio:

- **IF e ID** — sinal para leitura do PC e busca de instrução, sempre ativo.
- **EX** — sinais `RegDst`, `ALUOp` e `ALUSrc`.
- **MEM** — sinais `Branch`, `MemRead`, `MemWrite`.
- **WB** — sinais `MemtoReg`, `RegWrite`.

Datapath com controle do pipeline: os sinais de controle gerados no estágio ID (a partir do `opcode`) são agrupados em três grupos — `EX`, `M` (memória) e `WB` — e propagados junto com os dados através dos registradores de pipeline `ID/EX`, `EX/MEM` e `MEM/WB`, de forma que cada sinal chegue ao estágio em que é de fato usado.

??? note "Foto do livro-texto (datapath com controle do pipeline)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%2099.webp)

### Exercícios resolvidos

!!! example "Exercício 1"
    Assuma que os estágios individuais da implementação de um datapath MIPS tenham as seguintes latências:

    | Instruction Fetch | Instruction Decode | Execute (ALU) | Memory Access | Register Write Back |
    |---|---|---|---|---|
    | 200ps | 120ps | 190ps | 400ps | 100ps |

    a) Qual o tempo de ciclo de clock de uma versão SEM e COM pipeline deste processador MIPS?
    b) Qual a latência total de uma instrução de load em um processador COM e SEM pipeline?
    c) Dado que podemos dividir um estágio do pipeline em dois novos com latências iguais à metade do original, qual seria o estágio a ser dividido? Qual o novo tempo de ciclo de clock do processador?

    ??? note "Foto do slide (enunciado e tabela de latências)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20100.webp)

    1. O tempo de ciclo de clock de uma versão sem pipeline é de 1010 ps (soma de todos os estágios), e de uma versão com pipeline é de 400 ps (latência do maior estágio).
    2. A latência total de uma instrução de load, sem pipeline, é de 1010 ps (igual ao tempo de ciclo de clock); com pipeline, é de 2000 ps (400 × 5 estágios).
    3. O estágio a ser dividido seria o de MEM (o de maior latência), passando a ter dois estágios de MEM de 200 ps cada; o novo tempo de ciclo de clock seria de 1200 ps.

!!! example "Exercício 2"
    Dado o seguinte fragmento de código C e respectiva implementação MIPS (todas as variáveis em memória e endereçáveis com endereço base em `$t0`):

    ```c
    A = B + C;
    D = A + E;
    ```

    ```nasm
    1  lw  $t1, 0($t0)   ; load B
    2  lw  $t2, 4($t0)   ; load C
    3  add $t3, $t1, $t2 ; add B and C, result to A
    4  sw  $t3, 8($t0)   ; store A
    5  lw  $t4, 12($t0)  ; load E
    6  add $t5, $t3, $t4 ; add A and E, result to D
    7  sw  $t5, 16($t0)  ; store D
    ```

    a) Indique as dependências leitura-após-escrita para as instruções MIPS.
    b) Indique onde as pipeline stalls (paradas) ocorrem.
    c) Reordene as instruções acima para remover os stalls no pipeline que ocorrem.

    ??? note "Foto do slide (enunciado e código)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20101.webp)

    1. Dependências: instruções 1 e 3 por `$t1`; 2 e 3 por `$t2`; 3 e 4 por `$t3`; 5 e 6 por `$t4`; 6 e 7 por `$t5`. A instrução 3 depende das instruções 1 e 2; a instrução 4 depende da 3; a instrução 6 depende das 4 e 5; a instrução 7 depende da 6.
    2. Ocorre um stall entre as instruções 1/3 e 2/3, para garantir que os valores de `$t1` e `$t2` estejam corretos (já que a instrução 3 depende dos valores gerados por elas); ocorre um stall entre 3/4, pois a instrução 4 depende do valor da 3; e ocorre um stall entre 5/6, pois a instrução 6 depende do valor da 5.
    3. Reordenando as instruções para evitar os stalls:

        ```nasm
        lw $t1, 0($t0)
        lw $t2, 4($t0)
        lw $t4, 12($t0)
        add $t3, $t1, $t2
        sw $t3, 8($t0)
        add $t5, $t3, $t4
        sw $t5, 16($t0)
        ```

### Detalhando hazards de dados

Utilizando a técnica de *forwarding*, surge a pergunta: como detectar quando é necessário adiantar dados, em instruções que usam a ALU? A ALU é responsável por produzir resultados no estágio EX.

**Classificando as dependências** — exemplo de dependências que exigem adiantamento (*forwarding*) entre instruções `add`/`sub`, usando os registradores de pipeline como referência:

```
sub-and:
    EX/MEM.RegisterRd = ID/EX.RegisterRs = $2
sub-or:
    MEM/WB.RegisterRd = ID/EX.RegisterRt = $2
```

??? note "Foto do slide"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20102.webp)

Deve-se adiantar dados apenas das instruções que irão de fato escrever em um registrador — examinando se o sinal `RegWrite` está ativo. Para isso, é preciso examinar o campo de controle de WB do registrador de pipeline durante os estágios de EX e MEM: `EX/MEM.RegWrite` e `MEM/WB.RegWrite`.

??? note "Foto do slide"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20103.webp)

Além disso, só se deve adiantar o dado se o `rd` da instrução anterior não for `$zero`. Para implementar o adiantamento, é necessário um MUX e sinais de controle que selecionem entre os valores do banco de registradores e os valores já adiantados.

**Especificando os sinais de controle:**

| Controle do MUX | Origem | Explicação |
|---|---|---|
| `ForwardA = 00` | ID/EX | O primeiro operando da ALU vem do banco de registradores. |
| `ForwardA = 10` | EX/MEM | O primeiro operando é adiantado do resultado da ALU anterior. |
| `ForwardA = 01` | MEM/WB | O primeiro operando é adiantado da memória de dados ou de um resultado anterior da ALU. |
| `ForwardB = 00` | ID/EX | O segundo operando da ALU vem do banco de registradores. |
| `ForwardB = 10` | EX/MEM | O segundo operando é adiantado do resultado da ALU anterior. |
| `ForwardB = 01` | MEM/WB | O segundo operando é adiantado da memória de dados ou de um resultado anterior da ALU. |

??? note "Foto do slide (tabela)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20104.webp)

**Condições:**

- **Hazard em EX:**

    ```
    if (EX/MEM.RegWrite and (EX/MEM.RegisterRd ≠ 0)
      and (EX/MEM.RegisterRd = ID/EX.RegisterRs))
                ForwardA = 10
    if (EX/MEM.RegWrite and (EX/MEM.RegisterRd ≠ 0)
      and (EX/MEM.RegisterRd = ID/EX.RegisterRt))
                ForwardB = 10
    ```

    ??? note "Foto do slide"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20105.webp)

- **Hazard em MEM:**

    ```
    if (MEM/WB.RegWrite and (MEM/WB.RegisterRd ≠ 0)
      and (MEM/WB.RegisterRd = ID/EX.RegisterRs))
                ForwardA = 01
    if (MEM/WB.RegWrite and (MEM/WB.RegisterRd ≠ 0)
      and (MEM/WB.RegisterRd = ID/EX.RegisterRt))
                ForwardB = 01
    ```

    ??? note "Foto do slide"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20106.webp)

**Hazard duplo:** é importante notar que há situações em que os dois hazards (EX e MEM) acontecem ao mesmo tempo. Exemplo com três `add`s consecutivos usando `$1`:

```
add $1, $1, $2   ; o resultado dessa instrução está no estágio WB
add $1, $1, $3   ; o resultado dessa instrução está no estágio MEM
add $1, $1, $4   ; o operando fonte está no estágio ALU (EX)
```

Nesse caso, o adiantamento correto deve vir do registrador `EX/MEM` (resultado mais recente), não do `MEM/WB`.

??? note "Foto do slide"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20107.webp)

Por causa disso, a condição do hazard em MEM precisa ser alterada.

**Condições atualizadas:**

- Hazard em EX (inalterado):

    ??? note "Foto do slide"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20105.webp)

- Hazard em MEM (atualizado) — agora com a condição extra de que o hazard em EX **não** esteja ocorrendo para o mesmo registrador, garantindo prioridade ao dado mais recente:

    ```
    if (MEM/WB.RegWrite and (MEM/WB.RegisterRd ≠ 0)
      and not (EX/MEM.RegWrite and (EX/MEM.RegisterRd ≠ 0)
            and (EX/MEM.RegisterRd = ID/EX.RegisterRs))
      and (MEM/WB.RegisterRd = ID/EX.RegisterRs))
                ForwardA = 01
    if (MEM/WB.RegWrite and (MEM/WB.RegisterRd ≠ 0)
      and not (EX/MEM.RegWrite and (EX/MEM.RegisterRd ≠ 0)
            and (EX/MEM.RegisterRd = ID/EX.RegisterRt))
      and (MEM/WB.RegisterRd = ID/EX.RegisterRt))
                ForwardB = 01
    ```

    ??? note "Foto do slide"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20108.webp)

**Datapath — sem adiantamento:** fluxo de dados entre os registradores de pipeline (ID/EX, EX/MEM, MEM/WB), a ALU, a memória de dados e o banco de registradores, sem nenhum caminho extra de adiantamento.

??? note "Diagrama do datapath (sem forwarding)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20109.webp)

**Datapath — com adiantamento:** o mesmo datapath, agora com MUXes adicionais antes da ALU (controlados por `ForwardA`/`ForwardB`) e uma **unidade de forwarding** que compara os registradores `Rs`/`Rt`/`Rd` entre os estágios para decidir se o adiantamento deve vir de `EX/MEM.RegisterRd` ou `MEM/WB.RegisterRd`.

??? note "Diagrama do datapath (com forwarding)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20110.webp)

Unidade de processamento completa, com forwarding — mostrando também o bloco de **Control**, os campos WB/M/EX propagados pelos registradores de pipeline (ID/EX, EX/MEM, MEM/WB) e a unidade de forwarding recebendo `EX/MEM.RegisterRd` e `MEM/WB.RegisterRd`:

??? note "Diagrama do datapath completo com forwarding"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20111.webp)

#### Hazard load-use

Nem sempre o *forwarding* resolve todos os hazards. Exemplo:

- Leitura de `$2` após um `load` de `$2`: `lw $2, 20($1)` seguido de `and $4, $2, $5`, `or $8, $2, $6`, `add $9, $4, $2`, `slt $1, $6, $7`.
- Alguma coisa deve parar (*stall*) o pipeline para que o resultado seja o desejado — o valor só fica disponível ao final do ciclo 4 (estágio MEM do `lw`), mas seria necessário no início do ciclo 4 (estágio EX do `and`).
- A solução é parar por um ciclo e, depois, usar o forwarding para resolver o hazard.
    - Sem forwarding, mais ciclos de parada seriam necessários.

??? note "Foto do slide (diagrama de ciclos)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20112.webp)

Um caso em que o forwarding **não** resolve é o **hazard load-use**, que ocorre quando uma instrução tenta usar imediatamente o dado que está sendo carregado da memória por um `lw` anterior (ou seja, um `lw` seguido imediatamente de uma instrução que usa o registrador carregado). A condição que identifica esse hazard é:

```
ID/EX.MemRead and ((ID/EX.RegisterRt = IF/ID.RegisterRs)
                 or (ID/EX.RegisterRt = IF/ID.RegisterRt))
```

??? note "Foto do slide"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20113.webp)

Para resolver esse hazard, é preciso criar uma **unidade de detecção de hazard**, que verifica se o tipo do hazard é load-use — caso seja, insere um stall (uma bolha) entre o load e a instrução que o usa.

**Stall no pipeline:** para realizar o stall, primeiro é preciso identificá-lo no estágio de ID. Caso positivo, forçam-se os valores do sinal de controle no registrador ID/EX para zero — com isso, os estágios de EX, MEM e WB executam uma instrução `nop` (*no-operation*), e os sinais se propagam para os demais registradores de pipeline, efetivando o stall. Apesar de reduzir o desempenho, stalls são necessários para garantir resultados corretos.

Unidade de processamento completa, com forwarding e detecção de hazard — a **hazard detection unit** recebe `ID/EX.MemRead` e os registradores `Rs`/`Rt` do estágio IF/ID, e controla o MUX que zera os sinais de controle (`Control`) e o `PCWrite`/`IF/DWrite` para congelar o PC e o registrador IF/ID quando um stall é necessário:

??? note "Diagrama do datapath completo com forwarding e detecção de hazard"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20114.webp)

### Detalhando hazards de controle

Entre as estratégias para solucionar hazards de controle, a menos custosa e mais eficiente no pior caso é a de *branch prediction* usando previsão **dinâmica**. Para implementá-la, é preciso de um **buffer de predição de desvio**: uma pequena área de memória indexada pela porção baixa do endereço da instrução de branch, contendo um bit que indica se o desvio ocorreu recentemente. Se a predição estiver incorreta, as instruções preditas são descartadas (*flush*) e os bits do buffer são atualizados.

**Preditor de 1 bit** — histórico curto; pode errar a predição duas vezes consecutivas em certos cenários (por exemplo: o preditor tem o bit em 0, apostando que o desvio não será tomado na última iteração de um loop — o que não acontece, atualizando o bit para 1; na próxima vez que o loop é executado, o preditor erra novamente, de forma simétrica, em sua primeira e última iteração).

**Preditor de 2 bits** — só muda a previsão quando ocorrem 2 erros consecutivos, sendo mais resiliente a esse tipo de oscilação. É uma máquina de 4 estados: `Predict taken` (forte) → `Not taken` → `Predict taken` (fraco) → `Not taken` → `Predict not taken` (fraco); e simetricamente `Predict not taken` (forte) → `Taken` → `Predict not taken` (fraco) → `Taken` → `Predict taken` (fraco). Só muda de "forte" para o lado oposto após dois erros consecutivos.

??? note "Diagrama de estados do preditor de 2 bits"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20115.webp)

!!! example "Exercício"
    Considere três esquemas de previsão de desvios: desvio não tomado, desvio tomado e previsão dinâmica. Suponha que todos eles tenham penalidade zero quando preveem corretamente e 2 ciclos quando estão errados. Suponha que a taxa de acerto média do previsor dinâmico seja de 90%. Qual previsor é a melhor escolha para os seguintes desvios?

    - Um desvio tomado com frequência de 5%
    - Um desvio tomado com frequência de 95%
    - Um desvio tomado com frequência de 70%.

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20116.webp)

    Para o primeiro desvio, o ideal é seguir a abordagem *branch not taken*, pois com ela só se erra em 5% dos casos. Para o segundo desvio, o ideal é a abordagem *branch taken*, também errando apenas 5% dos casos. Para o último desvio, o ideal é a predição dinâmica, errando apenas 10% dos casos — enquanto *branch not taken* erraria 70% e *branch taken* erraria 30%.

### Exceções

**Exceções** são eventos inesperados que exigem uma mudança no fluxo de execução das instruções — e são tratadas como mais uma forma de hazard de controle. Podem ser internas (opcode inválido, overflow, `syscall` etc.) ou externas — as **interrupções**, originadas por um dispositivo de E/S externo.

**Manipulação de exceções sem afetar o desempenho.** Quando uma exceção ocorre, é preciso:

1. Salvar o endereço da instrução que gerou a exceção no registrador **Exception Program Counter (EPC)**.
2. Salvar a indicação do problema no **registrador de causa** (*cause register*) — por exemplo, 10 para opcode inválido, 12 para overflow etc.
3. Pular para a rotina de tratamento (*handler*, que diagnostica, trata e resolve o problema) no endereço `0x80000180`. Esse endereço específico é pré-definido como ponto de entrada para o tratamento de exceções em **modo kernel**.

!!! note "Modo kernel"
    É um dos modos de operação de um processador, que oferece acesso completo e irrestrito aos recursos do hardware que podem afetar a integridade do sistema. É usado para realizar tarefas críticas, como gerenciar dispositivos de hardware, memória e outros recursos essenciais. Na arquitetura do processador, existe um bit de modo em um registrador especial que controla esse comportamento: valor 0 para modo kernel e valor 1 para modo usuário.

Como alternativa a um único endereço fixo, pode-se usar um **vetor de interrupções** — uma tabela de endereços que indica onde estão localizadas as rotinas de tratamento para diferentes interrupções ou exceções. Exemplo:

| Exception type | Exception vector address (in hex) |
|---|---|
| Undefined instruction | 8000 0000$_{hex}$ |
| Arithmetic overflow | 8000 0180$_{hex}$ |

??? note "Foto do slide (tabela)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20117.webp)

Para realizar o *flush* ao tratar exceções, são adotados novos sinais de controle:

- **`IF.flush`** — limpa as instruções no estágio IF.
- **`ID.flush`** — limpa as instruções no estágio ID (ou integra-se com a unidade de detecção de hazard).
- **`EX.flush`** — limpa as instruções no estágio EX, prevenindo que a instrução ali presente escreva seu resultado no estágio WB (via uma entrada no MUX que zera os sinais de controle).

Além disso, é preciso salvar os valores do registrador de causa e do EPC, e transferir o controle para a rotina de tratamento por meio de um novo MUX no PC, com uma das entradas sendo `0x80000180`.

Datapath com suporte a exceções — acrescenta os sinais `IF.Flush`, `ID.Flush` e `EX.Flush`, os registradores `Cause` e `EPC`, e um MUX adicional no PC com a entrada `80000180` para desviar à rotina de tratamento:

??? note "Diagrama do datapath com suporte a exceções"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20118.webp)

### Paralelismo a nível de instrução (ILP)

**ILP** é a capacidade do processador de executar múltiplas instruções ao mesmo tempo, aproveitando a sobreposição de tarefas do pipeline. Existem duas formas principais de aumentar o ILP:

1. **Pipeline mais profundo** — mais estágios, com menos trabalho por estágio e, consequentemente, menor ciclo de clock.
2. **Múltipla emissão (*Multiple Issue*)** — o processador é projetado para emitir várias instruções por ciclo de clock (em vez de apenas uma), por meio da replicação de componentes internos (várias ALUs, unidades de memória etc.), permitindo que várias instruções sejam iniciadas simultaneamente.

Nessa segunda abordagem, surge a métrica **IPC** (*Instructions Per Cycle*), que mede a eficiência média de instruções por ciclo de clock — o inverso do CPI. Por exemplo, `CPI = 0,25` significa `IPC = 4`.

Existem duas formas de múltipla emissão:

- **Múltipla emissão estática** — o compilador agrupa instruções para serem emitidas juntas, empacotando-as em "lotes" de emissão, e já detecta e evita hazards em tempo de compilação.
- **Múltipla emissão dinâmica (superescalar)** — a própria CPU examina o fluxo de instruções em tempo de execução e escolhe quais emitir em cada ciclo; o compilador ainda pode ajudar reorganizando as instruções, mas a CPU resolve os hazards com técnicas avançadas em tempo de execução.
