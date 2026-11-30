# COOKBOOK: FERRAMENTAS DE CONTEXT ENGINEERING

Estudo do cookbook **"Context engineering: memory, compaction, and tool clearing"** da [Claude Platform](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools). Ele mostra, com experimentos medidos, como gerenciar o contexto de agentes de longa duração usando três primitivas da API. É a versão prática do artigo [Engenharia de contexto para agentes](engenharia-de-contexto-anthropic.md).

!!! note "Escopo da leitura"
    O resumo cobre a maior parte da página. A seção final sobre como ajustar o comportamento da memória veio truncada na leitura, então não está detalhada aqui.

## O problema

Em tarefas longas, resultados de ferramentas, raciocínio do modelo e mensagens do usuário se acumulam. O desempenho cai antes mesmo de bater no limite de tokens (*context rot*): quanto mais tokens na janela, pior a recuperação precisa. O objetivo é manter o menor conjunto de tokens com alto sinal.

O exemplo é um **agente de pesquisa** que lê oito documentos de revisão sobre organismos-modelo para pesquisa de envelhecimento (cerca de 329 mil tokens no total), toma notas e sintetiza uma comparação. A tarefa pede os três tipos de gestão de contexto.

## As três primitivas

| Primitiva | Onde atua | Custo | Perde informação? | Para quê |
|---|---|---|---|---|
| **Compaction** | Transcrição inteira (mensagens, chamadas, resultados, até compactações anteriores) | Inferência para gerar o resumo | Sim: fatos centrais ficam, detalhes tendem a sumir | Diálogo e raciocínio que não dá para re-obter |
| **Tool-result clearing** | Dentro da transcrição: troca o corpo de `tool_result` antigos por um placeholder curto | Barato, sem inferência | Só do que é re-obtível | Leituras de arquivo, buscas, respostas de API |
| **Memory** | Armazenamento externo persistente, lido e escrito pelo agente | Você implementa o backend | Não | Conhecimento que precisa sobreviver **entre sessões** |

No clearing, o registro da chamada (`tool_use`) permanece e só o corpo volumoso sai. Se o agente precisar do dado de novo, chama a ferramenta outra vez. A memória é uma ferramenta **do lado do cliente**: a API dá o protocolo, e você implementa o backend de arquivos.

## Configuração na API

| Primitiva | Identificador | Beta header | Gatilho | Parâmetros principais |
|---|---|---|---|---|
| Compaction | `compact_20260112` | `compact-2026-01-12` | Limiar de tokens (mínimo 50K) | `trigger` (padrão 150K), `instructions`, `pause_after_compaction` |
| Clearing | `clear_tool_uses_20250919` | `context-management-2025-06-27` | Limiar de tokens | `trigger` (padrão 100K), `keep` (padrão 3), `clear_at_least`, `exclude_tools`, `clear_tool_inputs` |
| Memory | `memory_20250818` | não exige | O próprio modelo decide | Você implementa `view`, `create`, `str_replace`, `insert`, `delete`, `rename` |

Pontos de atenção:

- Com compaction, é preciso **devolver o bloco `compaction`** na requisição seguinte. A API descarta o que veio antes dele.
- O clearing combina com `clear_thinking_20251015` para blocos de raciocínio estendido. Se os dois forem usados, o de thinking vai **primeiro** na lista `edits`.
- O campo `context_management.applied_edits` da resposta mostra quantas chamadas e tokens foram limpos, e serve para medir cada configuração.

## Resultados dos experimentos

!!! example "Baseline, sem gestão de contexto"
    Pico de cerca de 335 mil tokens em 5 turnos, dentro de uma janela de 1M. Numa janela de 200K a execução teria parado no turno 4, com a API rejeitando a requisição seguinte. Mesmo em 1M, cerca de 96% do contexto eram conteúdo de arquivos, e a recuperação de detalhes antigos tende a piorar.

!!! example "Compaction (gatilho em 180K)"
    Pico de cerca de 169 mil tokens, com uma compactação no turno 4 gerando um resumo de cerca de 2,8 mil tokens. Num teste de sondagem, os fatos de alto nível sobreviveram (3 de 3), mas valores específicos de tabelas de apêndice se perderam (0 de 3).

!!! example "Clearing (gatilho em 30K, keep=4, clear_at_least=10K)"
    Pico de cerca de 173 mil tokens, com quatro eventos de limpeza. Sete das oito leituras saíram do contexto, então recuperá-las exigiria reler os arquivos. O próprio texto admite uma limitação: cada leitura de arquivo adiciona cerca de 27 mil tokens de uma vez, então o gatilho não evita o pico **naquele turno**. A limpeza limita o crescimento depois.

!!! example "Memory (duas sessões)"
    A sessão 1 leu quatro documentos e salvou uma síntese de cerca de 3 mil tokens em `/memories`. Na sessão 2 sem memória, foram 8 leituras e pico de cerca de 334 mil tokens. Com memória, foram 4 leituras e pico de cerca de 173 mil.

## Quando usar cada uma

- **Conteúdo de ferramenta re-obtível** (arquivos, buscas, APIs): clearing, barato e sem perda real.
- **Diálogo e raciocínio não re-obtíveis**: compaction, que guarda a substância de forma resumida.
- **Conhecimento que sobrevive entre sessões**: memory.
- **Combinação**: as três podem atuar juntas. O cookbook mostra uma execução com as três, usando gatilhos e `keep` mais altos para dividir o trabalho entre clearing e compaction.

Outras alavancas citadas: **sub-agentes**, que isolam trabalho em contextos próprios, e **chamada programática de ferramentas**, que mantém resultados grandes fora da janela.

## Dicas de implementação

- **Compaction.** O parâmetro `instructions` **substitui** o prompt padrão inteiro, não o complementa. Se usá-lo, inclua o enquadramento completo, inclusive a exigência de envolver o resumo em tags `<summary>`. Para o agente de pesquisa, vale mandar preservar valores quantitativos com o organismo de origem e indicar quais documentos já foram lidos.
- **Clearing.** A limpeza **invalida prefixos em cache**, então cada disparo gera custo de escrita de cache. O `clear_at_least` existe para garantir que a limpeza compense. Teste `trigger` e `keep` com a carga real, olhando `applied_edits`.
- **Memory.** A ferramenta injeta automaticamente um protocolo que manda consultar `/memories` antes de qualquer outra coisa. Dá para direcionar o que é salvo com instruções de tópico no prompt de sistema.
- **Segurança.** O handler de exemplo evita *path traversal* com `_resolve`. Em produção, limite também o tamanho de arquivos e do diretório.

!!! warning "Código didático"
    O código do cookbook é uma versão simplificada de cada mecanismo. A API oferece implementações mais robustas, com gatilho automático, pareamento correto de blocos e exclusão de ferramentas.

## Ligações com outras páginas

- [Engenharia de contexto para agentes](engenharia-de-contexto-anthropic.md): a teoria por trás das três primitivas.
- [Dreaming e memória de agentes](dreaming-memoria-agentes.md): a memória entre sessões e a API oficial.
- [Otimização de tokens e roteamento](otimizacao-tokens-roteamento.md): outra frente de economia de tokens, via roteamento de modelos.
