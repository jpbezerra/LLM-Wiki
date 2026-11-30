# DREAMING E MEMÓRIA DE AGENTES (LAMIS MUKTA)

Estudo da palestra **"Learning while you sleep: Beyond memory to dreaming"**, de Lamis Mukta (Applied AI, Anthropic), apresentada no **AI Native DevCon, Londres, junho de 2026** ([vídeo no YouTube](https://www.youtube.com/watch?v=tTcxVv8HHNw), cerca de 31 minutos). A página também junta a documentação oficial do *dreaming* e o artigo "The criterion layer", do Zenodo, que li como material de apoio.

!!! warning "Como esta página foi montada"
    Não consegui acessar o áudio nem a transcrição bruta do vídeo. O conteúdo da palestra vem de um resumo estruturado e fiel publicado pela Tessl (que indexa as sessões do evento), e os detalhes de produto vêm da documentação oficial da Anthropic. Onde algo não vem da palestra, eu marco a fonte. Se quiser uma versão mais fina, cole a transcrição do vídeo e eu refino.

## Tese

A inteligência dos modelos só se acumula quando o agente recebe **contexto durável e específico da organização**. Modelo mais forte não sabe sozinho as preferências do usuário nem a estrutura da sua base de código, e sem memória o agente repete na segunda execução os erros da primeira.

A palestra traça um caminho em duas etapas: primeiro a **memória dentro da sessão** (*in-band*), depois o **dreaming**, uma revisão **fora da sessão** (*out-of-band*) que olha muitas sessões de uma vez.

## A evolução das primitivas de contexto

| Primitiva | Ideia | Limite |
| --- | --- | --- |
| `CLAUDE.md` | Arquivo markdown carregado no início da sessão | Piora quando cresce demais |
| Ferramentas de memória | O agente decide quando ler e escrever, na própria sessão | Depende do agente lembrar de manter a memória |
| Skills e divulgação progressiva | O agente vê só o cabeçalho e carrega o detalhe sob demanda (analogia da estante de livros) | Descreve procedimento, não histórico |
| Sistema de arquivos como memória | Memórias em markdown, pesquisadas com `bash` e `grep`, com índice para busca eficiente | Precisa de guardrails em escala |

!!! note "Por que arquivos"
    Usar o sistema de arquivos segue a mesma lógica das Skills: em vez de impor um formato rígido, deixa o modelo decidir o que lembrar e como organizar, com ferramentas que ele já domina.

Um layout mínimo sugerido pelo resumo da Tessl separa a memória por escopo:

- `org/`: princípios e guia de estilo da organização.
- `team/`: fluxo de trabalho da equipe.
- `user/`: preferências de cada pessoa.
- `agent/`: rascunho do próprio agente.

## Problemas em produção

Com muitos agentes em paralelo, aparecem quatro dores: **conflitos de escrita**, **atualizações erradas ou maliciosas** que se propagam a todos os agentes, **dificuldade de saber quem mudou o quê** e **memórias desatualizadas**.

## Princípios para memória em produção

1. **Versionamento.** Guardar versões, permitir *rollback* e registrar a origem de cada mudança (sessão, transcrição, agente ou humano).
2. **Concorrência.** Verificar um *hash* do conteúdo antes e depois da escrita. Se o conteúdo mudou desde a leitura, a escrita é recusada e o agente refaz a edição. É concorrência otimista, sem travas pesadas.
3. **Permissões.** A memória da organização pode ser somente leitura, enquanto o rascunho do agente tem escrita liberada.
4. **Portabilidade.** A curadoria fica acessível por APIs limpas, usável por vários serviços e *harnesses*.
5. **Divulgação progressiva.** Descoberta leve, com o detalhe carregado só quando relevante (citado como dimensão extra no resumo da Tessl).

Com esses guardrails, o ganho citado é que o agente **melhora na segunda execução da mesma tarefa, gasta menos tokens e fica mais rápido**.

!!! example "Auditoria de exemplo"
    Vários agentes gravando no mesmo arquivo compartilhado, sem controle de concorrência, é o caso clássico de risco. A correção é um *gate* de escrita que detecta edição obsoleta e obriga o agente a reler o arquivo antes de propor mudanças. Escritas em toda a organização são de alto risco sem revisão, reversão e permissões.

## Os limites da memória in-band

- **Foco dividido.** O agente reparte atenção entre fazer a tarefa e manter a memória, e os dois competem pelos mesmos recursos.
- **Visão estreita.** Ele só enxerga a própria sessão, então não vê padrões entre sessões nem entre frotas de agentes.

## Dreaming

**Dreaming** é um processo **assíncrono, em lote e com recursos próprios** que revisa as transcrições de muitas sessões, identifica padrões de falha e **propõe mudanças na memória**.

!!! tip "Analogia da escola"
    Os agentes são professores, cada um vendo a sua turma. O dreaming é o diretor, que analisa a escola inteira e percebe o que nenhum professor sozinho perceberia.

### Exemplos que a palestra dá

- **Tópico ausente do currículo**: todos os alunos erram a mesma questão, e só quem olha o conjunto vê que o assunto nunca foi ensinado.
- **Configuração errada de ferramenta**: um cálculo feito em radianos quando deveria ser em graus.
- **Padrão organizacional indesejado**: uso excessivo de travessões nos textos.

### Como desenhar o processo

O resumo da Tessl descreve seis etapas:

1. Coletar o repositório de memória existente.
2. Reunir um lote de sessões ou transcrições anteriores.
3. Um revisor separado identifica padrões recorrentes de falha.
4. Propor mudanças na memória, com exemplos e estatísticas de frequência.
5. Um humano (ou um gate de política) aceita ou rejeita cada proposta.
6. As mudanças aceitas entram pelo caminho versionado normal da memória.

Na palestra, a arquitetura é um **orquestrador que coordena sub-agentes**, cada um analisando transcrições, incluindo ferramentas e metadados. O humano continua no circuito como aprovador.

### Memória e dreaming em paralelo

| | Memória in-band | Dreaming |
| --- | --- | --- |
| Quando | Durante a tarefa | Depois, em segundo plano |
| Visão | Uma sessão | Muitas sessões e agentes |
| Recursos | Compete com a tarefa | Capacidade dedicada |
| Ganho | Imediato | Consolida, remove o obsoleto e organiza |

O custo extra do dreaming tende a se pagar com menos retrabalho.

### Recomendação final

Comece simples: `CLAUDE.md`, skills e agentes gerenciando a própria memória. Ao escalar, adicione os guardrails e um processo de dreaming. A palestra destaca que o tema **não é exclusivo de programação**.

### Perguntas do público

- **Onde encontrar uma implementação?** A palestrante indicou a API de memória e dreaming do Claude Managed Agents, que traz versionamento e hash.
- **Permissões em empresas grandes?** Dá para escolher quais transcrições entram no job de dreaming, espelhando as permissões de cada usuário.
- **"Estamos reinventando bancos de dados?"** A resposta foi traçar a fronteira entre o que o agente faz de forma autônoma e a lógica determinística do harness, reaproveitando princípios de engenharia de software já consolidados.

!!! note "Atribuição do Q&A"
    O resumo da Tessl avisa que os rótulos de quem fala no Q&A podem ser pouco confiáveis. Trate essas respostas como o sentido geral, não como citação.

## Dreaming na API (documentação oficial)

*Fonte: documentação do Claude Managed Agents, não a palestra.* O recurso está em **pesquisa prévia (research preview)** e exige acesso solicitado.

- **O que é.** Um *dream* é um job assíncrono. Ele lê um **memory store** existente mais **1 a 100 sessões** passadas e gera um **novo memory store**: duplicatas unidas, entradas obsoletas ou contraditórias trocadas pelo valor mais recente, e novos insights.
- **A entrada nunca é alterada.** Dá para revisar a saída e descartá-la, ou anexá-la a sessões futuras no lugar da original.
- **Campo `instructions`.** Orienta a síntese em alto nível (por exemplo, "foque em preferências de estilo de código"). O pipeline é uma passada de síntese, não um editor: ordens do tipo "troque a frase X por Y" geralmente não produzem mudança. Para edições pontuais, use a API de Memory Stores direto na saída.
- **Ciclo de vida.** `pending`, `running`, `completed`, `failed` ou `canceled`. Costuma levar de minutos a algumas horas, conforme o número de transcrições. Em falha ou cancelamento, a saída fica parcial para inspeção.
- **Custo.** Cobrado ao preço normal de tokens do modelo escolhido, crescendo mais ou menos linearmente com o número e o tamanho das sessões. A recomendação é começar com um lote pequeno.
- **Restrições.** Não é elegível para ZDR nem HIPAA, e as transcrições ficam guardadas até você apagá-las.

Requer os cabeçalhos beta `managed-agents-2026-04-01` e `dreaming-2026-04-21`.

## Complemento: palestra da equipe de plataforma

*Fonte: post de blog que reproduz outra palestra da Anthropic sobre memória e dreaming (apresentada por Mahes, PM da plataforma).* Vale como contraponto, porque traz números e uma demonstração.

- **Três camadas de um sistema de memória**: armazenamento (dados e metadados), estrutura e conteúdo (arquivos e Skills como memória procedural) e processo (frequência, gatilhos e fontes das atualizações). O dreaming ataca principalmente a terceira.
- **Por que fora de banda**: enxerga padrões entre agentes, separa o objetivo "concluir a tarefa" do objetivo "manter a memória saudável" e não adiciona latência ao caminho principal.
- **Analogias**: computação em tempo de inferência (gastar tokens para organizar melhora o resultado) e índice de busca (o custo de construir é amortizado entre todos que consultam).
- **Demonstração de SRE**: um alerta crítico dispara um agente que registra o que descobriu, e quando o alerta volta, outro agente lê a nota e pula etapas. Um dreaming sobre sete dias achou que vários agentes disparavam exatamente 60 segundos após um pico de CPU (sinal de retentativa ineficiente), uniu cinco entradas duplicadas e removeu uma obsoleta.
- **Números relatados** (testes iniciais, sem generalização): um cliente citou cerca de 90% menos erros de primeira passagem com memória, e a Harvey relatou seis vezes mais conclusão de tarefas num benchmark jurídico com dreaming.

## Material de apoio: a camada de critério

O artigo **["The criterion layer: bringing human judgment to AI agents"](https://zenodo.org/records/24248512)**, de Rafael Vieira Rodrigues Silva (Zenodo, 15 de novembro de 2026, CC BY 4.0, em inglês e português), aborda um problema vizinho: a **memória e as skills dizem *o que* e *como* fazer, mas não carregam o julgamento de quem responde pelo resultado**.

!!! warning "Só li o resumo"
    O PDF do Zenodo não abriu para mim (veio como binário), e o repositório de código citado não pôde ser lido sem aprovação. O que está abaixo vem **apenas do resumo público**. Para os detalhes (ordem das decisões, como medir o ganho, observações), vale ler o PDF.

Segundo o resumo, o autor propõe uma **camada de critério**: arquivos **declarados, versionados e verificáveis**, um para cada elemento da arquitetura (orquestrador, agentes e skills). Ele afirma tê-la usado em situações reais, com melhora na entrega do orquestrador, dos agentes e da skill que a receberam. O código está em [rafavieiraxd/criterio-creator](https://github.com/rafavieiraxd/criterio-creator).

### Como conecta com a palestra

| Ideia da palestra | Paralelo na camada de critério |
| --- | --- |
| Memória versionada, com origem de cada mudança | Critério em arquivos versionados e verificáveis |
| Humano aceita ou rejeita as propostas do dreaming | Julgamento humano declarado, não implícito |
| Escopos `org/team/user/agent` | Um arquivo de critério por elemento da arquitetura |

A diferença de foco: o dreaming **descobre** padrões a partir do que os agentes fizeram, e a camada de critério **declara** de antemão o padrão de qualidade esperado. Os dois se complementam: um dreaming poderia propor atualizações para o arquivo de critério, com um humano aprovando.

## Ideia para levar

- Memória in-band resolve o ganho imediato, e dreaming resolve o que ela não enxerga: padrões entre sessões.
- O humano fica como **aprovador** das mudanças, e tudo passa por caminho **versionado e reversível**.
- Em escala, os guardrails (versionamento, hash, permissões, portabilidade) vêm antes de qualquer automação de memória.
- Relação com outras páginas: o [Fine-tuning agêntico da Meta](fine-tuning-agentico-meta.md) também melhora o agente por edição validada de arquivos de conhecimento, e o [Harness e Pi](harness-e-pi.md) explica o "corpo" onde essa memória vive.

## Fontes

- Palestra: [Lamis Mukta, AI Native DevCon, junho de 2026](https://www.youtube.com/watch?v=tTcxVv8HHNw).
- Resumo e skill da palestra: [Tessl, AI Native DevCon 2026 London](https://tessl.io/registry/ainativedev/latest-aidevcon-speakers-london-2026/files/talk-lamis-context-engineering-dreaming/SKILL.md).
- Documentação: [Dreams, Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/dreams) e [anúncio de dreaming (19 de maio de 2026)](https://claude.com/blog/new-in-claude-managed-agents).
- Complemento: [Memory and dreaming for self-learning agents (Reading Hub)](https://washi4.github.io/reading-hub/posts/memory-and-dreaming-for-self-learning-agents/).
- Apoio: [The criterion layer (Zenodo, DOI 10.5281/zenodo.24248512)](https://zenodo.org/records/24248512).
