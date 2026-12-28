# INTRODUÇÃO AOS SISTEMAS OPERACIONAIS

## O que é um sistema operacional

Um **Sistema Operacional (SO)** é um software que atua como intermediário entre o hardware do computador e os programas de aplicação (e seus usuários), com dois objetivos principais:

- **Gerenciar os recursos do computador** — CPU, memória, dispositivos de E/S e armazenamento — de forma eficiente e justa entre os diversos programas em execução.
- **Fornecer uma máquina estendida (abstração)** — oferecendo aos programas uma interface mais simples e conveniente do que a interação direta com o hardware bruto, escondendo a complexidade e as particularidades de cada dispositivo físico.

O fluxo típico de uma chamada de sistema: a aplicação invoca uma `System Call` através de uma biblioteca, que a repassa ao núcleo do sistema operacional, o qual interage com o hardware.

??? note "Diagrama: Aplicação → Biblioteca (System Call) → Núcleo do SO → Hardware"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20157.webp)

## Modos de operação: kernel e usuário

Para proteger a integridade do sistema, a maioria dos processadores modernos oferece pelo menos dois modos de operação:

- **Modo kernel (ou modo supervisor)** — permite acesso irrestrito a todo o hardware e a todas as instruções do processador, incluindo instruções privilegiadas (como manipular registradores de controle de memória ou desabilitar interrupções). É nesse modo que o núcleo do sistema operacional é executado.
- **Modo usuário** — restringe o acesso direto ao hardware; programas de aplicação são executados nesse modo, e qualquer necessidade de acesso a um recurso protegido precisa ser solicitada ao sistema operacional por meio de uma **chamada de sistema** (*system call*).

O fluxo detalhado de uma system call: o programa do usuário invoca a *system call*, o que (1) salva o contexto dos registradores, (2) altera o modo do processador para kernel, (3) executa a rotina do sistema correspondente, (4) altera o modo do processador de volta para usuário, e (5) restaura o contexto dos registradores antes de retornar ao programa do usuário.

??? note "Diagrama: fluxo detalhado de uma system call"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20158.webp)

!!! note "Chamadas de sistema (system calls)"
    São o mecanismo pelo qual um programa em modo usuário solicita um serviço do sistema operacional — por exemplo, abrir um arquivo, alocar memória ou criar um novo processo. A chamada de sistema causa uma **troca de modo**, temporariamente elevando o privilégio de execução para modo kernel, de forma controlada, para que o SO possa atender à solicitação em segurança e depois devolver o controle ao programa em modo usuário.

O **POSIX** (*Portable Operating System Interface*) é um conjunto de padrões que define uma interface de chamadas de sistema comum, visando garantir portabilidade de programas entre diferentes sistemas operacionais do tipo Unix (Linux, macOS, BSD, entre outros).

As principais funções do SO e as system calls típicas associadas a cada uma:

| Funções | System calls |
|---|---|
| Gerência de processos e threads | Criação e eliminação de processos e threads; alteração das características de processos e threads; sincronização e comunicação entre processos e threads; obtenção de informações sobre processos e threads. |
| Gerência de memória | Alocação e desalocação de memória. |
| Gerência do sistema de arquivos | Criação e eliminação de arquivos e diretórios; alteração das características de arquivos e diretórios; abrir e fechar arquivos; leitura e gravação em arquivos; obtenção de informações sobre arquivos e diretórios. |
| Gerência de dispositivos | Alocação e desalocação de dispositivos; operações de entrada/saída em dispositivos; obtenção de informações sobre dispositivos. |

??? note "Tabela do slide (funções do SO × system calls)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20159.webp)

## Arquiteturas de kernel

Existem diferentes formas de organizar internamente o núcleo (*kernel*) de um sistema operacional:

| Arquitetura | Características | Exemplos |
|---|---|---|
| **Monolítica** | Todo o SO (gerenciamento de processos, memória, sistema de arquivos, drivers) executa em um único espaço de endereçamento, em modo kernel. Mais rápida (menos trocas de contexto), porém menos modular e mais vulnerável — uma falha em qualquer componente pode comprometer todo o sistema. | Linux, versões antigas do Unix. |
| **Microkernel** | Apenas as funcionalidades essenciais (comunicação entre processos, escalonamento básico, gerenciamento mínimo de memória) executam em modo kernel; serviços como sistema de arquivos e drivers executam como processos separados em modo usuário, comunicando-se por troca de mensagens. Mais robusta e modular, porém com maior overhead de comunicação. | Minix, QNX, L4. |
| **Híbrida** | Combina elementos das duas abordagens: um núcleo relativamente pequeno, mas que ainda executa alguns serviços adicionais em modo kernel por razões de desempenho. | Windows NT, macOS (XNU). |
| **Exokernel** | Leva a modularidade a um extremo: o núcleo fornece apenas um conjunto mínimo de abstrações de baixo nível (alocação segura de recursos físicos), delegando praticamente toda a lógica de gerenciamento (de memória, de processos etc.) para bibliotecas executadas em nível de usuário, específicas de cada aplicação. | Projetos de pesquisa acadêmica (ex.: MIT Exokernel). |

As aplicações, em modo usuário, acessam o sistema por meio da *system call*; abaixo da fronteira usuário/kernel, os módulos internos do núcleo se comunicam entre si e com o hardware — ilustrando a organização em camadas típica de um kernel modular.

??? note "Diagrama: camadas do kernel (aplicações, system call, módulos internos, hardware)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20160.webp)

!!! tip "Trade-off fundamental"
    Em geral, quanto mais modular é a arquitetura do kernel (microkernel, exokernel), mais robusto e seguro tende a ser o sistema — já que falhas em um componente não derrubam o sistema inteiro — mas ao custo de desempenho, por causa da comunicação adicional entre processos. Arquiteturas monolíticas sacrificam parte dessa robustez em troca de desempenho.

## Principais funções do sistema operacional

De forma resumida, um sistema operacional moderno é responsável por, em camadas (da mais interna/essencial à mais externa): **Multiprogramação** → **Gerência de Memória** → **Comunicação** → **I/O** → **Programa de usuário** → **Operador**.

??? note "Diagrama em camadas das funções do SO"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20161.webp)

- **Gerência de processos** — criação, escalonamento, sincronização e encerramento de processos e threads (detalhado nas próximas seções).
- **Gerência de memória** — alocação e liberação de memória física e virtual para os processos, incluindo paginação e proteção entre processos.
- **Gerência de armazenamento (sistema de arquivos)** — organização de arquivos e diretórios em dispositivos de armazenamento persistente, controlando permissões de acesso.
- **Gerência de dispositivos de E/S** — abstração do acesso a dispositivos físicos variados (discos, teclados, placas de rede) por meio de drivers e interfaces padronizadas.
- **Segurança e proteção** — controle de acesso a recursos, autenticação de usuários e isolamento entre processos.

No modelo de **microkernel**, cada serviço do sistema (servidor de arquivo, de memória, de processo, de impressão, de rede) roda como um processo separado em modo usuário, comunicando-se com o microkernel (em modo kernel) por troca de mensagens — e o microkernel, por sua vez, interage diretamente com o hardware.

??? note "Diagrama: microkernel e servidores em modo usuário"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20162.webp)

## Evolução histórica dos sistemas operacionais

Os sistemas operacionais evoluíram significativamente ao longo das décadas, acompanhando a evolução do hardware:

- **Processamento em lote (*batch*)** — os primeiros sistemas não tinham interação direta com o usuário; programas (jobs) eram submetidos em lote e processados sequencialmente, sem multiprogramação.
- **Multiprogramação** — vários programas são mantidos na memória simultaneamente, e a CPU alterna entre eles sempre que um programa fica bloqueado esperando por E/S, aumentando a utilização da CPU.
- **Tempo compartilhado (*time-sharing*)** — a CPU é dividida em pequenos intervalos de tempo (*time slices*), alternando rapidamente entre vários programas, dando a ilusão de execução simultânea e permitindo interação direta de múltiplos usuários com o sistema.
- **Sistemas pessoais e multitarefa** — com a popularização de computadores pessoais, surgiram sistemas operacionais voltados para um único usuário, mas ainda capazes de executar múltiplos programas (multitarefa), como Windows, macOS e Linux.
- **Sistemas distribuídos e em nuvem** — sistemas operacionais modernos precisam lidar com recursos distribuídos por múltiplas máquinas, redes e datacenters, incluindo virtualização e orquestração de contêineres.

Em um microkernel, clientes (aplicações em modo usuário) e servidores (de processos, de arquivos, de memória etc. — também em modo usuário) se comunicam através do micronúcleo, que fica em modo kernel/núcleo.

??? note "Diagrama: clientes e servidores sobre o micronúcleo"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20163.webp)

## Virtualização

**Virtualização** é a técnica de criar uma versão virtual de um recurso computacional (como um processador, memória ou um sistema operacional completo), permitindo que múltiplos ambientes isolados compartilhem o mesmo hardware físico. Uma **máquina virtual (VM)** executa seu próprio sistema operacional completo, de forma isolada, sobre um **hipervisor (HV)**, que gerencia o acesso dessas VMs ao hardware real subjacente. Cada VM empilha sua própria aplicação (Ap), seu próprio SO e seu próprio hipervisor, todos sobre uma camada comum de **Gerência de Máquinas Virtuais**, que por sua vez roda sobre o hardware físico.

??? note "Diagrama: pilha de VMs sobre gerência de máquinas virtuais e hardware"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20164.webp)

!!! note "Virtualização vs. containers"
    Diferente de uma VM completa, um **contêiner** (como Docker) não virtualiza um sistema operacional completo — ele compartilha o kernel do sistema operacional hospedeiro, isolando apenas o espaço de usuário (bibliotecas, dependências e processos da aplicação). Isso torna os contêineres muito mais leves e rápidos de inicializar do que VMs tradicionais, embora ofereçam um nível de isolamento ligeiramente menor.
