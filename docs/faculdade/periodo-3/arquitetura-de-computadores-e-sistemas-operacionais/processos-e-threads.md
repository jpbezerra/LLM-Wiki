# PROCESSOS E THREADS

## O conceito de processo

Um **processo** é a abstração fundamental de um programa em execução. Enquanto um *programa* é um conjunto estático de instruções armazenado em disco, um *processo* é a instância dinâmica desse programa, incluindo seu código, seus dados, seu estado atual (valores de registradores, PC) e os recursos que ele está utilizando (memória alocada, arquivos abertos, etc.). Na **multiprogramação**, embora exista fisicamente apenas um contador de programa (PC) no hardware, o SO mantém o modelo conceitual de vários processos sequenciais independentes, cada um com seu próprio PC lógico — alternando entre eles ao longo do tempo (cada processo roda em períodos intercalados, não simultâneos, em um único núcleo).

??? note "Diagrama: multiprogramação de 4 processos (A, B, C, D)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20165.webp)

### Bloco de controle de processo (PCB)

Para gerenciar os processos, o sistema operacional mantém, para cada um deles, uma estrutura de dados chamada **Bloco de Controle de Processo (PCB — *Process Control Block*)**, que armazena todas as informações necessárias para suspender e retomar a execução de um processo a qualquer momento. Entre as informações contidas no PCB, estão:

- Identificador do processo (**PID**).
- Estado atual do processo.
- Valor do *program counter* (PC) e dos demais registradores da CPU.
- Informações de escalonamento (prioridade, ponteiros para filas de escalonamento).
- Informações de gerência de memória (tabelas de página, limites de memória alocada).
- Informações de contabilização (tempo de CPU usado, limites de tempo).
- Informações de E/S (dispositivos alocados, lista de arquivos abertos).

O PCB é dividido conceitualmente em **contexto de software** (nome, PID, owner/UID, prioridade de execução, data/hora de criação, tempo de processador, quotas, privilégios) e **contexto de hardware** (registradores gerais, registrador PC, registrador SP, registrador de status), além do **espaço de endereçamento** (endereços de memória principal alocados) e do próprio programa.

??? note "Diagrama circular do PCB (contexto de software e hardware)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20166.webp)

### Estados de um processo

Durante sua execução, um processo transita entre diferentes **estados**:

| Estado | Descrição |
|---|---|
| **Novo** | O processo está sendo criado. |
| **Pronto (*ready*)** | O processo está na memória, apto a executar, mas aguardando que a CPU seja alocada a ele pelo escalonador. |
| **Em execução (*running*)** | O processo está de fato sendo executado pela CPU. |
| **Bloqueado/em espera (*waiting*)** | O processo está esperando a ocorrência de algum evento (ex.: término de uma operação de E/S), e não pode continuar até que esse evento ocorra. |
| **Terminado** | O processo concluiu sua execução (ou foi encerrado), liberando os recursos que utilizava. |

Exemplo de troca de contexto entre dois processos A e B: enquanto A está "executando", o SO salva os registradores do Processo A e carrega os registradores do Processo B, que passa a "executar"; quando é a vez de voltar para A, o SO salva os registradores de B e recarrega os de A.

??? note "Diagrama: troca de contexto entre Processo A e Processo B"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20167.webp)

A transição entre os estados "em execução" e "pronto", bem como entre "pronto" e "bloqueado", é controlada pelo **escalonador** do sistema operacional, detalhado mais adiante na seção de Gerência de Processador.

## Troca de contexto

Sempre que o sistema operacional decide suspender a execução de um processo (para executar outro, ou por causa de um bloqueio) e depois retomá-la, é necessário realizar uma **troca de contexto (*context switch*)**: salvar o estado completo do processo atual (registradores, PC, etc.) no seu PCB, e carregar o estado salvo do próximo processo a ser executado. Na linha do tempo: o processo $P_0$ está executando até ocorrer uma interrupção ou chamada de sistema — o SO salva o estado no $PCB_0$ e recarrega o estado de $PCB_1$, passando a execução para $P_1$ (que fica ocioso até esse momento); quando $P_1$ sofre uma nova interrupção/chamada de sistema, o SO salva o estado em $PCB_1$ e restaura o estado de $PCB_0$, retomando $P_0$.

??? note "Diagrama: linha do tempo da troca de contexto entre P0 e P1"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20168.webp)

!!! warning "Custo da troca de contexto"
    A troca de contexto é uma operação de **puro overhead** — ou seja, não realiza trabalho útil para nenhum processo, apenas transfere o controle da CPU. Seu custo depende da complexidade do sistema operacional e das características do hardware (como a presença de suporte dedicado para troca rápida de contexto). Minimizar a frequência e o custo das trocas de contexto é uma das preocupações centrais no projeto de escalonadores eficientes.

## Criação e término de processos

Um processo pode criar novos processos, chamados de **processos filhos**, formando uma hierarquia (uma árvore de processos). No modelo Unix/Linux, a chamada de sistema `fork()` cria um processo filho que é uma cópia quase idêntica do processo pai (mesmo código, dados e estado), e a chamada `exec()` é usada para substituir a imagem de memória do processo filho por um novo programa. Processos mudam de estado devido a eventos **voluntários** (originados pelo próprio processo) ou **involuntários** (originados pelo SO): (1) o processo bloqueia aguardando uma entrada (Em execução → Bloqueado); (2) o escalonador seleciona outro processo (Em execução → Pronto); (3) o escalonador seleciona esse processo (Pronto → Em execução); (4) a entrada torna-se disponível (Bloqueado → Pronto).

??? note "Diagrama de transição de estados (Em execução / Bloqueado / Pronto)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20169.webp)

Um processo pode terminar de forma normal (concluindo sua execução e chamando `exit()`) ou de forma anormal (por um erro fatal, ou por ser encerrado por outro processo — por exemplo, via `kill()`). Quando um processo termina, seus recursos (memória, arquivos abertos) são liberados pelo sistema operacional.

Um processo pode terminar de forma normal (concluindo sua execução e chamando `exit()`) ou de forma anormal (por um erro fatal, ou por ser encerrado por outro processo — por exemplo, via `kill()`). Quando um processo termina, seus recursos (memória, arquivos abertos) são liberados pelo sistema operacional. Exemplo clássico em C (Unix), criando 50.000 processos filhos com `fork()`, tratando erro de criação, e usando `waitpid()` no pai para aguardar cada filho:

```c
#include <stdio.h>
#include <stdlib.h>
#define NFORKS 50000

void do_nothing() {
    int i;
    i = 0;
}

int main(int argc, char *argv[]) {
    int pid, j, status;

    for (j=0; j<NFORKS; j++) {
        /*** error handling ***/
        if ((pid = fork()) < 0) {
            printf("fork failed with error code= %d\n", pid);
            exit(0);
        }
        /*** this is the child of the fork ***/
        else if (pid == 0) {
            do_nothing();
            exit(0);
        }
        /*** this is the parent of the fork ***/
        else {
            waitpid(pid, status, 0);
        }
    }
}
```

??? note "Foto do slide (código-fonte)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20170.webp)

## Threads

Uma **thread** é um fluxo de execução dentro de um processo. Um processo pode conter uma ou mais threads, e todas as threads de um mesmo processo compartilham o mesmo espaço de endereçamento (código, dados globais, arquivos abertos), mas cada thread mantém seu próprio contexto de execução individual: seu próprio conjunto de registradores, seu próprio *program counter* e sua própria pilha.

| Característica | Processo | Thread |
|---|---|---|
| Espaço de endereçamento | Próprio e isolado | Compartilhado com as demais threads do processo |
| Comunicação entre entidades | Mais custosa (IPC) | Mais simples e rápida (memória compartilhada) |
| Criação/troca de contexto | Mais custosa | Mais leve e rápida |
| Isolamento/robustez | Alto (falha em um processo não afeta outros) | Baixo (falha em uma thread pode comprometer todo o processo) |

A principal vantagem de usar threads, em vez de múltiplos processos, é o menor custo de criação, troca de contexto e comunicação entre elas, já que compartilham o mesmo espaço de memória.

### Modelos de threading: ULT vs. KLT

Existem duas abordagens principais para implementar threads:

- **ULT (*User-Level Threads*)** — as threads são gerenciadas inteiramente por uma biblioteca em nível de usuário, sem que o kernel saiba de sua existência (o kernel só "vê" o processo como um todo). A troca de contexto entre threads é muito rápida, pois não exige uma chamada de sistema. A desvantagem é que, se uma thread faz uma chamada de sistema bloqueante, **todo o processo** (e todas as suas threads) é bloqueado, já que o kernel não distingue entre as threads individuais. Nesse modelo, o sistema supervisor/biblioteca mantém uma **tabela de threads** no espaço do usuário; o núcleo só enxerga o processo como um todo, através de sua **tabela de processos** no espaço do núcleo.

    ??? note "Diagrama: threads em nível de usuário (ULT) — tabela de threads na biblioteca"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20172.webp)

- **KLT (*Kernel-Level Threads*)** — o próprio kernel conhece e gerencia cada thread individualmente, escalonando-as de forma independente. Isso resolve o problema do bloqueio total, permitindo que outras threads do mesmo processo continuem executando mesmo que uma delas esteja bloqueada — mas tem um custo maior de criação e troca de contexto, já que cada operação exige uma chamada de sistema. Nesse modelo, tanto a **tabela de processos** quanto a **tabela de threads** residem no núcleo, que gerencia as threads diretamente.

    ??? note "Diagrama: threads em nível de núcleo (KLT) — tabela de threads no núcleo"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20173.webp)

- **Modelo híbrido (*many-to-many*)** — combina as duas abordagens, mapeando um número de threads de usuário para um número (geralmente menor) de threads de kernel, buscando um equilíbrio entre a leveza do modelo ULT e a concorrência real do modelo KLT. Várias threads de múltiplos usuários são multiplexadas sobre uma (ou poucas) thread(s) de núcleo.

    ??? note "Diagrama: threads de múltiplos usuários sobre thread(s) de núcleo (híbrido)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20174.webp)

Um processo pode ter múltiplas threads, cada uma com seu próprio **contexto de hardware** (registradores), mas todas compartilhando o mesmo **contexto de software** e **espaço de endereçamento**.

??? note "Diagrama: múltiplas threads compartilhando o espaço de endereçamento de um processo"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20171.webp)

| Modelo | Mapeamento | Vantagem | Desvantagem |
|---|---|---|---|
| **ULT** (many-to-one) | N threads de usuário → 1 thread de kernel | Troca de contexto muito rápida | Bloqueio de uma thread bloqueia o processo inteiro; não aproveita múltiplos núcleos |
| **KLT** (one-to-one) | 1 thread de usuário → 1 thread de kernel | Paralelismo real, aproveitamento de múltiplos núcleos | Criação e troca de contexto mais custosas |
| **Híbrido** (many-to-many) | N threads de usuário → M threads de kernel (M ≤ N) | Equilíbrio entre os dois modelos | Maior complexidade de implementação |

## Processos vs. threads: multiprocessamento e multithreading

Em um sistema com múltiplos núcleos, tanto múltiplos processos quanto múltiplas threads de um mesmo processo podem ser executados verdadeiramente em paralelo, cada um em um núcleo diferente — e não apenas de forma intercalada (como aconteceria em um único núcleo, por meio de *time-sharing*).

Aplicações modernas costumam combinar as duas abordagens: múltiplos processos para isolar componentes críticos ou não confiáveis entre si (por exemplo, abas distintas de um navegador), e múltiplas threads dentro de cada processo para paralelizar tarefas que compartilham dados de forma intensa (por exemplo, renderização e interface gráfica de uma mesma aba). Cada thread individual mantém, no mínimo, seu próprio contador de programa, registradores, pilha e estado — enquanto itens como espaço de endereçamento, variáveis globais, arquivos abertos, processos filhos, alarmes pendentes, sinais/tratadores de sinais e informação de contabilidade são compartilhados por todas as threads do mesmo processo:

| Itens por processo | Itens por thread |
|---|---|
| Espaço de endereçamento | Contador de programa |
| Variáveis globais | Registradores |
| Arquivos abertos | Pilha |
| Processos filhos | Estado |
| Alarmes pendentes | |
| Sinais e tratadores de sinais | |
| Informação de contabilidade | |

??? note "Tabela do slide (itens por processo × itens por thread)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20175.webp)
