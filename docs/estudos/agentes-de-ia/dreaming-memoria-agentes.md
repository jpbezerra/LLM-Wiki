# DREAMING E MEMÓRIA DE AGENTES (LAMIS MUKTA)

Estudo da palestra **"Learning while you sleep: Beyond memory to dreaming"**, de Lamis Mukta (Member of Technical Staff, time de Applied AI da Anthropic), no **AI Native DevCon, Londres, junho de 2026**. O [vídeo](https://www.youtube.com/watch?v=tTcxVv8HHNw) tem cerca de 32 minutos, e as notas abaixo seguem a transcrição completa, incluindo o Q&A. Os marcadores `[mm:ss]` indicam onde cada trecho está no vídeo.

!!! note "Quem é a palestrante"
    O time de Applied AI fica entre pesquisa, produto e go-to-market. Ele trabalha em projetos internos e direto com clientes que constroem agentes na fronteira. Lamis atende startups e fundadores, os usuários que mais empurram os limites do que modelos e produtos conseguem fazer hoje.

## Tese

`[1:20]` O desafio recorrente é transformar a inteligência bruta do modelo em produtos confiáveis e úteis, e a principal alavanca para isso é a **engenharia de contexto**.

`[2:26]` Cada modelo novo é mais inteligente, mas essa inteligência **não se acumula sozinha** dentro da sua organização. O contexto de que o agente precisa (como navegar na sua base de código, as preferências do usuário, o jeito da empresa) é em boa parte **ortogonal** à inteligência do modelo: nenhum modelo novo chega sabendo o que é preciso para ter sucesso na sua empresa.

Por isso investir em contexto é tão rentável: o contexto **multiplica** a inteligência, mesmo à medida que os modelos melhoram. Sem ele, aparecem os problemas de sempre:

- o agente não sabe se orientar no código;
- não conhece as preferências do usuário;
- **não fica melhor na segunda vez que faz a tarefa**, porque não aprende com os próprios erros, ou seja, não há aprendizado contínuo.

A palestra tem quatro partes: a evolução da engenharia de contexto no último ano, o estado da arte em gestão de memória, o que é preciso para levar isso a produção e, por fim, o caminho para o aprendizado contínuo com o **dreaming**.

## Parte 1: a evolução das primitivas de contexto

`[3:42]` O lema da Anthropic é *"do the simple thing that works"*: faça a coisa simples que funciona. A linha do tempo abaixo cobre só o último ano.

### 1. `CLAUDE.md`

`[3:55]` Lançado com o Claude Code: um arquivo markdown com algumas instruções (como navegar no código, a organização, as preferências do usuário), injetado no início do contexto de cada sessão.

- **O que funcionou.** Foi "irracionalmente eficaz" em direcionar o agente para o que importa. A lição que fica: um arquivo markdown simples, **legível por humanos**, que tanto você quanto o agente podem editar, é muito poderoso.
- **O que não funcionou.** Por ser injetado no começo, ele esbarra nos limites de contexto. O que fazer quando esse arquivo de preferências importantes fica enorme?

### 2. Ferramentas de memória

`[5:02]` A ideia: deixar o agente **gerenciar a própria memória de forma autônoma**, decidindo quando ler, quando escrever e quando atualizar. Isso acontece **in-band**, ou seja, dentro da sessão: enquanto trabalha, o agente pensa no que vale buscar e no que vale guardar.

A autonomia funcionou bem, e com o tempo a Anthropic ficou **cada vez menos opinativa** sobre o formato dessas ferramentas.

### 3. Skills e divulgação progressiva

`[5:50]` As skills resolvem o problema do contexto que só cresce. Servem bem para **processos procedurais**, em que você tem uma opinião sobre como o fluxo deve ser executado de ponta a ponta.

O truque da **divulgação progressiva** (*progressive disclosure*): o agente lê só o *front matter*, algumas frases no topo do arquivo, antes de decidir carregar a skill. O corpo pode ser tão detalhado quanto quiser sem pesar no contexto.

!!! example "Analogia da estante"
    É como ter uma estante no quarto. Quando alguém fala com você, você passa os olhos pelos títulos e tira da estante só o livro relevante. Se alguém começa a falar francês e você tem um dicionário de francês, pega o dicionário na hora, sem precisar ter sete anos de aulas de francês carregados na cabeça o tempo todo.

**Gargalo:** as skills ainda são dirigidas por humanos e agentes juntos. Mesmo que o agente ajude a escrever, alguém continua decidindo, de forma opinativa, o que merece virar skill.

### 4. Memória como sistema de arquivos (estado da arte)

`[7:32]` O que a Anthropic considera boa prática hoje é **modelar a memória simplesmente como um sistema de arquivos**, o que junta as lições anteriores:

- arquivos podem ser preenchidos com markdown;
- agentes já são muito bons com ferramentas comuns de arquivo, como `bash` e `grep`, então é melhor deixá-los buscar do que inventar ferramentas específicas de leitura e escrita;
- a busca espelha a ideia de divulgação progressiva, e dá para **indexar** a memória para buscas inteligentes.

!!! tip "Resumo das lições de formato `[8:22]`"
    1. Markdown é ótimo para ler memórias.
    2. Deixe a memória crescer, mas dê ao agente ferramentas para indexar e achar rápido o que é relevante.
    3. Dê autonomia ao agente na hora de escrever.

Um sistema construído assim já dá a **sensação de aprendizado contínuo**: o agente melhora nas tarefas individuais.

## Parte 2: os problemas em produção

`[8:55]` A ideia elegante quebra ao escalar: muitos agentes colaborando ao mesmo tempo, rodando por períodos longos, sobre bases de código complexas. A palestrante cita problemas que a Anthropic viu "de novo e de novo":

- **Escrita simultânea.** Vários agentes tentando escrever no mesmo arquivo de memória ao mesmo tempo.
- **Contaminação global.** Um agente que tropeça num problema e decide escrever no contexto da organização inteira, que todos os outros estão lendo. Se estiver errado, o erro se espalha para todos os agentes.
- **Colaboração humano + agente.** Como saber o que está acontecendo quando pessoas e agentes editam a mesma memória?
- **Memória obsoleta ou envenenada.** O que valia ontem pode não valer hoje, a entrada pode ter sido escrita errado ou até injetada de propósito por alguém fazendo *prompt injection* para o agente gravar coisas ruins.

Por isso é preciso uma série de **guardrails** para que esses sistemas autônomos funcionem em produção.

## Parte 3: princípios de memória em produção

### Versionamento

`[10:42]` Guarde versões para acompanhar o que mudou e poder fazer **rollback** se uma atualização for ruim. Além disso, registre:

- **em que contexto** a mudança se baseou: qual sessão, qual transcrição levou a ela;
- **quem** fez: qual agente, qual humano.

### Concorrência (hash)

`[11:17]` Para milhares de agentes sobre o mesmo sistema de memória, a solução adotada é um esquema de **hash** (concorrência otimista):

1. O agente que quer atualizar uma memória tira um hash do conteúdo.
2. Rascunha a edição.
3. Antes de gravar, tira outro hash.
4. Se os dois não batem, alguém mudou o arquivo no meio do caminho, então **a escrita é recusada**.
5. O agente relê a memória, refaz o rascunho e tenta gravar de novo.

São práticas comuns de engenharia que permitem escalar a memória para arquiteturas com muitos agentes.

### Permissões

`[12:09]` Bases grandes de memória misturam níveis diferentes, desde o conhecimento **da organização inteira** (o que a empresa quer alcançar, princípios do código, cuidadosamente curados) até o **rascunho individual** de um agente (sua memória de trabalho), passando por níveis intermediários (equipes, recortes específicos).

Um agente não deveria decidir sozinho atualizar o contexto da organização, que provavelmente deve ser **somente leitura**. Já no próprio rascunho ele precisa ter **escrita**.

### Portabilidade

`[13:08]` A curadoria da memória vai ser valiosa por muito tempo, já que é contexto específico da organização, do usuário ou da tarefa. Se você investe nela, vai querer acessá-la de várias superfícies de produto e sistemas, então projete com uma **API limpa e portável**.

### O resultado

`[14:07]` Juntando a autonomia criativa do agente com esses guardrails, a Anthropic observou em produção:

| Efeito | O que acontece |
| --- | --- |
| Mais acurácia | Na segunda vez, o agente faz a tarefa melhor, porque anotou o que deu errado |
| Menos custo e latência | Gasta menos tokens e acerta mais de primeira (*one-shot*), porque já sabe o que fazer |
| Capacidade liberada | Os desenvolvedores do produto podem focar em outras melhorias enquanto o ciclo de autoaprendizado roda em segundo plano |

## Parte 4: os limites da memória in-band

`[15:23]` Mesmo com tudo isso, há um novo gargalo, e ele é **arquitetural**. Memória *in-band* é aquela lida e escrita dentro de uma sessão específica (como numa sessão do Claude Code, focada só naquele contexto). Ela tem dois limites de fundo:

1. **Foco e recursos divididos** `[16:00]`. Você pede ao agente que faça a tarefa e, ao mesmo tempo, que invista em curar a memória para execuções futuras. Isso vira um problema de otimização difícil: quanto da capacidade ele deve gastar ajudando versões futuras de si mesmo em vez de fazer o que você pediu? E ainda há custo de latência.
2. **Visibilidade limitada** `[16:33]`. O agente só vê a própria sessão, então não percebe padrões **entre sessões**. Quando você se irrita porque ele repete o mesmo erro sessão após sessão, ele não tem como saber, porque cada sessão é uma janela de contexto nova. E com várias frotas de agentes em ambientes diferentes, nenhum agente vê as falhas dos outros.
3. **Memórias ficam obsoletas** `[18:00]`. A palestrante acrescenta depois um terceiro limite: é preciso alguma passada que confira se tudo o que está escrito continua correto.

A resposta é uma curadoria de memória **out-of-band**, fora da sessão.

!!! example "Analogia da escola `[17:14]`"
    Pense numa escola: muitos alunos entregam trabalhos, professores corrigem e um diretor revisa tudo. Esse sistema existe no mundo real por um bom motivo. Funciona ter pessoas com **capacidade dedicada** a ajudar outros a aprender, e funciona ter alguém com **visão da turma inteira**, que enxerga padrões e ajusta o currículo.

## Parte 5: dreaming

`[18:12]` O **dreaming** é um processo de **segunda ordem sobre a memória**. A arquitetura fica em três camadas:

| Camada | Papel |
| --- | --- |
| Contexto | A informação útil que o agente consulta |
| Processos de memória | Permitem ao agente gerenciar esse contexto de forma autônoma |
| Dreaming | Roda **em lote**, de forma **assíncrona** e com **recursos próprios**, garantindo que as memórias continuem eficazes e atualizadas |

### Como funciona

`[18:52]`

1. Pega-se um **memory store** existente, uma coleção de memórias.
2. Junta-se um conjunto de **sessões ou transcrições** de interações dos agentes num período.
3. Entrega-se tudo a um agente, que revisa as transcrições, olha o memory store e procura padrões onde a memória poderia melhorar.
4. Ele produz um **novo memory store**, ou propostas de mudança no existente.

O ponto central: esse agente pode **gastar tokens especificamente em fazer os outros agentes aprenderem melhor**. Ele identifica onde os agentes falham de forma consistente e propõe mudanças para que, no dia seguinte, eles rodem melhor e "pareçam mais espertos".

### Os três exemplos da escola

`[19:55]`

!!! example "1. Tópico ausente do currículo"
    O diretor nota que **todo aluno de geografia** errou feio a mesma questão. Olhando o memory store (o currículo), ele percebe que o tópico inteiro nunca foi ensinado. Propõe incluir o tópico, e no dia seguinte os agentes já têm a informação que faltava.

!!! example "2. Calculadora mal configurada"
    Numa prova de matemática, todos os alunos erram **do mesmo jeito**: respondem em radianos quando era para ser em graus. A correção é uma instrução sobre como configurar a calculadora. No mundo dos agentes, isso é perceber nas transcrições que **uma ferramenta está mal configurada**, porque certa chamada de ferramenta falha repetidamente.

!!! example "3. Padrão da organização inteira"
    Algo que atravessa a frota toda: por exemplo, **todo mundo está usando travessões demais**, e você não gosta disso. O dreaming propõe um aviso ou uma mudança no contexto da organização inteira.

!!! warning "O que olhar nas transcrições `[21:04]`"
    Não basta ler as trocas de mensagens entre agente, sistema e usuário. É preciso esmiuçar as **chamadas de ferramentas** e todos os **metadados** (skills usadas, etc.), porque eles são centrais para o desempenho do agente.

### Desenho em produção

`[21:45]`

1. Há um **memory store**: memórias que podem ser simplesmente arquivos markdown organizados em diretórios.
2. Pega-se um conjunto de **transcrições**, com as trocas de mensagens e os metadados de ferramentas e skills.
3. Um **orquestrador** dispara uma frota de **sub-agentes**, que analisam as transcrições.
4. O orquestrador revisa as respostas dos sub-agentes e decide **onde os padrões são frequentes o bastante** para justificar uma mudança.
5. Ele propõe **mudanças individuais** no memory store. No desenho da Anthropic, cada proposta vem com as **transcrições onde o padrão apareceu** e **estatísticas de frequência** que justificam a mudança.
6. **Você decide** o que aceitar e o que rejeitar.

!!! tip "Dá para direcionar `[22:27]`"
    Tanto os agentes que escrevem memória quanto os que coordenam o dreaming podem ser **orientados**: você diz o que é importante e relevante no seu caso, e o que não é. Assim a curadoria fica sob medida para a sua organização.

### Memória e dreaming lado a lado

`[23:52]` Os dois processos rodam em paralelo:

| | Memória (in-band) | Dreaming (out-of-band) |
| --- | --- | --- |
| Quando | Durante a sessão | Em lote, assíncrono |
| Ganho | Rápido: na próxima sessão o agente já está melhor | Consolida, corrige e organiza |
| Recursos | Disputa com a tarefa | Capacidade dedicada (gasto de tokens só para aprender) |
| Visão | Uma sessão | Muitas sessões e frotas |

**"Mas isso não é caro?"** `[24:42]` A resposta: memórias melhores fazem vários custos caírem, porque os agentes acertam mais de primeira e têm a informação de que precisam.

## Conclusão da palestra

`[25:18]`

1. **No mínimo, faça a coisa simples que funciona.** Gestão de contexto faz uma diferença enorme: `CLAUDE.md`, skills e agentes gerenciando a própria memória já levam longe.
2. **Ao escalar** (muitos agentes, execuções longas, trabalho contínuo sobre o mesmo código por muito tempo, domínios complexos), adicione guardrails para que a memória seja **segura, verificável e auditável**.
3. **Não é só para código** `[26:07]`. Ela mesma usa memória para fazer apresentações: o agente guarda como ela gosta de escrever, como gosta dos slides, e isso evolui com o tempo.
4. **Para fechar o ciclo**, adicione um processo out-of-band como o dreaming: consolidar a memória, cortar o que não é mais relevante, acrescentar o que falta e organizar.

`[26:52]` Quase tudo isso aconteceu só no último ano, e continua sendo uma área aberta de pesquisa. Ela fecha com: *"keep thinking, keep learning and keep dreaming"*.

## Perguntas do público

!!! question "Que implementação de memory store você indica? `[27:35]`"
    A pessoa já guardava arquivos no laptop e queria algo mais corporativo. Lamis explicou que não pode fazer chamada de produto na palestra, mas, já que perguntaram: a arquitetura descrita é a da infraestrutura de memória do **Claude Managed Agents**. Versionamento, hash e o resto estão disponíveis na **API de memória e dreaming** do Managed Agents, se você quiser uma solução pronta.

!!! question "Como o dreaming respeita permissões numa empresa com centenas de usuários? `[28:55]`"
    A pergunta menciona o vazamento do código do Claude Code, em que a parte de dreaming foi das mais comentadas. Resposta: as duas coisas se combinam bem, porque **você escolhe exatamente quais transcrições anexar** ao job de dreaming. Ele não precisa pegar tudo de um período (embora possa). Dá para buscar só as transcrições com o mesmo conjunto de permissões do memory store e garantir que batam.

!!! question "Em que ponto estamos reinventando bancos de dados do zero? `[30:18]`"
    Versionamento, concorrência, durabilidade... Lamis disse que a questão de fundo é **achar a fronteira certa** entre deixar o agente agir de forma autônoma e o que deve ser **lógica programática embutida no harness**. No começo, os agentes escreviam em markdown e gravavam o que quisessem. Agora que se sabe quais primitivas funcionam, faz sentido **codificá-las no harness**. Então sim, há uma volta a princípios de engenharia de software que já funcionaram, mas adaptados para que agentes autônomos interajam bem com eles. Há sinal suficiente para saber que essas partes devem ser **determinísticas**, e não há por que reinventar a roda.

## Dreaming na API (documentação oficial)

*Fonte: documentação do Claude Managed Agents, não a palestra.* O recurso foi anunciado em maio de 2026 e está em **research preview**, com acesso mediante solicitação.

- **O que é.** Um *dream* é um job assíncrono que lê um **memory store** existente mais **1 a 100 sessões** passadas e gera um **novo memory store**: duplicatas unidas, entradas obsoletas ou contraditórias trocadas pelo valor mais recente, e novos insights.
- **A entrada nunca é alterada.** Você revisa a saída e decide: anexá-la a sessões futuras (no lugar da original ou junto dela) ou descartá-la. É a versão de produto do "humano aceita ou rejeita".
- **Campo `instructions`.** Orienta a síntese em alto nível ("foque em preferências de estilo de código", "ignore notas de depuração pontuais"). O pipeline é uma passada de síntese, não um editor, então ordens do tipo "troque a frase X por Y" geralmente não fazem nada. Edição pontual se faz pela API de Memory Stores na saída.
- **Observável.** Enquanto roda, o dream aponta para a sessão que executa o pipeline, e dá para acompanhar ao vivo o que ele lê e escreve.
- **Ciclo de vida.** `pending`, `running`, `completed`, `failed` ou `canceled`. Leva de minutos a algumas horas, conforme o número de transcrições. Em falha ou cancelamento, a saída parcial fica disponível para inspeção.
- **Custo.** Preço normal de tokens do modelo escolhido, crescendo mais ou menos linearmente com o número e o tamanho das sessões. A recomendação é começar com um lote pequeno.
- **Restrições.** Não é elegível para ZDR nem HIPAA, e as transcrições ficam guardadas até você apagá-las.

## Complemento: a outra palestra da Anthropic

*Fonte: post que reproduz uma palestra de Mahes, PM da plataforma da Anthropic, sobre o mesmo tema.* Ela complementa a de Lamis com números e uma demonstração.

- **Três camadas de um sistema de memória**: armazenamento (dados e metadados), estrutura e conteúdo (arquivos, e skills como memória procedural) e processo (frequência, gatilhos e fontes das atualizações). O dreaming ataca principalmente a camada de processo.
- **Analogias**: computação em tempo de inferência (gastar tokens organizando a memória melhora o resultado final) e índice de busca (o custo de construir é amortizado entre todos que consultam).
- **Demonstração de SRE**: um alerta crítico dispara um agente que investiga e anota o que achou, e quando o alerta volta, outro agente lê a nota e pula etapas. Um dreaming sobre sete dias de sessões percebeu que vários agentes disparavam exatamente 60 segundos depois de um pico de CPU (sinal de lógica de retentativa ineficiente), uniu cinco entradas duplicadas e removeu uma obsoleta.
- **Números relatados** (testes iniciais, não generalizáveis): um cliente citou cerca de 90% menos erros de primeira passagem com memória, e a Harvey relatou seis vezes mais conclusão de tarefas num benchmark jurídico com dreaming.

## Relação com a camada de critério

O artigo [A camada de critério](camada-de-criterio.md), que estudei como apoio, trata de um problema vizinho: a memória e as skills dizem **o que** o agente sabe e **como** executar, mas não dizem **como decidir** quando a regra acaba.

| Ideia da palestra | Paralelo na camada de critério |
| --- | --- |
| Memória versionada, com a origem de cada mudança | Critério em arquivo versionado, com o hash do arquivo de origem |
| Permissões: o nível da organização é somente leitura | Limites: vale o mais restritivo, e um nível de baixo nunca afrouxa |
| Humano aceita ou rejeita as propostas do dreaming | Contradições entre níveis vão sempre para um humano resolver |
| Fronteira entre autonomia do agente e lógica determinística do harness | Só a injeção pelo orquestrador garante a aplicação do critério |

A diferença de direção: o dreaming **descobre** padrões no que os agentes já fizeram, e o critério **declara** de antemão o julgamento do especialista. Os dois se complementam: um dreaming poderia propor novos casos de julgamento para o arquivo de critério, com um humano aprovando.

## Ideia para levar

- O contexto multiplica a inteligência do modelo, e por isso vale investir nele.
- Comece simples (`CLAUDE.md`, skills, memória em arquivos com autonomia de escrita) e adicione versionamento, hash, permissões e portabilidade ao escalar.
- A memória in-band dá o ganho rápido. O dreaming resolve o que ela não enxerga: padrões entre sessões e frotas, e memórias obsoletas.
- O humano continua como aprovador, e tudo passa por caminho versionado e reversível.
- Veja também: [Fine-tuning agêntico da Meta](fine-tuning-agentico-meta.md), que também melhora o agente editando arquivos de conhecimento validados, e [Harness e Pi](harness-e-pi.md), sobre o "corpo" onde essa memória vive.

## Fontes

- Palestra: [Lamis Mukta, AI Native DevCon, junho de 2026](https://www.youtube.com/watch?v=tTcxVv8HHNw).
- Documentação: [Dreams, Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/dreams) e [anúncio do dreaming (19 de maio de 2026)](https://claude.com/blog/new-in-claude-managed-agents).
- Complemento: [Memory and dreaming for self-learning agents (Reading Hub)](https://washi4.github.io/reading-hub/posts/memory-and-dreaming-for-self-learning-agents/).
