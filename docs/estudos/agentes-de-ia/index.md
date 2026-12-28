# AGENTES DE IA

Como agentes de IA (coding agents e agentes de decisão em geral) são construídos, otimizados e orquestrados por dentro — o "corpo" que envolve um LLM (harness), como ele aprende com correções sem retreino de pesos, como evita gastar tokens caros em trabalho mecânico, e como modelos especializados de decisão entram nesse ecossistema.

## Conteúdo

### Harness e custo

Como o agente é montado por dentro e como gastar menos com ele.

- [Harness e Pi](harness-e-pi.md) — o que é um harness, e o Pi (pi.dev) como estudo de caso de harness minimalista.
- [Engenharia de harness: estudo de onze sistemas](engenharia-de-harness-onze-sistemas.md) — análise de código-fonte de onze coding agents (Claude Code, Codex, Aider, Pi etc.): sete subsistemas, 29 padrões, as duas ausências (frameworks e RAG) e 18 recomendações.
- [Otimização de tokens e roteamento de modelos](otimizacao-tokens-roteamento.md) — o caso Portal/Spotify, roteamento nativo no Claude Code e o padrão "codebase wiki".
- [Portal by Spotify: 90% menos tokens](portal-spotify-shunt.md) — estudo detalhado do artigo do Spotify: modos, hooks do plugin shunt, scripts, lições e limites.

### Contexto e memória

O que o agente enxerga em cada momento e o que ele leva de uma sessão para outra.

- [Engenharia de contexto para agentes (Anthropic)](engenharia-de-contexto-anthropic.md) — context rot, orçamento de atenção, busca just-in-time, compactação, anotações estruturadas e sub-agentes.
- [Cookbook: ferramentas de context engineering](cookbook-ferramentas-contexto.md) — compaction, tool-result clearing e memory na API, com parâmetros e experimentos medidos.
- [Memento: LLMs que gerenciam o próprio contexto](memento-contexto-aprendido.md) — o modelo aprende a comprimir o raciocínio em mementos e descartar blocos do cache KV.
- [Dreaming e memória de agentes (Lamis Mukta)](dreaming-memoria-agentes.md) — da memória dentro da sessão ao "dreaming" fora dela: primitivas de contexto, guardrails de produção e a API oficial.

### Qualidade e decisão

Como o agente aprende com correções, decide melhor e é conferido.

- [Fine-tuning agêntico: a abordagem da Meta](fine-tuning-agentico-meta.md) — "aprender" sem retreinar pesos, via edição validada de arquivos de conhecimento/procedimento.
- [Jev: modelos de decisão](jev-modelos-decisao.md) — um modelo "System One" feito para decisões estruturadas em vez de prosa, e seu desempenho como juiz barato.
- [Camada de critério: julgamento humano para agentes](camada-de-criterio.md) — um arquivo de critério por orquestrador, agente e skill, a ordem das decisões e como medir o ganho com casos reservados.
- [Travas para pipelines de ML (humanos e agentes)](travas-pipelines-ml.md) — divisão por grupo, métrica, baseline e auditor independente, a partir do Model Specializer (Google).

!!! note "Por que essas páginas estão juntas"
    Todas tratam do mesmo problema de fundo — como fazer um agente de IA raciocinar bem sem desperdiçar tempo/dinheiro/contexto em trabalho que não precisa do modelo mais caro/forte. Harness é a infraestrutura geral; roteamento de tokens é a otimização de custo tático; fine-tuning agêntico da Meta é a otimização de qualidade/conhecimento ao longo do tempo; Jev é um modelo inteiro desenhado só para a parte de "decisão/roteamento" desse ciclo. Dreaming e memória tratam de como o agente acumula aprendizado entre sessões, e a camada de critério, de como ele herda o julgamento de um especialista, ambos sem trocar o modelo. As três páginas de contexto (artigo da Anthropic, cookbook e Memento) cobrem o mesmo recurso escasso em três camadas: a teoria, as primitivas da API e o modelo que aprende a gerir o próprio contexto. A página de travas olha para a confiabilidade: como garantir que o agente cumpriu as etapas e relatou o que de fato aconteceu.
