# PORTAL BY SPOTIFY: 90% MENOS TOKENS NO CLAUDE CODE

Estudo detalhado do artigo [Portal by Spotify cut my Claude Code token usage by 90%](https://engineering.atspotify.com/2026/9/portal-by-spotify-cut-my-claude-code-token-usage-by-90), de Dimitri Mazmanov (Principal Product Manager, Spotify), publicado em 3 de setembro de 2026 no blog de engenharia do Spotify.

!!! note "Relação com outra página"
    A seção 1 de [Otimização de tokens e roteamento de modelos](otimizacao-tokens-roteamento.md) traz um resumo curto deste caso e compara com outros padrões. Esta página aprofunda o artigo em si: o plugin, os hooks, os scripts e as lições.

## Tese

Boa parte do trabalho de um agente de programação é **entrada e saída de dados, não raciocínio**: ler vários arquivos para responder uma pergunta simples, gerar testes que seguem um padrão que já existe, atualizar documentação. Esse trabalho gasta muitos tokens e exige pouco raciocínio. A proposta é mandá-lo para um modelo mais barato e reservar o modelo de fronteira para os problemas que de fato precisam dele.

O autor motiva isso com custo: cita uma estimativa da Gartner de que o custo de programar com IA passará o salário médio de um desenvolvedor até 2028, e diz que alguns líderes de engenharia já gastam de US$ 200 a US$ 500 por desenvolvedor por mês em tokens, com casos acima de US$ 2.000.

## Arquitetura

O sistema tem uma base (os modos do AiKA) e três camadas por cima.

| Camada | Componente | Papel |
| --- | --- | --- |
| Base | **Modos do AiKA** | Definem *como* o modelo trabalhador responde |
| 1 | **Hooks** `PreToolUse` | Decidem *quando* delegar, com enforcement |
| 2 | **Scripts** de delegação | Cuidam de *como* chamar a CLI do Portal |
| 3 | **Skills** | Orientam o Claude sobre quando e como usar os scripts |

### Base: modos do AiKA

Modos são agentes declarativos executados num runtime efêmero. Cada um é configurado com instruções, modelo, parâmetros (como temperatura) e ferramentas MCP, sem infraestrutura para gerenciar. Foram criados dois modos públicos, ambos com Gemini 2.5 Flash como trabalhador e temperatura 0,2:

- **bulk-reader**: lê arquivos e responde em tópicos estruturados, sem prosa.
- **code-writer**: gera código seguindo um arquivo de referência e devolve apenas o código.

Os modos são resolvidos por nome, com prioridade para os do usuário, depois da equipe e por fim os públicos. Por isso um fork do `bulk-reader` substitui o original sem mudar o plugin.

### Camada 1: hooks (plugin `shunt`)

O plugin **shunt** registra hooks `PreToolUse` no Claude Code:

- **check-file-size**: bloqueia leituras de arquivos acima de um limite e redireciona o Claude para o `bulk-reader`. O padrão é 350 linhas, ajustável com `SHUNT_MIN_LINES`. Leituras direcionadas (com offset/limit) passam.
- **check-bash-read**: intercepta `cat`, `head`, `tail`, `less` e `more` em arquivos grandes, para o Claude não contornar o bloqueio pelo shell. Comandos com pipe passam.

### Camada 2: scripts de delegação

Wrappers em bash sobre a CLI do Portal:

- **bulk-read**: embrulha cada arquivo em tags XML e envia a pergunta ao `bulk-reader`.
- **code-write**: envia uma especificação e um arquivo de referência ao `code-writer`, remove cercas de markdown e pode gravar o resultado direto em disco. O Claude nunca vê o código gerado, então não paga tokens de saída por ele.

### Camada 3: skills

Arquivos markdown que explicam ao Claude quando e como usar os scripts. Se ele ignorar a skill, o hook ainda bloqueia a leitura cara, e isso torna o sistema resiliente.

!!! tip "Saída restrita"
    O `code-writer` é instruído a devolver só o código. Assim o trabalhador não produz explicações que o Claude teria de processar depois.

## Resultados

Os testes foram num monorepo Java, com quatro cenários. No **bulk-read**, a economia média foi de cerca de **90%** de tokens, comparando a leitura direta dos arquivos com o resumo do `bulk-reader`.

No **code-write** a medição é mais difícil. Sem o shunt, o Claude lê os arquivos de referência *e* gera o código como tokens de saída, que são caros. Com o shunt, o código vai direto para o disco.

!!! warning "Cuidado com o número"
    Os 90% valem para leituras em lote nesse cenário específico. Não é uma economia geral do uso do Claude Code.

## Lições do autor

- **Regras advisory não bastam.** A primeira versão colocava regras de roteamento no `CLAUDE.md` e dependia de o Claude decidir segui-las. Hooks garantem o comportamento.
- **Não precisa de plataforma própria.** A solução dispensou uma equipe de plataforma ou uma nova assinatura.
- **O `code-write` exige um arquivo de referência.** Sem ele, o modelo gera código sem relação com o padrão do projeto.
- **Existe um tamanho mínimo.** Abaixo de certo tamanho, a latência da delegação custa mais do que economiza.
- **Modos são reutilizáveis e combináveis.** Trocar modelo ou prompt não exige mexer no plugin. O autor cita ideias como doc-writer, reviewer e tradutor.
- **Roteamento vira configuração.** Na visão do autor, é um problema de configuração e não de engenharia de sistemas.

## Limitações

- **Edição não se delega.** Os resumos do trabalhador não trazem números de linha confiáveis, então o Claude ainda lê a seção exata antes de editar.
- **Raciocínio não se delega.** O modelo trabalhador achou padrões superficiais, mas não percebeu um bug sutil de thread-safety que o Claude identificou rápido com o contexto certo. Depuração, decisões de arquitetura e código crítico de segurança ficam fora do roteamento.
- **Latência.** Cada delegação é uma ida e volta de rede (Claude Code, backend do Portal, modelo, volta), tipicamente de 10 a 30 segundos. O Portal limita cada chamada a 30 segundos, então gerações grandes precisam ser divididas.
- **Dependência do Portal.** O plugin funciona em instâncias do Portal com o plugin AiKA habilitado.

## Ideia para levar

O padrão se resume a três perguntas: *quando delegar* (hook), *como chamar* (script) e *como o trabalhador responde* (modo). Dá para reproduzir a mesma separação sem o Portal, por exemplo com subagents em modelo barato, como mostra a seção 2 de [Otimização de tokens e roteamento de modelos](otimizacao-tokens-roteamento.md).
