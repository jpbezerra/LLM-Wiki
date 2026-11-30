# ENGENHARIA DE HARNESS: ESTUDO DE ONZE SISTEMAS

Estudo do artigo **"Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents – A Source-Code Study of Eleven Systems"** ([arXiv 2609.00006](https://arxiv.org/abs/2609.00006)), de Paul Barbaste (Inclusive Brains) e Tristan Darrigol, Germain Vu e Tom Wiltberger (Wavestone AI Lab), de **julho de 2026**.

A página [Harness e Pi](harness-e-pi.md) define o que é um harness e estuda um caso minimalista. Este artigo faz o passo seguinte: lê o **código-fonte** de onze harnesses de produção e compara como cada um resolve os mesmos problemas.

!!! note "Sobre estas notas"
    As notas vêm de uma leitura assistida do PDF completo, feita em três blocos. Os números (ferramentas, limiares, linhas de código) são os que o artigo reporta, e vale conferir no original antes de citá-los. As Observações 1 a 3 e os detalhes da "tese da plataforma" (Seção 14) não apareceram com clareza na leitura, então ficam só resumidas. O mapeamento do scaffold de 90 linhas para as recomendações é **inferência** (ver o fim da página).

## Tese e escopo

A ideia central é uma equação: **Agente = Modelo + Harness**. O harness é o runtime que liga o LLM ao mundo: loop, ferramentas, gestão de contexto, segurança, orquestração e extensões.

A tese do artigo é que, no primeiro semestre de 2026, o harness deixou de ser **ferramenta** e virou **plataforma**. Os sinais citados são SDKs importáveis, marketplaces, importadores de sessão entre fornecedores, governança empresarial via MDM, gateways de agente-como-modelo e meta-harnesses.

O trabalho **não faz benchmark nem ranking**. Ele descreve e compara arquiteturas. As pontuações de SWE-Bench que aparecem no texto (OpenHands 77,6%, Mini-SWE-Agent acima de 74%, Claude Code 72,7%, Codex 69,1%) são autorreportadas, de modelos e configurações diferentes, e os próprios autores as consideram não comparáveis.

### Por que mais um estudo

Os autores apontam lacunas nos trabalhos anteriores:

- surveys de benchmark reportam notas (sobretudo SWE-Bench) sem analisar a arquitetura;
- taxonomias conceituais descrevem padrões sem olhar implementações;
- a única taxonomia concorrente baseada em código (Rombaut, *Inside the Scaffold*, com 13 scaffolds abertos) deixou de fora os sistemas nativos dos provedores, justamente os que definem a fronteira do campo.

## O corpus

| Sistema | Observação do artigo |
| --- | --- |
| Claude Code | Snapshot de uma exposição de código de **março de 2026**, não uma release oficial |
| Codex CLI | Rust, máquina de estados assíncrona em Tokio |
| Gemini CLI | Modos de aprovação, suporte a A2A |
| Mistral Vibe | Loop sequencial, cinco eixos de extensão |
| OpenHands | Event sourcing, formato `.claude-plugin` |
| Aider | Loop com reflexão, 13 formatos de edição |
| Mini-SWE-Agent | Loop `while` de cerca de 100 linhas |
| Hermes | Cerca de 642 mil linhas, 69 ferramentas |
| Pi | Núcleo mínimo com host de extensões |
| OpenCode | Cerca de 578 mil linhas, arquitetura cliente/servidor |
| OpenClaw | Contraponto não focado em código |

Além deles, o **Omnigent** (Databricks) entra como contraste, porque é um *meta-harness*: é analisado como evidência sobre harnesses, não como um deles. O corpus cobre três linguagens (Python, TypeScript e Rust) e três ordens de grandeza de tamanho. Contagens de linhas são aproximadas e servem só para posicionar os sistemas.

## Os sete subsistemas

O artigo decompõe todo harness em sete subsistemas canônicos, mais duas camadas transversais: a **interface** (TUI, CLI, protocolo de IDE, servidor HTTP, SDK) e o **substrato de sessão** (transcrições, persistência, resume e fork).

1. Loop do agente
2. Integração com o LLM (inclusive o co-design modelo–agente)
3. Ferramentas e ações
4. Memória e contexto
5. Segurança e permissões
6. Orquestração multiagente
7. Extensibilidade

### 1. Loop do agente

Os loops são escritos à mão, com asyncio, Tokio ou Promises, e nenhum depende de framework. As variações:

- **Mini-SWE-Agent:** `while` linear, sem máquina de estados nem concorrência, com contexto crescendo sem limite.
- **Aider:** loop com **reflexão**. Depois de cada resposta, aplica as edições e roda lint e testes, com até 3 reflexões por padrão.
- **Hermes:** orçamento de iterações (90 por padrão), guardas de parada e verificação antes de encerrar.
- **OpenCode:** `while(true)` em que o próprio log de mensagens faz o papel de fila de trabalho.
- **OpenHands:** conversa com *event sourcing*, log persistente, histórico em árvore com cabeça móvel e lotes de ações em paralelo com locks por recurso.
- **Claude Code:** streaming via SSE e um Scheduler de máquina de estados (Validating, Executing, Completed ou Errored). As ferramentas são particionadas por segurança de concorrência: o padrão é "não concorrente" até a ferramenta declarar o contrário.
- **Codex:** máquina de estados assíncrona em Tokio.

!!! tip "Conclusão sobre o loop"
    A complexidade do loop **não prevê** desempenho em benchmark, mas prevê **prontidão para produção**. Boa parte do código de um sistema real cuida de segurança, UX, extensibilidade e clientes, não do loop.

### 2. Ferramentas e edição

- **Hermes:** registro singleton com 69 ferramentas, probes com TTL de 30 s e coerção de esquema (por exemplo, `"42"` vira 42).
- **Pi:** sete ferramentas atrás de uma interface *Operations*.
- **OpenCode:** 17 ferramentas com esquemas Effect, e troca `edit`/`write` por `apply_patch` para modelos GPT.
- **Carregamento adiado (deferred loading):** o Claude Code tem `shouldDefer` com 43 ferramentas. O Codex usa BM25 para achar ferramentas. O Hermes liga três ferramentas-ponte quando as definições passam de 10% da janela de contexto.

A estratégia de **edição de arquivos** é decisiva para a precisão (Observação 4):

| Sistema | Abordagem |
| --- | --- |
| Aider | 13 formatos, RelativeIndenter, diff_match_patch (limiar 0,95, distância 500); escolhe o formato por modelo |
| OpenCode | Cascata de 9 estágios com Levenshtein 0,65 |
| Hermes | Cadeia de 9 estratégias |
| Pi | Normalização NFKC, sem limiar de similaridade |
| Mistral Vibe | Migrou de SEARCH/REPLACE difuso para **correspondência exata** em um trimestre |
| Gemini CLI | Ganhou um "edit fixer" com LLM |

### 3. Memória e contexto

A Observação 5 diz que a **memória persistente** substituiu a compactação como fronteira da engenharia de contexto. Mesmo assim, sete dos onze sistemas usam **compactação por limiar com LLM**:

- **Claude Code:** buffer de 13.000 tokens e restauração de até 5 arquivos (50.000 tokens).
- **Gemini CLI:** dispara em 50% e mantém 30% recentes.
- **Pi:** dispara em 16.384 tokens.
- **OpenCode:** estima tokens por chars/4 e protege 40 mil tokens recentes.
- **Aider:** `max_tokens` de 1.024 e recursão de até 3 níveis.
- **Hermes:** rotaciona sessões em SQLite.
- **OpenHands:** passou de dez condensadores para três.
- **Codex:** agora usa um pipeline de consolidação por sub-agente.

Sobre **memória persistente**, o artigo identifica quatro modelos de governança de escrita: pelo agente, por humano com revisão, por modelo com limites e por recuperação agêntica antes do turno. Exemplos:

- **Codex:** extração em duas fases, com consolidação em git.
- **Gemini CLI:** caixa de entrada com revisão humana via `/memory`.
- **Hermes:** `MEMORY.md` limitado a 2.200 caracteres e `USER.md` a 1.375.

### 4. Segurança e permissões

A Observação 6 é a mais contraintuitiva: o isolamento em nível de SO é uma **escolha**, não consequência do tamanho do sistema. O Hermes (cerca de 642 mil linhas) não tem primitivas de isolamento e delega a seis backends. O OpenCode (cerca de 578 mil) só tem política. O Pi recusa o sandbox parcial por um argumento de segurança.

- **Claude Code:** três camadas, e rastreia negações.
- **Codex:** passou de duas para quatro camadas. Usa Starlark, o revisor LLM **Guardian** e sandbox nativo (Bubblewrap, Seatbelt, tokens restritos). Por isso o contraste "sem classificador LLM" com o Claude Code deixou de valer.
- **OpenHands:** analisadores combinados com fusão pelo pior caso.
- **Gemini CLI:** quatro modos de aprovação.
- **Hermes:** um piso de 12 padrões que sobrevive ao `-yolo`, 47 padrões de comandos perigosos e um módulo de 3.200 linhas.
- **OpenCode:** tree-sitter com um dicionário de aridade de cerca de 130 entradas.
- **OpenClaw:** limita prompts a 2 MB.

### 5. Orquestração multiagente

O padrão **coordenador–trabalhador** surgiu de forma independente em Claude Code, Codex, Gemini CLI, Mistral Vibe, OpenHands, Hermes, OpenCode e OpenClaw (Observação 7). Cada um otimiza algo diferente: custo, isolamento, portabilidade, simplicidade ou contenção.

- **Claude Code:** whitelist de 16 ferramentas e fork de contexto em seis dimensões.
- **Codex:** `SpawnAgentForkMode`, fan-out por CSV, modo de planejamento e papéis declarativos em TOML.
- **Hermes:** no máximo 3 filhos concorrentes, profundidade 1 e uma lista de bloqueio de seis ferramentas.
- **Mistral Vibe:** sequencial, com um único salto.
- **Pi:** pool de 4, com máximo de 8.
- **Gemini CLI:** aposta no protocolo A2A.

### 6. Extensibilidade

Na Observação 8, **skills superaram MCP em adoção**: 9 de 11 sistemas contra 8 de 11 (em abril era um empate em 6 e 8). Surgiram carregamento adiado quase universal, ativação condicional e uma cadeia de suprimento com registros, níveis de confiança e skills geradas por agentes.

- **Pi:** cerca de 33 eventos tipados e 78 exemplos.
- **OpenCode:** cerca de 20 hooks.
- **Mistral Vibe:** cinco eixos de extensão.
- **OpenClaw:** manifesto `openclaw.plugin.json`.
- **Aider:** registro com mais de 350 modelos.
- **OpenHands:** lê o formato `.claude-plugin`.

!!! warning "Convergência vira imitação"
    Formatos de hooks, plugins e importadores de sessão são copiados entre sistemas, e a política de comportamento migra da prosa do prompt para arquivos de configuração. O Pi chega a imitar a identidade do Claude Code em OAuth (o padrão *Harness Mimicry*).

## As duas ausências

São os achados mais fortes do artigo, estabelecidos em escala de onze sistemas e cerca de 4 milhões de linhas.

### Nenhum framework agêntico

Nenhum dos onze importa LangChain, LangGraph, LlamaIndex, AutoGen, CrewAI, Pydantic AI, Genkit, ADK, Semantic Kernel, Smolagents, Swarm, Agno e afins. O Gemini CLI não usa nem os frameworks do próprio Google. Os casos limítrofes são o Aider, com um extra opcional de llama-index para doc-RAG no `/help`, e o OpenCode, que usa o AI SDK da Vercel só na camada de provedores.

### Nenhum RAG com embeddings sobre código

Zero sistemas. A busca de código usa ripgrep, glob, tree-sitter, o RepoMap do Aider e arquivos de contexto em Markdown. Os motivos apontados são a estrutura determinística do código, a mudança constante dele e o custo operacional sem ganho marginal. A exceção é a **memória de conversa**: o OpenClaw tem busca híbrida (sqlite-vec com FTS5/BM25) ativada por padrão, e o Hermes usa FTS5 lexical.

## Catálogo de 29 padrões

**17 do estudo de abril:** Event Sourcing, Policy-as-Code, Recursive Composition, Polymorphic Edits, Deferred Loading, Template Method, Protocol Interfaces, LLM Summarization, Stuck Detection, Reflection Loop, Prompt Caching, Context Forking, Middleware Pipeline, JIT Repo Context, Skills, Conditional Activation e Turn-Level Checkpoint.

**12 novos:** Agent-Maintained Memory, Outer Verification Loop, Self-Improving Skill Loop, Lineage Compaction, Session-Tree Version Control, Minimal-Core/Extension-Host (Pi), Client/Server Harness (OpenCode e OpenHands), Model-Family Prompt Matrix, Cache-Dialect Fanout, Syntax-Aware Command Permissioning, Untrusted-Content Delimiting e Harness Mimicry.

## Análise longitudinal (abril a julho de 2026)

Os snapshots de abril foram mantidos e comparados com os de julho. O que mudou:

- **Edição:** o Mistral Vibe abandonou o fuzzy; o Gemini CLI ganhou o edit fixer. Uma nota de rodapé corrige abril: o Cline 2.7.5 nunca aplicava edições difusas, só gerava diagnósticos.
- **Sandbox:** a hipótese "sistema grande tem sandbox nativo" foi **refutada** por Hermes e OpenCode.
- **Segurança:** o Codex foi de duas para quatro camadas (com o Guardian).
- **Memória:** a compactação convergiu entre os sistemas.
- **Skills x MCP:** do empate para 9/11 contra 8/11.
- **Multiagente:** Codex e Claude Code se aproximaram.
- **Corpus:** cresceu para onze sistemas, com três novos.

## Omnigent: o meta-harness

O Omnigent, da Databricks, foi aberto em junho de 2026 (Apache 2.0), com cerca de 1 milhão de linhas no total e cerca de 312 mil de Python de produção. Ele **não é um harness de código**: não tem loop de edição, contexto de repositório nem estratégia de edição. Ele orquestra harnesses de terceiros.

- **Topologia em quatro níveis:** servidor, daemon do host, runner e um subprocesso de harness por conversa.
- **Registro:** 23 adaptadores canônicos e 16 aliases, cobrindo Claude Code, Codex, Cursor, OpenCode, Hermes, Pi, Goose, Qwen, Kimi, Kiro, Copilot e Antigravity.
- **Cinco modos de integração:** sdk-in-process, cli-subprocess, acp-subprocess, native-tui e native-server.
- **Conformance bench:** sondas de turnos básicos, chamadas de ferramentas, streaming, interrupções, override de modelo e negação de política.

As quatro capacidades acima da fronteira entre harnesses:

1. **Composição:** qualquer harness do registro pode ser sub-agente de outro.
2. **Política entre harnesses:** plano de três níveis (sessão, agente, admin), avaliadores CEL, Python ou classificador LLM, orçamentos por usuário e semântica *fail-closed*.
3. **Sandbox e egress uniformes:** bubblewrap com seccomp (Linux), Seatbelt (macOS), Job Objects (Windows) e um proxy de egress L7 com credential proxy sem segredos.
4. **Sessões compartilháveis:** transcrições duráveis, sincronização multi-dispositivo, ACLs, comentários de revisão, fork e troca de harness no meio da sessão.

O exemplo **Polly** é um orquestrador baseado em Claude que distribui trabalho para seis vendors em worktrees git por tarefa e **exige revisão entre vendors** (o revisor precisa ser de outro vendor).

## As 18 recomendações

**Loop e provedores**

- **R1:** comece com um loop `while` linear e migre para pipeline de middleware quando surgirem três ou mais políticas independentes.
- **R2:** se o harness tem modelo próprio, acople-o ao provedor de origem com um adaptador genérico de fallback. Senão, orce metadados por modelo.

**Ferramentas e edição**

- **R3:** comece só com `bash` e acrescente ferramentas conforme as falhas observadas.
- **R4:** acima de cerca de 15 ferramentas, adote carregamento diferido.
- **R5:** case o contrato de edição com o nível do modelo (substituição exata para modelos de fronteira, cascata fuzzy para os demais). Nunca edite por número de linha.

**Memória e contexto**

- **R6:** descubra automaticamente arquivos Markdown hierárquicos de contexto, incluindo nomes de convenções vizinhas.
- **R7:** compactação por limiar com buffer fixo, cauda recente verbatim, resumos incrementais e disparo reativo em overflow.
- **R8:** não construa RAG sobre código. Use ripgrep, glob, tree-sitter e o sistema de arquivos.

**Segurança**

- **R9:** para ferramenta de desenvolvedor (semi-confiável), sistema de aprovação em três modos (PLAN, DEFAULT, YOLO) com escopo de permissão.
- **R10:** para contextos empresariais, compartilhados ou automatizados, sandbox em nível de SO, política como código e trilha de auditoria por agente.
- **R11:** codifique regras de segurança como dados ou arquivos de política e mantenha um **piso** mesmo no modo YOLO.

**Multiagente e extensibilidade**

- **R12:** permaneça single-agent até identificar uma fase de exploração em largura em que contexto paralelo claramente vença a busca serial.
- **R13:** ofereça um servidor ACP (atende IDEs, hosts e meta-orquestradores) e mantenha sub-agentes in-process.
- **R14:** Skills para templates de capacidade e MCP para integrações externas, nessa ordem de prioridade.

**Anti-padrões**

- **R15:** não use frameworks de agentes no runtime do agente.
- **R16:** não monte camada de recuperação vetorial para código antes de provar ganho sobre ripgrep e tree-sitter.
- **R17:** não embrulhe cada API SaaS como ferramenta 1 para 1. Consolide.
- **R18:** não superengenheire a detecção de travamento, mas instale os limites baratos.

### O scaffold de 90 linhas

O artigo traz um scaffold mínimo de cerca de 90 linhas: loop linear, políticas em estilo middleware, quatro ferramentas (`bash`, `read_file`, `write_file`, `search_replace`), descoberta hierárquica de Markdown e compactação por limiar. A Observação 13 diz que ele implementa **dez das 18** recomendações e é compatível com as outras oito. Não tem sandbox, MCP/Skills nem multiagente.

!!! warning "Inferência"
    O texto não lista quais são as dez. Pelo que o código mostra, as mais prováveis são R1, R2, R3, R5, R6, R7, R8, R12, R15 e R18. Isso é uma dedução, não uma afirmação do artigo.

## Conclusões

1. A sofisticação do loop não prevê nota em benchmark, mas prevê prontidão para produção.
2. O acoplamento modelo–agente diz respeito ao **ciclo de atualização**, não à capacidade.
3. Segurança é cara e é escolha arquitetural: a correlação entre tamanho e sandbox caiu.
4. A orquestração multiagente convergiu para padrões hierárquicos. O ACP ganhou um terceiro papel (hospedar harnesses) e o A2A segue como aposta do Gemini CLI.
5. Skills lideram sobre MCP.
6. As duas ausências (frameworks e RAG sobre código) são reais, com explicação histórica na fusão entre harness e framework.
7. As arquiteturas se alinham com a série *Effective Agents* da Anthropic, embora tenham sido construídas de forma independente (Observação 10). A causa é questão aberta.
8. A virada para plataforma deixou de ser hipótese.

## Limitações declaradas

- É leitura de código, não medição em execução: não mede velocidade nem compara os sistemas numa mesma tarefa.
- A pontuação qualitativa envolve julgamento, e os autores pedem discordância.
- Não há citações de número de linha, e os tamanhos de código são datados de julho de 2026.
- O Claude Code é o elo mais fraco em reprodutibilidade, por causa do snapshot de março de 2026.
- A ausência de frameworks é conservadora: não rastreou forks internos, plugins dinâmicos nem distribuições transpiladas.
- O alinhamento com a Anthropic sugere, mas não prova, causalidade. Faltam entrevistas com engenheiros.

**Trabalhos futuros** citados: frameworks de avaliação unificados, arquitetura de referência, verificação formal de políticas como código, benchmark cross-system controlado, estudo de adoção de ACP e A2A, continuidade longitudinal trimestral, economia de meta-harness e análise causal do alinhamento com a Anthropic.

## Como isso se conecta ao resto da wiki

!!! tip "Ligações"
    - O **Pi** ([Harness e Pi](harness-e-pi.md)) aparece aqui como o exemplo de *Minimal-Core/Extension-Host*, com cerca de 33 eventos tipados.
    - As **skills** e a economia de contexto dialogam com [Otimização de tokens e roteamento](otimizacao-tokens-roteamento.md) e com o padrão "codebase wiki".
    - A memória persistente e a governança de escrita (quatro modelos) se ligam a [Dreaming e memória de agentes](dreaming-memoria-agentes.md) e a [Fine-tuning agêntico](fine-tuning-agentico-meta.md).
    - O piso de segurança que sobrevive ao YOLO e a política como código conversam com a [Camada de critério](camada-de-criterio.md).
