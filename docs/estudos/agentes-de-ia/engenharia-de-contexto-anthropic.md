# ENGENHARIA DE CONTEXTO PARA AGENTES (ANTHROPIC)

Estudo do artigo **"Effective context engineering for AI agents"**, publicado pela Anthropic em [anthropic.com/research](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). O texto define o que é engenharia de contexto, explica por que o contexto é um recurso escasso e reúne as técnicas para agentes que trabalham por muito tempo.

## Engenharia de contexto vs. engenharia de prompts

**Contexto** é o conjunto de tokens que entra no modelo quando ele gera uma resposta. A **engenharia de prompts** trata de escrever e organizar instruções, e dominou a época em que os usos eram tarefas pontuais, como classificação ou geração de texto.

A **engenharia de contexto** é a evolução natural: é a curadoria e a manutenção de *todos* os tokens que chegam ao modelo na inferência. Isso inclui instruções de sistema, ferramentas, integrações via MCP, dados externos e o histórico de mensagens.

Em agentes de vários turnos, o contexto é reavaliado a cada passo, porque cresce a quantidade de informação potencialmente relevante e é preciso filtrá-la. Por isso a engenharia de contexto é **iterativa**, enquanto escrever um prompt é uma tarefa pontual.

## Context rot e o orçamento de atenção

**Context rot** (apodrecimento de contexto) é a queda na capacidade de o modelo recuperar informação corretamente conforme o número de tokens cresce. Testes do tipo "agulha no palheiro" mostram o fenômeno.

!!! note "Contexto é recurso finito"
    O contexto tem retornos marginais decrescentes. Cada token novo consome parte de um **orçamento de atenção**.

A causa vem da arquitetura transformer: cada token se relaciona com todos os outros, então o número de relações cresce de forma quadrática. Além disso, os modelos veem mais sequências curtas que longas no treino, e ficam menos preparados para dependências em contextos extensos. As técnicas de extensão de contexto ajudam, com alguma perda na compreensão de posição. O resultado é uma **degradação gradual**, não um corte abrupto.

## Anatomia de um contexto eficaz

O princípio central é achar o **menor conjunto possível de tokens de alto sinal** que maximize a chance do resultado desejado.

| Componente | Boa prática | Falha comum |
|---|---|---|
| Prompt de sistema | Claro e direto, na "altitude certa"; seções marcadas com XML ou Markdown; começar mínimo e refinar pelas falhas | Lógica rígida e frágil (if-else no prompt) ou orientação vaga que pressupõe contexto compartilhado |
| Ferramentas | Contrato claro entre agente e ambiente: autocontidas, tolerantes a erro, parâmetros descritivos, sem sobreposição | Conjuntos inchados com escolhas ambíguas |
| Exemplos (few-shot) | Poucos exemplos diversos e canônicos | Lista longa de regras e casos de borda |
| Histórico e demais partes | Informativos e enxutos | Acúmulo sem filtro |

!!! tip "Teste da ferramenta"
    Se um engenheiro humano não consegue dizer qual ferramenta usar numa situação, o agente também não vai conseguir. "Mínimo" no prompt de sistema não significa necessariamente "curto".

## Recuperação de contexto e busca agêntica

Um agente, aqui, é simplesmente um LLM que usa ferramentas em loop, de forma autônoma.

- **Recuperação prévia (embeddings).** A abordagem tradicional traz trechos relevantes *antes* da inferência.
- **Just-in-time.** O agente guarda só identificadores leves (caminhos de arquivo, consultas salvas, links) e carrega os dados sob demanda, por ferramentas. Espelha a cognição humana, que usa índices e sistemas de organização em vez de memorizar tudo.
- **Metadados como sinal.** Estrutura de pastas, nomes de arquivo e datas ajudam o agente a entender a finalidade e a relevância de cada coisa.
- **Divulgação progressiva.** O agente descobre contexto aos poucos e mantém na memória de trabalho só o necessário.
- **Trade-off.** Explorar em tempo de execução é mais lento e exige boas ferramentas e heurísticas, senão o agente gasta contexto em becos sem saída.
- **Estratégia híbrida.** Carrega-se parte dos dados no início e o resto é explorado depois. O exemplo é o Claude Code: arquivos `CLAUDE.md` entram de saída, e `glob` e `grep` buscam o resto sob demanda. Essa mistura serve melhor a conteúdo menos dinâmico, como trabalho jurídico ou financeiro.

A recomendação geral: **comece pela solução mais simples que funcione**.

## Tarefas de longo horizonte

Migrações de grandes bases de código ou pesquisas extensas excedem a janela de contexto. Janelas maiores não bastam, porque a poluição de contexto e a relevância continuam sendo problemas. O artigo propõe três técnicas.

### Compaction (compactação)

Resumir a conversa perto do limite e reiniciar uma janela nova com o resumo. No Claude Code, o histórico é compactado preservando decisões de arquitetura, bugs em aberto e detalhes de implementação, e descartando saídas redundantes de ferramentas. O agente segue com o resumo mais os arquivos acessados recentemente.

O desafio é equilibrar o que manter e o que descartar: compactar demais pode eliminar detalhes sutis que importam depois. A orientação é primeiro **maximizar a revocação** (não perder nada relevante) e só depois melhorar a precisão, cortando o supérfluo. A forma mais leve de compactação é **limpar resultados de ferramentas** antigos.

### Anotações estruturadas (memória agêntica)

O agente escreve notas regularmente numa memória **fora** da janela e as recupera depois. Exemplos: listas de tarefas no Claude Code ou um arquivo `NOTES.md`. O caso do Claude jogando Pokémon ilustra: ele mantém contadores de progresso, mapas explorados e estratégias de combate, e retoma o trabalho lendo as próprias notas depois de resets de contexto. A Anthropic também lançou, em beta, uma ferramenta de memória baseada em arquivos para guardar estado entre sessões.

### Sub-agentes

Um agente principal coordena o plano de alto nível, e sub-agentes especializados executam tarefas focadas, cada um com janela limpa. Cada sub-agente pode explorar bastante, mas devolve só um resumo condensado, de uns 1.000 a 2.000 tokens. O contexto detalhado da busca fica isolado, e o principal se concentra em sintetizar. A abordagem rendeu mais em pesquisas complexas que sistemas de agente único.

### Quando usar cada uma

| Técnica | Situação ideal |
|---|---|
| Compactação | Conversas longas, com muita troca de ideias |
| Anotações estruturadas | Desenvolvimento iterativo com marcos claros |
| Multi-agentes | Pesquisa e análise complexas, em que a exploração paralela compensa |

## Recomendações finais

1. Trate o contexto como recurso escasso: o menor conjunto de tokens de alto sinal.
2. Comece com prompts e ferramentas minimalistas, teste com o melhor modelo e refine conforme as falhas.
3. Desenhe ferramentas claras, sem sobreposição e com saídas econômicas em tokens.
4. Use exemplos diversos e canônicos em vez de listas extensas de regras.
5. Escolha entre carregamento prévio, busca just-in-time ou híbrido conforme a dinamicidade do conteúdo.
6. Use compactação, anotações e sub-agentes em tarefas longas.
7. Modelos mais capazes pedem menos engenharia prescritiva e dão mais autonomia, mas a gestão cuidadosa do contexto continua central.

## Ligações com outras páginas

- A palestra de [Dreaming e memória de agentes](dreaming-memoria-agentes.md) aprofunda a linha das anotações estruturadas e da memória como sistema de arquivos.
- O [cookbook de ferramentas de context engineering](cookbook-ferramentas-contexto.md) mostra como compactação, limpeza de resultados e memória aparecem como primitivas da API.
- O [Memento](memento-contexto-aprendido.md) leva a ideia de gerenciar contexto para dentro do próprio modelo.
