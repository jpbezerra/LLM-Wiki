# SINCRONIZAÇÃO E COMUNICAÇÃO ENTRE PROCESSOS

## Condições de corrida

Quando múltiplos processos ou threads acessam e manipulam dados compartilhados concorrentemente, e o resultado final dessa manipulação depende da ordem (não determinística) em que as operações ocorrem, diz-se que existe uma **condição de corrida (*race condition*)**. Um padrão clássico onde isso ocorre é o de **produtor/consumidor**: um processo gravador escreve dados em um buffer compartilhado, um processo leitor os lê, e os dois precisam de **sincronização** para não acessar o buffer ao mesmo tempo de forma inconsistente.

??? note "Diagrama: processo gravador/leitor sincronizados via buffer"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20176.webp)

!!! example
    Dois processos incrementam uma variável compartilhada `contador`, cujo valor inicial é 5. Cada incremento é, na verdade, composto por três operações de baixo nível: ler o valor atual de `contador`, somar 1, e escrever o novo valor de volta. Se os dois processos executarem essas três operações de forma intercalada — por exemplo, ambos lerem o valor 5 antes que qualquer um escreva o resultado — o valor final de `contador` pode acabar sendo 6, em vez do 7 esperado, porque uma das atualizações foi "perdida".

## Região crítica e exclusão mútua

O trecho de código em que um processo acessa recursos compartilhados é chamado de **região crítica** (*critical section*). Para evitar condições de corrida, é necessário garantir a **exclusão mútua**: apenas um processo (ou thread) pode executar dentro da sua região crítica referente a um dado recurso compartilhado por vez — por exemplo, duas threads acessando a mesma estrutura de **Dados** em memória.

??? note "Diagrama: duas threads acessando dados compartilhados"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20177.webp)

Uma solução para o problema da região crítica deve satisfazer três propriedades:

1. **Exclusão mútua** — se um processo está executando em sua região crítica, nenhum outro processo pode executar na correspondente região crítica simultaneamente.
2. **Progresso** — se nenhum processo está em sua região crítica e existem processos que desejam entrar, a decisão de qual processo entrará não pode ser postergada indefinidamente.
3. **Espera limitada** — deve existir um limite para o número de vezes que outros processos podem entrar em suas regiões críticas depois que um processo solicitou entrada e antes que essa solicitação seja atendida (evitando *starvation*).

## Espera ocupada (busy waiting)

Uma abordagem simples (mas ineficiente) para sincronização é a **espera ocupada**, em que um processo fica repetidamente verificando, em um loop, se uma condição se tornou verdadeira (como uma variável de bloqueio tendo sido liberada), consumindo ciclos de CPU sem realizar trabalho útil enquanto espera. Isso contrasta com a **comunicação direta** entre processos via troca de mensagens, em que um processo chama `send(msg)` e outro chama `receive(msg)` para trocar um dado explicitamente, sem a necessidade de poll contínuo de uma variável compartilhada.

??? note "Diagrama: comunicação entre processos via send/receive de mensagem"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20178.webp)

!!! warning "Desvantagem da espera ocupada"
    Além de desperdiçar CPU, a espera ocupada pode causar o problema da **inversão de prioridade**: se um processo de alta prioridade espera ocupadamente por um recurso detido por um processo de baixa prioridade, e o escalonador não dá tempo de CPU suficiente a esse processo de baixa prioridade para que ele libere o recurso, o processo de alta prioridade pode acabar impedido de progredir por um tempo desproporcional.

## Solução por hardware: TSL

Uma forma de implementar exclusão mútua com apoio de hardware é a instrução **TSL** (*Test-and-Set Lock*), uma instrução atômica (indivisível) que lê o valor de uma variável de bloqueio e, simultaneamente, define seu novo valor — garantindo que nenhum outro processador possa intervir entre a leitura e a escrita.

!!! example "Exemplo de condição de corrida — spooler de impressão"
    Considere um **spooler directory** (diretório de impressão) com slots numerados, um ponteiro `out = 4` (próximo arquivo a imprimir) e um ponteiro `in = 7` (próximo slot livre). A sequência de eventos:

    1. O processo A lê a memória compartilhada `in = 7` e armazena na variável local `prox_vaga = 7`, e então é **preemptado** (interrompido pelo escalonador) antes de terminar.
    2. O processo B faz o mesmo: lê `in = 7`, e adiciona um novo arquivo para impressão no slot 7 do spool — e também é preemptado, já tendo atualizado `in` para 8.
    3. O processo A é retomado e, usando sua variável local desatualizada `prox_vaga = 7`, **sobrescreve** o slot 7 com seu próprio arquivo, perdendo o arquivo que B havia colocado ali, e atualiza `in = 8` novamente (redundante).

    O resultado é que o arquivo do processo B é perdido — um exemplo clássico de condição de corrida.

    ??? note "Foto do slide (diagrama do spooler directory)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20179.webp)

```c
// Pseudocódigo da instrução TSL, atômica por construção
int TSL(int *lock) {
    int old_value = *lock;
    *lock = 1;
    return old_value;
}

// Uso da TSL para exclusão mútua (com espera ocupada)
void entrar_regiao_critica(int *lock) {
    while (TSL(lock) == 1) {
        // espera ocupada: continua tentando até conseguir o lock
    }
}

void sair_regiao_critica(int *lock) {
    *lock = 0;
}
```

## Solução por software: algoritmo de Peterson

O **Algoritmo de Peterson** é uma solução puramente em software (sem necessidade de instruções especiais de hardware) para o problema da exclusão mútua entre dois processos, usando duas variáveis compartilhadas: um array `flag`, que indica se cada processo quer entrar na região crítica, e uma variável `turn`, que indica de quem é a vez. Linha do tempo típica de exclusão mútua entre dois processos: o processo A entra na região crítica em $T_1$; em $T_2$, o processo B tenta entrar mas fica bloqueado (esperando); em $T_3$, A deixa a região crítica e, nesse mesmo instante, B finalmente entra; em $T_4$, B deixa a região crítica.

??? note "Diagrama de linha do tempo: exclusão mútua entre processos A e B"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20180.webp)

```c
// Algoritmo de Peterson para 2 processos (0 e 1)
int flag[2] = {0, 0};
int turn;

void entrar_regiao_critica(int i) { // i é o id do processo (0 ou 1)
    int j = 1 - i; // id do outro processo
    flag[i] = 1;   // "eu quero entrar"
    turn = j;      // cede a vez ao outro, caso ele também queira entrar
    while (flag[j] == 1 && turn == j) {
        // espera ocupada
    }
}

void sair_regiao_critica(int i) {
    flag[i] = 0; // "eu não quero mais entrar"
}
```

!!! note
    O algoritmo de Peterson satisfaz as três propriedades desejadas (exclusão mútua, progresso e espera limitada) para dois processos, mas, na prática, processadores modernos com múltiplos núcleos e reordenação de instruções podem exigir barreiras de memória adicionais para que ele funcione corretamente — por isso, raramente é usado diretamente em sistemas reais, servindo principalmente como exercício didático.

## Semáforos

Como as soluções baseadas em espera ocupada são ineficientes, Dijkstra propôs os **semáforos**: uma variável inteira, manipulada apenas por duas operações atômicas, tradicionalmente chamadas de `P` (ou `wait`/`down`) e `V` (ou `signal`/`up`). Implementação típica da TSL em assembly (`enter_region`/`leave_region`):

```
enter_region:
    TSL REGISTER, LOCK     ; copia lock para o registrador e põe lock em 1
    CMP REGISTER, #0       ; lock valia zero?
    JNE enter_region       ; se fosse diferente de zero, lock estaria ligado; continue no laço
    RET                    ; retorna a quem chamou; entrou na região crítica

leave_region:
    MOVE LOCK, #0          ; coloque 0 em lock
    RET                    ; retorna a quem chamou
```

??? note "Foto do slide (assembly da TSL)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20181.webp)

```c
// Semântica das operações de um semáforo S
void P(Semaforo *S) { // wait / down
    S->valor--;
    if (S->valor < 0) {
        // o processo é bloqueado e colocado em uma fila de espera
        bloquear_processo();
    }
}

void V(Semaforo *S) { // signal / up
    S->valor++;
    if (S->valor <= 0) {
        // acorda um dos processos bloqueados na fila de espera
        acordar_processo();
    }
}
```

Diferente da espera ocupada, quando um processo não pode decrementar o semáforo (porque seu valor já é 0 ou negativo), ele é **bloqueado** pelo sistema operacional e colocado em uma fila de espera, liberando a CPU para outros processos — e só é "acordado" quando outro processo executa a operação `V`.

Existem dois tipos de semáforos:

- **Semáforo binário (mutex)** — assume apenas os valores 0 ou 1, funcionando como um cadeado simples que garante exclusão mútua para um único recurso.
- **Semáforo contador (ou geral)** — pode assumir qualquer valor inteiro, usado para controlar o acesso a um *pool* de múltiplas instâncias de um mesmo tipo de recurso (por exemplo, um conjunto de N conexões disponíveis em um banco de dados).

!!! example "Solução alternativa ao problema da região crítica (variável `turn`)"
    ```c
    // Processo 0                              // Processo 1
    while (TRUE) {                             while (TRUE) {
        while (turn != 0);  /* laço */             while (turn != 1);  /* laço */
        critical_region();                         critical_region();
        turn = 1;                                   turn = 0;
        noncritical_region();                       noncritical_region();
    }                                           }
    ```

    Solução proposta para o problema da região crítica: (a) Processo 0; (b) Processo 1. Em ambos os casos, não deixe de observar os ponto-e-vírgulas concluindo os comandos `while`.

    ??? note "Foto do slide (código)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20182.webp)

## O problema do produtor-consumidor

O **problema do produtor-consumidor** (também chamado de *bounded buffer problem*) é um problema clássico de sincronização, em que um ou mais processos **produtores** geram itens e os colocam em um *buffer* compartilhado de tamanho fixo, enquanto um ou mais processos **consumidores** retiram itens desse buffer para processá-los. O **Algoritmo de Peterson**, por completo, usa um array `interested[]` (em vez de apenas `turn`) para que cada processo registre seu interesse em entrar na região crítica, além da variável `turn`:

```c
#define FALSE 0
#define TRUE  1
#define N     2              /* número de processos */

int turn;                    /* de quem é a vez? */
int interested[N];           /* todos os valores 0 (FALSE) */

void enter_region(int process) /* processo é 0 ou 1 */
{
    int other;
    other = 1 - process;         /* número do outro processo */
    interested[process] = TRUE;  /* mostra que você está interessado */
    turn = process;              /* altera o valor de turn */
    while (turn == process && interested[other] == TRUE); /* comando nulo */
}

void leave_region(int process) /* processo: quem está saindo */
{
    interested[process] = FALSE; /* indica a saída da região crítica */
}
```

??? note "Foto do slide (algoritmo de Peterson completo)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20183.webp)

Esse problema exige coordenação em duas frentes: o produtor não pode inserir itens se o buffer estiver cheio, e o consumidor não pode retirar itens se o buffer estiver vazio. Uma tentativa de solução **sem semáforos**, usando apenas um contador `count` e as primitivas `sleep()`/`wakeup()`, é **falha** (sujeita a condição de corrida, pois o teste e a atualização de `count` não são atômicos):

```c
#define N 100           /* número de lugares no buffer */
int count = 0;          /* número de itens no buffer */

void producer(void) {
    int item;
    while (TRUE) {
        item = produce_item();         /* gera o próximo item */
        if (count == N) sleep();       /* se o buffer estiver cheio, vá dormir */
        insert_item(item);             /* ponha um item no buffer */
        count = count + 1;             /* incremente o contador de itens no buffer */
        if (count == 1) wakeup(consumer); /* o buffer estava vazio? */
    }
}

void consumer(void) {
    int item;
    while (TRUE) {
        if (count == 0) sleep();       /* se o buffer estiver vazio, vá dormir */
        item = remove_item();          /* retire o item do buffer */
        count = count - 1;             /* decresça de um o contador de itens no buffer */
        if (count == N - 1) wakeup(producer); /* o buffer estava cheio? */
        consume_item(item);            /* imprima o item */
    }
}
```

A solução clássica (correta) usa **três semáforos**:

- `cheio` — conta o número de posições ocupadas do buffer (inicialmente 0).
- `vazio` — conta o número de posições livres do buffer (inicialmente igual à capacidade N do buffer).
- `mutex` — semáforo binário que garante exclusão mútua ao acessar o buffer (evitando que produtor e consumidor manipulem a estrutura do buffer simultaneamente).

??? note "Foto do slide (solução falha com sleep/wakeup)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20184.webp)

```c
// Problema do produtor-consumidor com semáforos
Semaforo vazio = N; // N posições livres inicialmente
Semaforo cheio = 0; // nenhuma posição ocupada inicialmente
Semaforo mutex = 1; // exclusão mútua no acesso ao buffer

void produtor() {
    while (true) {
        item = produzir_item();
        P(&vazio);  // espera por uma posição livre
        P(&mutex);  // entra na região crítica
        inserir_no_buffer(item);
        V(&mutex);  // sai da região crítica
        V(&cheio);  // sinaliza que há mais um item disponível
    }
}

void consumidor() {
    while (true) {
        P(&cheio);  // espera por um item disponível
        P(&mutex);  // entra na região crítica
        item = retirar_do_buffer();
        V(&mutex);  // sai da região crítica
        V(&vazio);  // sinaliza que há mais uma posição livre
        consumir_item(item);
    }
}
```

!!! warning "Ordem das operações P"
    É fundamental que as operações `P(&vazio)`/`P(&cheio)` sejam feitas **antes** de `P(&mutex)`, e nunca depois — caso contrário, pode ocorrer um **deadlock**: por exemplo, se o produtor adquirisse primeiro o `mutex` e depois tentasse `P(&vazio)` com o buffer cheio, ele ficaria bloqueado segurando o `mutex`, impedindo que o consumidor jamais conseguisse esvaziar o buffer (já que o consumidor também precisa do `mutex` para retirar itens).

## Monitores

Um **monitor** é uma construção de sincronização de mais alto nível do que semáforos, geralmente oferecida diretamente por linguagens de programação (como Java, com blocos `synchronized`). Um monitor agrupa, em uma única estrutura, os dados compartilhados e os procedimentos que os manipulam, garantindo automaticamente que apenas um processo (ou thread) possa estar executando qualquer um desses procedimentos por vez — a exclusão mútua é imposta pelo próprio compilador/runtime, e não precisa ser gerenciada manualmente pelo programador. Antes disso, pode-se ilustrar a fila de processos esperando por um semáforo `S`: um processo que deseja entrar na região crítica executa `DOWN(S)` — se `S > 0`, acessa a região crítica diretamente; se `S = 0`, é colocado na fila de espera. Ao sair, o processo executa `UP(S)`, o que libera um processo da fila de espera (se houver algum).

??? note "Diagrama: fila de espera de um semáforo (DOWN/UP)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20185.webp)

Monitores também oferecem **variáveis de condição**, que permitem que um processo seja bloqueado dentro do monitor até que uma determinada condição se torne verdadeira, e sejam "acordados" por outro processo quando essa condição é satisfeita — de forma análoga ao papel dos semáforos no problema produtor-consumidor, mas com a exclusão mútua do acesso aos dados compartilhados garantida automaticamente pela linguagem.

!!! tip "Semáforos vs. monitores"
    Semáforos são um mecanismo de sincronização de baixo nível, flexível, mas propenso a erros (como esquecer de liberar um semáforo, ou inverter a ordem das operações `P`/`V`). Monitores reduzem esses erros ao encapsular a exclusão mútua na própria estrutura da linguagem, facilitando a escrita de código concorrente correto, ainda que com um pouco menos de flexibilidade.

## Comunicação entre processos (IPC)

Além de sincronizar o acesso a recursos compartilhados, processos frequentemente precisam **trocar dados** entre si — o que é chamado de **Comunicação Interprocessos (IPC — *Interprocess Communication*)**. Como, em geral, processos não compartilham memória (diferente de threads), são necessários mecanismos específicos para essa comunicação. Exemplo (Pascal-like) de um semáforo usado para sincronizar leitura de dados: a execução paralela (`PARBEGIN`/`PAREND`) de `Solicita_Leitura` (que faz `DOWN(Evento)`) e `Le_Dados` (que faz `UP(Evento)`) garante que a leitura só ocorra após o evento ser sinalizado.

??? note "Foto do slide (exemplo Pascal-like de semáforo)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20186.webp)

- **Pipes** — um canal de comunicação unidirecional entre dois processos relacionados (geralmente processo pai e filho), em que a saída de um processo é usada como entrada do outro (como o operador `|` no terminal Unix).

    A solução completa do produtor-consumidor com semáforos, em C: três semáforos (`mutex = 1`, `empty = N`, `full = 0`) coordenam o acesso ao buffer circular de tamanho `N`.

    ```c
    #define N 100                 /* número de lugares no buffer */
    typedef int semaphore;        /* semáforos são um tipo especial de int */
    semaphore mutex = 1;          /* controla o acesso à região crítica */
    semaphore empty = N;          /* conta os lugares vazios no buffer */
    semaphore full = 0;           /* conta os lugares preenchidos no buffer */

    void producer(void) {
        int item;
        while (TRUE) {
            item = produce_item();   /* gera algo para pôr no buffer */
            down(&empty);            /* decresce o contador empty */
            down(&mutex);            /* entra na região crítica */
            insert_item(item);       /* põe novo item no buffer */
            up(&mutex);               /* sai da região crítica */
            up(&full);                /* incrementa o contador de lugares preenchidos */
        }
    }

    void consumer(void) {
        int item;
        while (TRUE) {
            down(&full);              /* decresce o contador full */
            down(&mutex);             /* entra na região crítica */
            item = remove_item();     /* pega item do buffer */
            up(&mutex);                /* sai da região crítica */
            up(&empty);                /* incrementa o contador de lugares vazios */
            consume_item(item);       /* faz algo com o item */
        }
    }
    ```

    ??? note "Foto do slide (solução completa em C)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20187.webp)

- **Memória compartilhada** — uma região de memória física é mapeada no espaço de endereçamento de múltiplos processos, permitindo que eles leiam e escrevam diretamente nos mesmos dados. É o mecanismo de IPC mais rápido, mas exige sincronização explícita (via semáforos ou outras primitivas) para evitar condições de corrida, já que o sistema operacional não garante nenhuma coordenação automática sobre o conteúdo dessa memória. Estrutura geral de um **monitor**: processos aguardam em uma fila de entrada para acessar um dos procedimentos do monitor (cada um executando com exclusão mútua automática), que compartilham a declaração de variáveis globais e a inicialização de variáveis do monitor. Em pseudocódigo:

    ```
    monitor example
        integer i;
        condition c;

        procedure producer();
        ...
        end;

        procedure consumer();
        ...
        end;
    end monitor;
    ```

    ??? note "Diagrama e sintaxe de um monitor"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20188.webp)

- **Troca de mensagens (*message passing*)** — processos se comunicam enviando e recebendo mensagens explícitas, por meio de chamadas de sistema como `send()` e `receive()`, sem a necessidade de compartilhar memória diretamente. É mais lenta do que a memória compartilhada (envolve cópias de dados e, geralmente, chamadas de sistema), mas mais simples de usar corretamente e mais adequada para processos em máquinas distintas (comunicação em rede). Exemplo de monitor com **variáveis de condição** (`Cheio`, `Vazio`) para o produtor-consumidor:

    ```
    MONITOR Condicional;
        VAR Cheio, Vazio: (* Variáveis especiais de condição *);

        PROCEDURE Produz;
        BEGIN
            IF (Cont = TamBuf) THEN WAIT(Cheio);
            ...
            IF (Cont = 1) THEN SIGNAL(Vazio);
        END;

        PROCEDURE Consome;
        BEGIN
            IF (Cont = 0) THEN WAIT(Vazio);
            ...
            IF (Cont = TamBuf - 1) THEN SIGNAL(Cheio);
        END;

    BEGIN
    END.
    ```

    ??? note "Foto do slide (monitor com variáveis de condição)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20189.webp)

- **Sockets** — uma abstração de comunicação bidirecional, amplamente usada para comunicação em rede entre processos (potencialmente em máquinas diferentes), seguindo o modelo cliente-servidor.

| Mecanismo | Velocidade | Complexidade de uso | Escopo típico |
|---|---|---|---|
| Pipes | Média | Baixa | Processos relacionados, na mesma máquina |
| Memória compartilhada | Alta | Alta (exige sincronização manual) | Processos na mesma máquina |
| Troca de mensagens | Baixa/Média | Baixa | Processos na mesma máquina ou em rede |
| Sockets | Baixa/Média | Média | Processos em rede |

Solução completa do produtor-consumidor usando um **monitor** (`ProducerConsumer`), com `condition full, empty` e os procedimentos `insert`/`remove` encapsulando toda a exclusão mútua — os procedimentos `producer`/`consumer` apenas chamam `ProducerConsumer.insert(item)` e `ProducerConsumer.remove`, sem se preocupar com locks:

```
monitor ProducerConsumer
    condition full, empty;
    integer count;

    procedure insert(item: integer);
    begin
        if count = N then wait(full);
        insert_item(item);
        count := count + 1;
        if count = 1 then signal(empty)
    end;

    function remove: integer;
    begin
        if count = 0 then wait(empty);
        remove = remove_item;
        count := count - 1;
        if count = N - 1 then signal(full)
    end;

    count := 0;
end monitor;

procedure producer;              procedure consumer;
begin                             begin
    while true do                     while true do
    begin                              begin
        item = produce_item;               item = ProducerConsumer.remove;
        ProducerConsumer.insert(item)      consume_item(item)
    end                                end
end;                               end;
```

??? note "Foto do slide (solução completa com monitor)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20190.webp)
