# PROCESSADORES PARALELOS

## Motivação

Por muitos anos, o aumento de desempenho dos processadores veio principalmente do aumento da frequência de clock e de técnicas de paralelismo a nível de instrução (ILP, vistas na [seção de pipeline](arquitetura-de-um-processador.md#pipeline)). Porém, esse caminho encontrou limites físicos — sobretudo relacionados à dissipação de calor e ao consumo de energia (a potência cresce proporcionalmente ao cubo da frequência, aproximadamente). A resposta da indústria foi migrar para o **paralelismo em nível de processos/threads**, colocando múltiplos núcleos de processamento (*cores*) dentro do mesmo chip, dando origem aos processadores **multicore**.

!!! example "Exercícios de revisão — Lei de Amdahl"
    **1)** Suponha que você queira alcançar um speed-up 90 vezes mais rápido com 100 processadores. Que fração da computação sequencial pode ser paralelizada?

    $$\text{Speed-up} = \frac{1}{(1 - \text{Fraction time affected}) + \dfrac{\text{Fraction time affected}}{\text{Amount of improvement}}}$$

    Substituindo melhoria = 100 e speedup = 90: $90 = \dfrac{1}{(1-x) + x/100} \Rightarrow x = 89/89{,}1 = 0{,}999$. Isso indica que apenas 0,001 (0,1%) pode permanecer sequencial (não afetada pela melhoria).

    **2)** Suponha que você queira realizar duas somas: soma de 10 variáveis escalares, e soma matricial de um par de vetores bidimensionais 10×10, sendo que apenas a soma matricial pode se tornar paralela. Qual o speedup obtido com 10 e com 40 processadores? Assumindo o desempenho como função do tempo de uma adição ($t$): $10t$ = tempo das adições não paralelizáveis (variáveis); $100t$ = tempo das adições paralelizáveis (matriz).

    - Uniprocessador: $T_{exc} = 10t + 100t = 110t$.
    - Com 10 processadores: $\frac{100t}{10} + 10t = 20t$; speed-up $= 110t/20t = 5{,}5$.
    - Com 40 processadores: $\frac{100t}{40} + 10t = 12{,}5t$; speed-up $= 110t/12{,}5t = 8{,}8$.
    - Para esse tamanho de problema: 55% de speedup potencial com 10 processadores, mas só 22% com 40.

    **3)** E se aumentarmos o problema para uma matriz 20×20? Uniprocessador: $T_{exc} = 10t + 400t = 410t$.

    - Com 10 processadores: $\frac{400t}{10} + 10t = 50t$; speed-up $= 410t/50t = 8{,}2$.
    - Com 40 processadores: $\frac{400t}{40} + 10t = 20t$; speed-up $= 410t/20t = 20{,}5$.
    - Para esse tamanho de problema: 82% de speedup potencial com 10 processadores, e 51% com 40.

    Esse resultado mostra que conseguir um bom speedup em um multiprocessador **mantendo o tamanho do problema fixo** é mais difícil do que quando se aumenta o tamanho do problema. Há duas maneiras de expandir (*scaling*): **expansão forte** — speedup alcançado mantendo o tamanho do problema fixo — e **expansão fraca** — speedup alcançado com o tamanho do problema crescendo proporcionalmente ao número de processadores.

    ??? note "Fotos dos slides (exercícios completos)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20140.webp)
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20141.webp)
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20142.webp)
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20143.webp)
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20144.webp)

Esse tipo de paralelismo é bem diferente do paralelismo de instrução: ele exige que o próprio software seja escrito (ou adaptado) para se beneficiar de múltiplos fluxos de execução simultâneos, dividindo o trabalho entre eles.

## Taxonomia de Flynn

A **Taxonomia de Flynn** classifica arquiteturas de computadores paralelos de acordo com o número de fluxos de instruções e de dados que podem ser processados simultaneamente:

| Categoria | Significado | Descrição | Exemplo |
|---|---|---|---|
| **SISD** | *Single Instruction, Single Data* | Arquitetura sequencial tradicional, sem paralelismo explícito. | Processador uniprocessado clássico. |
| **SIMD** | *Single Instruction, Multiple Data* | Uma mesma instrução é aplicada simultaneamente a múltiplos dados. | Unidades vetoriais, GPUs. |
| **MISD** | *Multiple Instruction, Single Data* | Múltiplas instruções processam o mesmo fluxo de dados. Pouco usada na prática. | Sistemas tolerantes a falhas (redundância). |
| **MIMD** | *Multiple Instruction, Multiple Data* | Múltiplos processadores executam instruções diferentes sobre dados diferentes, de forma independente. | Multiprocessadores, multicomputadores, clusters. |

Representação esquemática: em **SISD**, uma Unidade de Controle (UC) envia um único fluxo de instruções (IS) a uma Unidade de Processamento (PU), que troca um único fluxo de dados (DS) com uma Unidade de Memória (MU).

??? note "Diagrama SISD"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20145.webp)

Em **SIMD**, uma única UC envia o mesmo fluxo de instruções (IS) para múltiplas PUs, cada uma trocando seu próprio fluxo de dados (DS) com sua memória local (LM).

??? note "Diagrama SIMD"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20146.webp)

A categoria **MIMD** é a mais flexível e a mais usada atualmente nos processadores multicore e em sistemas distribuídos, já que cada núcleo pode executar um programa (ou parte de um programa) completamente diferente dos demais. Ela se subdivide em duas organizações principais: **memória compartilhada** (múltiplas UC/PU, cada uma com seu fluxo de instruções e dados, mas todas acessando uma mesma memória compartilhada) e **memória distribuída** (cada UC/PU acessa sua própria memória local, comunicando-se por uma rede de interconexão).

??? note "Diagramas MIMD (memória compartilhada e distribuída)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20147.webp)
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20148.webp)

A árvore completa de classificação: Organizações dos processadores → {SISD (uniprocessador) | SIMD (processador vetorial, processador de matrizes) | MISD | MIMD → {memória compartilhada/fortemente acoplada → (multiprocessador simétrico SMP | acesso à memória não uniforme NUMA) | memória distribuída/fracamente acoplada → (clusters)}}.

??? note "Árvore de classificação das organizações de processadores"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20149.webp)

## Multiprocessadores com memória compartilhada (SMP)

Um **multiprocessador simétrico (SMP)** é composto por múltiplos processadores que compartilham um único espaço de endereçamento de memória física, acessível por todos eles igualmente. Tipicamente, cada processador possui sua própria cache privada, e todas se conectam a uma rede de interconexão compartilhada, que por sua vez conecta à memória principal e aos dispositivos de E/S.

??? note "Diagrama: Processadores, caches e rede de interconexão compartilhada"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20150.webp)

Essa organização simplifica a programação (todos os núcleos "veem" os mesmos dados), mas cria um problema importante: a **coerência de cache**.

### Coerência de cache

Como cada processador possui sua própria cache privada (ou conjunto de caches), é possível que diferentes processadores tenham, em um dado momento, cópias **diferentes** do mesmo endereço de memória em suas respectivas caches — gerando inconsistências se um processador modificar seu valor local sem que os demais sejam avisados.

!!! warning "Problema da coerência de cache"
    Sem um mecanismo de coerência, um processador pode continuar lendo um valor "antigo" (obsoleto) de sua cache local, mesmo depois que outro processador já tenha atualizado o valor correspondente na memória principal.

Um protocolo de coerência de cache precisa garantir, essencialmente, duas propriedades:

- **Propagação de escrita** — mudanças feitas por um processador precisam eventualmente ser visíveis aos demais.
- **Serialização de escritas** — todos os processadores devem ver as escritas na mesma ordem (um valor não pode "retroceder" para um processador e "avançar" para outro).

**Abordagens para manter a coerência:**

- **Protocolos de espionagem (*snooping*)** — cada cache "escuta" o barramento compartilhado, monitorando as transações de memória realizadas pelas demais caches, de forma a invalidar ou atualizar suas próprias cópias quando necessário. Funciona bem para sistemas com um número pequeno/moderado de processadores conectados por um barramento compartilhado.

- **Protocolos baseados em diretório** — um diretório centralizado (ou distribuído) mantém o estado de cada bloco de memória e sabe exatamente quais caches possuem cópias dele, evitando a necessidade de transmitir (*broadcast*) todas as transações para todos os processadores. Escala melhor para sistemas com muitos processadores.

#### Protocolo MESI

Um dos protocolos de coerência mais usados é o **MESI**, baseado em espionagem, que atribui a cada linha de cache um dos quatro estados:

| Estado | Significado |
|---|---|
| **M**odified | O bloco foi modificado nesta cache e está desatualizado na memória principal e nas demais caches; esta cache é a única com a cópia válida. |
| **E**xclusive | O bloco está presente apenas nesta cache (nenhuma outra cache possui uma cópia), e está atualizado em relação à memória principal. |
| **S**hared | O bloco pode estar presente em múltiplas caches simultaneamente, e todas as cópias estão atualizadas em relação à memória principal. |
| **I**nvalid | O bloco não contém dados válidos nesta cache (precisa ser buscado de outro nível). |

## Multiprocessadores com memória distribuída

Em vez de compartilhar um único espaço de memória física, cada processador (ou grupo de processadores) possui sua própria memória local, e a comunicação entre eles ocorre por meio de troca explícita de mensagens pela rede.

**NUMA** (*Non-Uniform Memory Access*) é uma organização intermediária, em que a memória é fisicamente distribuída entre os processadores, mas logicamente compartilhada — ou seja, qualquer processador pode acessar qualquer região de memória, mas o tempo de acesso varia dependendo de quão "próxima" (fisicamente) aquela região está do processador que faz a requisição (acessar a memória local é mais rápido do que acessar a memória de outro nó).

## Clusters e Warehouse-Scale Computers (WSC)

Um **cluster** é um conjunto de computadores completos (cada um com seu próprio processador, memória e armazenamento), interconectados por uma rede, trabalhando de forma coordenada em tarefas — muito usados para processamento de grandes volumes de dados e aplicações de alta disponibilidade.

Um **WSC** (*Warehouse-Scale Computer*) é uma evolução dos clusters, em escala muito maior — um datacenter completo, com milhares de servidores, projetado e operado como se fosse um único e gigantesco computador, otimizado para custo, energia e confiabilidade.

Organização típica de um sistema com memória distribuída e diretório: vários nós, cada um com múltiplos processadores e caches privadas (L1, L2) conectados por um barramento local a um **diretório** e a uma memória principal própria; todos os nós se conectam por uma **rede de interconexão** central.

??? note "Diagrama: nós com processadores, caches, diretório e memória principal própria"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20151.webp)

**Exemplo de funcionamento de um protocolo baseado em diretório:** supondo que um nó 2 referencia a posição de memória 798, que está fisicamente na memória do nó 1:

1. P2 emite uma requisição de leitura no barramento de monitoração do nó 2 para a posição 798.
2. O diretório no nó 2 vê a requisição e reconhece que a posição está no nó 1.
3. O diretório do nó 2 envia uma requisição para o nó 1, a qual o diretório do nó 1 captura.
4. O diretório do nó 1, agindo como suplente de P2, requisita o conteúdo de 798.
5. A memória principal do nó 1 responde colocando os dados requisitados no barramento.
6. O diretório do nó 1 pega os dados do barramento.
7. O valor é transferido de volta para o diretório do nó 2.
8. O diretório do nó 2 coloca os dados no barramento do nó 2.
9. O valor é apanhado e colocado na cache de P2 e entregue a P2.

??? note "Foto do slide (passo a passo do protocolo de diretório)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20152.webp)

## Multithreading em hardware

**Multithreading em hardware** é uma técnica que permite que múltiplas threads compartilhem as unidades funcionais de um único núcleo de processador, aumentando a utilização desse núcleo mesmo quando uma thread está parada esperando por um recurso (como um acesso à memória). Em um sistema NUMA, cada processador possui sua própria cache e memória local, todos conectados por uma rede de interconexão.

??? note "Diagrama: Processador–Cache–Memória por nó, interligados pela rede"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20153.webp)

Existem duas abordagens principais:

- **Multithreading de granularidade fina (*fine-grained*)** — o processador alterna entre as threads a cada ciclo de clock, pulando as threads que estiverem bloqueadas (esperando algum recurso). Melhora a utilização do processador, mas pode reduzir o desempenho individual de uma thread isolada, já que o tempo de execução dela é intercalado com o das demais.
- **Multithreading simultâneo (SMT — *Simultaneous Multithreading*)** — instruções de múltiplas threads são emitidas no **mesmo** ciclo de clock, aproveitando as unidades funcionais ociosas do processador superescalar. É o modelo usado, por exemplo, na tecnologia Hyper-Threading da Intel.

## GPUs (Graphics Processing Units)

As **GPUs** são processadores altamente paralelos, originalmente projetados para processamento gráfico, mas hoje amplamente usados para computação de propósito geral (**GPGPU**), especialmente em cargas de trabalho que se beneficiam de paralelismo massivo de dados, como treinamento de modelos de aprendizado de máquina.

**Organizações de cluster, por armazenamento:** em um **servidor sem disco compartilhado**, cada nó do cluster (com seus próprios processadores P, memória M e portas de E/S) possui seu próprio disco, e os nós se comunicam por uma ligação de troca de mensagens de alta velocidade.

??? note "Diagrama: servidor sem disco compartilhado"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20154.webp)

Diferente de uma CPU tradicional — projetada para minimizar a latência de poucos fluxos de execução complexos — uma GPU é projetada para **maximizar o throughput**, executando milhares de threads simples simultaneamente, seguindo um modelo próximo ao SIMD (todas as threads de um grupo executam a mesma instrução sobre dados diferentes). Em uma organização alternativa com **disco compartilhado**, os nós do cluster compartilham um array RAID entre si, além de cada um manter seu próprio disco local.

??? note "Diagrama: cluster com disco compartilhado (RAID)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20155.webp)

!!! note
    Esse modelo é muito eficiente para operações regulares sobre grandes volumes de dados (como multiplicação de matrizes, processamento de imagens e treinamento de redes neurais), mas é menos eficiente para código com muitos desvios condicionais e dependências complexas entre dados — tarefas para as quais uma CPU tradicional continua sendo mais adequada.

## Comparação entre as abordagens de paralelismo

| Abordagem | Granularidade | Comunicação | Exemplo típico |
|---|---|---|---|
| ILP (pipeline, múltipla emissão) | Instrução | Implícita (hardware) | Processador superescalar único |
| SMT (multithreading simultâneo) | Thread | Compartilhamento de unidades funcionais | Hyper-Threading |
| SMP (multiprocessador simétrico) | Processo/thread | Memória compartilhada | Servidor multicore |
| NUMA | Processo/thread | Memória distribuída, logicamente compartilhada | Servidores de grande porte |
| Cluster/WSC | Aplicação/tarefa | Troca de mensagens pela rede | Datacenters |
| SIMD/GPU | Dado | Instrução única, múltiplos dados | GPUs, unidades vetoriais |

**Três tipos de clusters ativos**, por método de *clustering*:

| Método | Descrição | Benefícios | Limitações |
|---|---|---|---|
| Secundário passivo (*passive standby*) | Um servidor secundário assume em caso de falha do servidor primário. | Fácil de implementar. | Custo alto, pois o servidor secundário fica indisponível para outras tarefas de processamento. |
| Secundário ativo | O servidor secundário é usado também para tarefas de processamento. | Custo reduzido, pois servidores secundários podem ser usados para processamento. | Complexidade aumentada. |
| Servidores separados | Possuem seus próprios discos; dados são copiados continuamente do servidor primário para o secundário. | Alta disponibilidade. | Grande sobrecarga de rede e servidores por causa das operações de cópia. |
| Servidores conectados aos discos | Servidores são ligados aos mesmos discos, mas cada servidor possui os seus; se um servidor falha, seus discos são assumidos por outro servidor. | Carga de rede e servidores reduzida por causa da eliminação das operações de cópia. | Normalmente requer espelhamento de discos ou tecnologia RAID para compensar o risco de falha de disco. |
| Servidores compartilham discos | Vários servidores compartilham simultaneamente o acesso a discos. | Baixa carga de rede e servidores. Risco reduzido de inatividade causada por falha de disco. | Requer software de gerenciamento de bloqueio. Normalmente usado com tecnologia de espelhamento ou RAID. |

??? note "Tabela do slide (três tipos de clusters ativos)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20156.webp)

Como visto na seção de Desempenho, a Lei de Amdahl continua sendo a principal limitação teórica de qualquer uma dessas abordagens: o ganho de desempenho obtido pela paralelização é sempre limitado pela fração do programa que permanece sequencial, por mais processadores que sejam adicionados ao sistema.
