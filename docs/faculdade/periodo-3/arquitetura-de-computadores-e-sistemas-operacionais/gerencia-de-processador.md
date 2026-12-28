# GERÊNCIA DE PROCESSADOR

## O escalonador

O **escalonador (*scheduler*)** é o componente do sistema operacional responsável por decidir **qual processo (ou thread), entre os que estão no estado "pronto", receberá a CPU a seguir**, e por quanto tempo. Essa decisão é crítica para o desempenho percebido do sistema como um todo. O escalonamento ocorre tipicamente na transição Estado de Pronto → Estado de Execução; o escalonador de processos seleciona, entre os processos `0, 1, ..., n-1, n` da fila, qual receberá a CPU.

??? note "Diagramas: transição de estados e fila de processos do escalonador"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20191.webp)

## Critérios de escalonamento

Diferentes algoritmos de escalonamento buscam otimizar diferentes métricas, que muitas vezes competem entre si:

| Critério | Descrição |
|---|---|
| **Utilização da CPU** | Percentual de tempo em que a CPU está ocupada executando processos (idealmente próximo de 100%). |
| **Throughput** | Número de processos concluídos por unidade de tempo. |
| **Tempo de turnaround** | Tempo total desde a submissão até a conclusão de um processo (espera + execução + E/S). |
| **Tempo de espera** | Tempo total que um processo passa na fila de "pronto", aguardando a CPU. |
| **Tempo de resposta** | Tempo entre a submissão de uma requisição e a produção da primeira resposta (importante em sistemas interativos). |

Como visto na seção de Processos e Threads, a troca de contexto entre dois processos ($P_0$ e $P_1$) é o mecanismo pelo qual o SO devolve a CPU de um processo para outro: ao ocorrer uma interrupção ou chamada de sistema, o estado de $P_0$ é salvo em seu PCB, o estado de $P_1$ é recarregado (passando a executar enquanto $P_0$ fica ocioso), e o processo se repete na direção inversa na próxima troca.

??? note "Diagrama: troca de contexto entre P0 e P1 (revisão)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20192.webp)

Esses critérios variam conforme o tipo de sistema: em **todos os sistemas**, busca-se justiça (dar a cada processo uma porção justa da CPU), aplicação da política estabelecida e equilíbrio (manter ocupadas todas as partes do sistema); em **sistemas em lote**, importam vazão (*throughput*), tempo de retorno e utilização de CPU; em **sistemas interativos**, importam tempo de resposta e proporcionalidade (atender às expectativas dos usuários); em **sistemas de tempo real**, importam cumprimento dos prazos e previsibilidade (evitar degradação de qualidade em sistemas multimídia).

??? note "Tabela do slide (critérios por tipo de sistema)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20193.webp)

!!! note
    Em geral, algoritmos que minimizam o tempo médio de espera não são necessariamente os melhores para o tempo de resposta (sistemas interativos), e vice-versa — por isso, a escolha do algoritmo de escalonamento depende muito do perfil de uso do sistema (um servidor de processamento em lote valoriza throughput; um sistema desktop valoriza tempo de resposta).

## Escalonamento não preemptivo vs. preemptivo

- **Não preemptivo (*non-preemptive*)** — uma vez que a CPU é concedida a um processo, ele a mantém até terminar sua execução ou bloquear voluntariamente (por exemplo, esperando por E/S). Mais simples de implementar, mas pode causar longos tempos de espera para processos curtos presos atrás de processos longos.
- **Preemptivo (*preemptive*)** — o sistema operacional pode interromper um processo em execução (preempção) e devolvê-lo à fila de "pronto", mesmo que ele não tenha terminado nem bloqueado, geralmente para conceder a CPU a outro processo de maior prioridade ou após o esgotamento de uma quota de tempo. Permite melhor tempo de resposta e evita que um único processo monopolize a CPU, mas exige controle mais cuidadoso sobre acesso a recursos compartilhados.

## Algoritmos de escalonamento

### FCFS (First-Come, First-Served)

O algoritmo mais simples: os processos são atendidos na ordem exata em que chegam à fila de "pronto", sem preempção.

!!! example "Exemplo FCFS — ordem de chegada ABC vs. BCA"
    Processos A, B e C, executando por 10, 4 e 3 unidades de tempo respectivamente (A primeiro = 10 u.t.; B depois = 4 u.t.; C depois = 3 u.t.).

    **Situação 1 (ordem ABC):** A executa de 0 a 10, B de 10 a 14, C de 14 a 17. Tempo médio de espera para acessar a CPU = 8; tempo médio de retorno = $(10+14+17)/3 = 20{,}5$.

    **Situação 2 (ordem BCA):** B executa de 0 a 4, C de 4 a 7, A de 7 a 17. Tempo médio de espera = 3,7; tempo médio de retorno = $(4+7+17)/3 = 9{,}33$.

    Isso ilustra como a **ordem de chegada** afeta bastante o desempenho do FCFS — colocar os processos mais curtos primeiro reduz o tempo médio de espera e de retorno.

    ??? note "Foto do slide (diagramas de Gantt ABC vs BCA)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20194.webp)

!!! warning "Efeito comboio (convoy effect)"
    O FCFS sofre do **efeito comboio**: se um processo com tempo de execução muito longo é o primeiro a chegar, todos os processos seguintes — mesmo que muito curtos — precisam esperar que ele termine, aumentando bastante o tempo médio de espera do sistema como um todo.

### SJF (Shortest Job First)

Associa a cada processo o tempo estimado da sua próxima execução, e escolhe sempre o processo com o **menor tempo de execução estimado** para executar a seguir. É um algoritmo não preemptivo (na sua forma básica) e é **comprovadamente ótimo** em relação ao tempo médio de espera, entre os algoritmos não preemptivos — desde que as estimativas de tempo de execução sejam precisas. Fluxo geral de um processo pelo sistema: do **Estado de Criação**, entra na fila de processos no **Estado de Pronto**, passa pela **UCP** (Unidade Central de Processamento) e, de lá, pode retornar ao **Estado de Espera** (e depois voltar à fila de pronto) ou seguir ao **Estado de Término**.

??? note "Diagrama: fluxo geral de um processo (criação → pronto → UCP → término/espera)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20195.webp)

!!! example "Exemplo SJF — comparação com a ordem original"
    Reaproveitando o exemplo anterior (processos A=10, B=4, C=3 u.t.):

    **Situação original (ordem ABC):** tempo médio de espera = 8; tempo médio de retorno = $41/3 = 13{,}7$.

    **Com SJF (ordem CBA — do menor para o maior tempo de execução):** C executa de 0 a 3, B de 3 a 7, A de 7 a 17. Tempo médio de espera = $10/3 = 3{,}33$; tempo médio de retorno = $27/3 = 9$.

    O SJF reduz o tempo médio de espera e de retorno em relação à ordem arbitrária original, confirmando sua otimalidade entre os algoritmos não preemptivos.

    ??? note "Foto do slide (diagramas de Gantt, situação original vs SJF)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20196.webp)

!!! warning "Limitação do SJF"
    Na prática, o tempo exato de execução de um processo raramente é conhecido de antemão — por isso, o SJF normalmente depende de **estimativas** (baseadas, por exemplo, em uma média exponencial dos tempos de execução anteriores do mesmo processo), o que reduz sua aplicabilidade direta em sistemas reais. Além disso, processos longos podem sofrer *starvation* caso processos curtos continuem chegando.

### SRTF (Shortest Remaining Time First)

É a versão **preemptiva** do SJF: sempre que um novo processo chega à fila de "pronto", seu tempo de execução estimado é comparado com o tempo **restante** do processo atualmente em execução — se o novo processo tiver um tempo menor, ocorre uma preempção, e o processo em execução volta para a fila de "pronto".

### HRRN (Highest Response Ratio Next)

Busca equilibrar os benefícios do SJF com a necessidade de evitar *starvation* de processos longos, calculando uma **razão de resposta** para cada processo na fila:

$$\text{Razão de resposta} = \frac{\text{tempo de espera} + \text{tempo de execução estimado}}{\text{tempo de execução estimado}}$$

O processo com a **maior razão de resposta** é escolhido para executar a seguir. Note que, quanto mais tempo um processo espera, maior fica sua razão de resposta — garantindo que, eventualmente, mesmo processos mais longos sejam escolhidos, evitando a *starvation* presente no SJF puro.

??? note "Foto do slide (fórmula de RR, equivalente à razão de resposta)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20197.webp)

### Round Robin (RR)

Cada processo recebe uma pequena unidade de tempo fixa, chamada **quantum** (ou *time slice*), para executar. Se o processo não terminar dentro desse quantum, é preemptado e devolvido ao **final** da fila de "pronto" (que é organizada como uma fila circular), dando a vez ao próximo processo — diferente do fluxo geral visto antes, aqui a "preempção por tempo" devolve o processo diretamente à fila de pronto (via Estado de Espera), em vez de seguir ao término.

??? note "Diagrama: fluxo do Round Robin com preempção por tempo"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20198.webp)

!!! example "Exemplo — impacto do tamanho do quantum"
    Considerando um chaveamento de contexto (C) de 5 mseg:

    - **Caso 1:** quantum (Q) = 20 mseg → 25% do tempo de CPU é perdido com trocas de contexto (menor eficiência).
    - **Caso 2:** quantum (Q) = 500 mseg → apenas 1% do tempo de CPU é perdido, mas com maior tempo de resposta.

    ??? note "Foto do slide (cálculo do overhead por quantum)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20199.webp)

!!! tip "Escolha do quantum"
    A escolha do tamanho do quantum é um trade-off importante: um quantum **muito pequeno** aumenta excessivamente o número de trocas de contexto (cujo overhead passa a dominar o tempo total), enquanto um quantum **muito grande** faz o Round Robin se comportar, na prática, como o FCFS, perdendo os benefícios de um bom tempo de resposta para sistemas interativos. Um valor típico razoável é um quantum entre 10 e 100 milissegundos.

### Escalonamento por prioridade

Cada processo recebe uma prioridade (numérica), e a CPU é sempre concedida ao processo de **maior prioridade** entre os que estão prontos (podendo ser preemptivo ou não). Prioridades podem ser definidas estaticamente (fixas, atribuídas na criação do processo) ou dinamicamente (ajustadas durante a execução, por exemplo, para evitar starvation). Nesse esquema, existem **múltiplas filas de pronto**, uma para cada nível de prioridade ($P_1, P_2, ..., P_n$); o escalonador sempre atende primeiro a fila de maior prioridade, e uma "preempção por prioridade" pode devolver um processo em execução à sua fila caso um processo de prioridade mais alta chegue.

??? note "Diagrama: múltiplas filas de pronto por prioridade"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20200.webp)

!!! warning "Starvation e envelhecimento (aging)"
    Processos de baixa prioridade podem nunca chegar a executar, caso processos de prioridade mais alta continuem chegando (*starvation*). Uma solução comum é o **envelhecimento (*aging*)**: a prioridade de um processo é gradualmente aumentada conforme ele espera na fila de "pronto", garantindo que, eventualmente, mesmo processos de baixa prioridade acabem sendo executados.

### Filas multinível com retroalimentação (MFQ)

O **MFQ** (*Multilevel Feedback Queue*) combina diversos algoritmos de escalonamento, organizando os processos em várias filas, cada uma com uma prioridade e um quantum diferentes — normalmente, filas de maior prioridade possuem quanta menores (mais adequados para processos curtos e interativos), enquanto filas de menor prioridade possuem quanta maiores (mais adequados para processos de longa duração, ligados à CPU). Nesse esquema, pode haver "preempção por tempo ou prioridade", combinando os dois mecanismos vistos nos algoritmos anteriores.

??? note "Diagrama: múltiplas filas de prioridade com preempção por tempo ou prioridade"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20201.webp)

Um processo pode se mover entre as filas com base em seu comportamento observado: se ele utiliza todo o seu quantum em uma fila de alta prioridade (sugerindo que é um processo mais "pesado"), é movido para uma fila de prioridade mais baixa; se ele libera a CPU antes do fim do quantum (por exemplo, esperando por E/S, sugerindo um processo interativo), permanece na mesma fila ou é promovido a uma fila de prioridade mais alta. Esse mecanismo permite que o escalonador se adapte dinamicamente ao comportamento de cada processo, sem exigir conhecimento prévio do seu tempo de execução. Exemplo típico de organização de filas por classe de processo: fila de processos **do sistema** (maior prioridade), fila de processos **interativos**, ..., até a fila de processos **batch** (menor prioridade) — todas convergindo para a UCP.

??? note "Diagrama: filas por classe (sistema, interativos, ..., batch)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20202.webp)

### Escalonamento por loteria (Lottery Scheduling)

Cada processo recebe um certo número de "bilhetes de loteria", proporcional à prioridade ou à fração de CPU que deve receber. A cada decisão de escalonamento, um bilhete é sorteado aleatoriamente entre todos os bilhetes distribuídos, e o processo correspondente ao bilhete sorteado recebe a CPU.

!!! example "Comparação: escalonamento de threads ULT vs. KLT"
    **(a)** Escalonamento possível de **threads de usuários**, com um quantum de processo de 50 ms e threads que executam 5 ms por surto de CPU: o núcleo seleciona um **processo** (passo 1), e dentro dele o sistema supervisor seleciona uma **thread** (passo 2). Isso restringe a ordem possível de execução das threads: é possível A1, A2, A3, A1, A2, A3 (todas as threads de A, depois todas as de B), mas **não** é possível intercalar threads de processos diferentes, como A1, B1, A2, B2, A3, B3 — já que o núcleo só vê o processo como um todo.

    ??? note "Diagrama (a) — threads de usuário (ULT)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20203.webp)
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20204.webp)

!!! note
    Esse algoritmo é probabilisticamente justo: em média, um processo com o dobro de bilhetes de outro receberá, em média, o dobro da fração de tempo de CPU. Além disso, resolve de forma elegante o problema da starvation, já que todo processo com pelo menos um bilhete tem sempre uma chance (ainda que pequena) de ser escolhido a cada rodada.

## Comparação entre os algoritmos de escalonamento

| Algoritmo | Preemptivo? | Critério otimizado | Risco de starvation |
|---|---|---|---|
| FCFS | Não | Simplicidade | Baixo (mas sofre efeito comboio) |
| SJF | Não | Tempo médio de espera | Alto (processos longos) |
| SRTF | Sim | Tempo médio de espera | Alto (processos longos) |
| HRRN | Não | Equilíbrio espera/execução | Baixo (compensado pela razão de resposta) |
| Round Robin | Sim | Tempo de resposta | Nenhum |
| Prioridade | Ambos | Flexibilidade/importância | Alto (sem aging) |
| MFQ | Sim | Adaptação ao comportamento do processo | Baixo (com promoção entre filas) |
| Loteria | Sim | Justiça proporcional | Nenhum |

## Escalonamento em sistemas multiprocessados

Em sistemas com múltiplos núcleos ou processadores, o escalonamento se torna mais complexo, pois é preciso decidir não apenas **quando**, mas também **em qual núcleo** cada processo (ou thread) deve ser executado.

!!! example "Comparação (continuação): escalonamento de threads de núcleo (KLT)"
    **(b)** Escalonamento possível de **threads de núcleo**, com as mesmas características de (a) (quantum de processo de 50 ms, threads de 5 ms por surto): aqui, o próprio núcleo seleciona diretamente uma thread (sem a camada intermediária do sistema supervisor). Além da ordem A1, A2, A3, A1, A2, A3, também é possível intercalar threads de processos diferentes, como A1, B1, A2, B2, A3, B3 — já que o núcleo enxerga e escalona cada thread individualmente, independente do processo ao qual pertence.

    ??? note "Diagrama (b) — threads de núcleo (KLT)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20205.webp)
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20206.webp)

- **Escalonamento assimétrico** — apenas um núcleo (o "mestre") toma todas as decisões de escalonamento, distribuindo processos para os demais núcleos (os "escravos"), que apenas os executam. É mais simples de implementar, mas o núcleo mestre pode se tornar um gargalo.
- **Escalonamento simétrico (SMP)** — todos os núcleos participam igualmente do processo de escalonamento, geralmente compartilhando (ou replicando, de forma sincronizada) a fila de processos prontos. É mais escalável, mas exige sincronização cuidadosa ao acessar as estruturas de dados de escalonamento compartilhadas entre os núcleos.
- **Afinidade de processador** — sempre que possível, o escalonador tenta manter um processo (ou thread) executando repetidamente no **mesmo** núcleo em que já executou antes, aproveitando os dados que esse processo já deixou "aquecidos" nas caches locais daquele núcleo (afinidade de cache), em vez de migrá-lo para outro núcleo a cada nova execução, o que exigiria recarregar esses dados em uma cache "fria".

!!! tip "Balanceamento de carga"
    Em sistemas multiprocessados, é importante balancear a carga de trabalho entre os núcleos, evitando que alguns fiquem sobrecarregados enquanto outros ficam ociosos. Isso pode ser feito de forma ativa (um processo migra periodicamente processos de núcleos mais ocupados para núcleos mais livres, chamado *push migration*) ou de forma passiva (um núcleo ocioso "rouba" trabalho de outro núcleo sobrecarregado, chamado *pull migration* ou *work stealing*).
