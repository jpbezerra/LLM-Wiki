# A CAMADA DE CRITÉRIO: JULGAMENTO HUMANO PARA AGENTES

Estudo do artigo **"The criterion layer: bringing human judgment to AI agents"** ("A camada de critério: como levar o julgamento humano à IA"), de Rafael Vieira Rodrigues Silva, de 14 de novembro de 2026, publicado no [Zenodo](https://zenodo.org/records/24248512) (DOI `10.5281/zenodo.24248512`, CC BY 4.0, em inglês e português). Também inclui o repositório [criterio-creator](https://github.com/rafavieiraxd/criterio-creator), que traz o código da proposta.

!!! note "Por que está aqui"
    Li este artigo como apoio à palestra sobre [dreaming e memória de agentes](dreaming-memoria-agentes.md). A memória e as skills dizem ao agente o que ele sabe e como fazer. O critério tenta cobrir o que falta: **como decidir quando a instrução não basta**.

## Tese

As skills mostraram que dá para o agente parar de improvisar o procedimento e passar a carregar o jeito certo de fazer o trabalho. O critério seria o passo seguinte: levar ao orquestrador, a cada agente e a cada skill **o julgamento de quem responde pelo resultado**, que uma skill não carrega.

A proposta é uma **camada de critério**: arquivos **declarados, versionados e verificáveis**, um por elemento da arquitetura.

> O arquivo do agente diz o que fazer. O critério diz como decidir.
> — README do criterio-creator

## O cenário: cada peça responde a uma pergunta

| Elemento | Pergunta que responde |
| --- | --- |
| Prompt do agente | Quem o agente é e o que faz |
| Tools e MCP | O que ele alcança e em que pode agir |
| Skill | Como executar um tipo de tarefa |
| RAG e bases de conhecimento | O que ele precisa saber |
| Orquestrador | Quem faz o quê, e em que ordem |

Nenhuma dessas peças responde à pergunta que um profissional experiente responde o tempo todo: **o que fazer quando objetivos colidem, quando a regra não cobre o caso ou quando a exceção é a decisão certa**.

O campo já percebeu essa lacuna. Depois de *prompt engineering* e *context engineering*, autores como Nate Jones e Paweł Huryn passaram a falar em **intent engineering** (engenharia de intenção), e um artigo do arXiv a coloca como uma camada acima do contexto. O diagnóstico é compartilhado. Segundo o autor, o que falta é um **componente operável** que ligue esse julgamento a cada elemento da pilha.

## Os cinco problemas

Sem um critério declarado, o agente preenche as lacunas com padrões genéricos, e isso gera cinco falhas recorrentes:

1. **Sucesso no objetivo errado.** O agente otimiza o que é mensurável, não o que importa. O caso mais citado é o da Klarna, descrito por Nate Jones como uma IA que acertou na coisa errada.
2. **Conflito resolvido no chute.** Quando prazo e qualidade, ou custo e relacionamento, colidem, o modelo decide sozinho o que sacrificar.
3. **Intenção perdida na delegação.** O orquestrador resume a tarefa ao repassá-la, e o subagente recebe o *quê* sem o *porquê*.
4. **Autonomia sem fronteira.** O agente não sabe o que pode decidir sozinho e o que deve levar a um humano. O resultado é cautela demais ou iniciativa demais.
5. **Decisões sem rastro.** Quando alguém pergunta por que o agente decidiu aquilo, não há critério contra o qual conferir.

**Causa comum:** o conhecimento que resolveria esses casos é **tácito**, está na cabeça do especialista e nunca foi escrito. Michael Polanyi descreveu isso em 1966: as pessoas sabem mais do que conseguem dizer.

## Onde o critério age, e por que é necessário

O critério age **no ponto em que a instrução termina e a decisão começa**. Regras cobrem o caso esperado, e o critério cobre o caso que ninguém esperava.

Três motivos para ele ser necessário:

- **Escala.** Um especialista corrige um estagiário na hora. Um agente repete a mesma decisão ruim milhares de vezes antes que alguém perceba.
- **Autonomia.** Quanto mais longa e autônoma a tarefa, mais decisões o agente toma sem supervisão, e mais importa com base em quê ele decide.
- **Governança.** Empresas precisam explicar decisões automatizadas, e só dá para auditar contra um critério que foi declarado.

!!! tip "Onde o ganho é maior"
    Em **sistemas multiagente**, **tarefas longas** e **ambientes regulados ou auditados**. Para um agente sozinho numa tarefa simples, um bom prompt já cobre boa parte.

## O critério

Um **critério** é a declaração estruturada de **como um especialista quer que o trabalho seja decidido**. Em português, "ter critério" é decidir com discernimento, e é isso que o componente dá ao agente.

O coração da proposta são os **casos de julgamento**: o modelo generaliza melhor a partir de **decisões concretas com seus motivos** do que de regras abstratas.

### Um arquivo por elemento

O critério é um arquivo próprio, **versionado e com dono**. Cada elemento do sistema pode ter o seu, com o nome do original mais o sufixo de critério: `orquestrador_criterio.md`, `agentX_criterio.md`, `skill_criterio.md`. O arquivo fica ao lado do original e **registra de qual versão dele foi derivado**.

A **camada de critério** é o conjunto desses arquivos, todos no mesmo formato, e não um arquivo único.

### Os campos

| Campo | O que declara |
| --- | --- |
| Objetivo e motivação | O que alcançar e por que importa |
| Critérios de sucesso | Evidência observável de que funcionou |
| Não-objetivos | O que parece fazer parte do trabalho, mas não faz |
| Prioridades | O que vence quando objetivos colidem, em ordem |
| Restrições | Limites que valem sempre |
| Heurísticas e casos de julgamento | Decisões reais do especialista, cada uma com situação, decisão e motivo |
| Autonomia | O que o agente decide sozinho, o que pergunta antes e o que nunca faz |
| Verificação | Como o resultado será conferido |

!!! example "Formato do arquivo (exemplo do repositório)"
    ```yaml
    ---
    id: "atendimento-de-reclamacoes"
    version: "0.1.0"
    descricao_curta: "Responde reclamações de clientes."
    origem:
      arquivo: "SKILL.md"
      tipo: "skill"
      sha256: "..."
    objetivo: "Encerrar a reclamação no primeiro contato"
    motivacao: "Cliente bem atendido renova mais"
    prioridades:
      - "resolver"
      - "preservar a relação"
      - "reduzir custo"
    julgamento:
      heuristicas:
        - "Cliente irritado quer ser ouvido antes de receber solução"
      casos:
        - situacao: "Reembolso pedido 2 dias fora do prazo"
          decisao: "Conceder"
          porque: "Perder o cliente custa mais que a exceção"
    autonomia:
      pode_decidir: ["reenvio"]
      deve_perguntar: ["reembolso integral"]
      nunca: ["prometer prazo sem consulta"]
    ---
    ```

    Note o campo `origem.sha256`: é o que amarra o critério à versão exata do arquivo original.

### O conhecimento humano como fonte

Toda arquitetura agêntica tem fontes: o prompt é a fonte de instrução, tools e MCP são a de acesso, o RAG é a de conhecimento registrado e a skill é a de procedimento. Todas vêm de algo **que já estava escrito**.

O critério acrescenta uma fonte que a arquitetura não tinha: **a visão de quem decide**. O que entra por ele não é documento nem dado, é o julgamento do especialista, extraído por entrevista e declarado num arquivo. Isso amplia a arquitetura de três formas:

- **Decide além da instrução.** Quando a regra acaba, o elemento tem de onde tirar a decisão.
- **Carrega o porquê.** Cada caso traz o motivo da decisão, e é o motivo que o modelo generaliza para situações novas.
- **Mantém o humano como autor.** O especialista deixa de ser só revisor do que a IA produz e vira a fonte do que ela decide.

## Como o critério age em cada nível

| Elemento | O que o critério dele decide |
| --- | --- |
| Orquestrador | O que viaja junto com cada delegação: quais critérios valem para a tarefa e o que repassar |
| Agentes | Resolver conflitos pela ordem de prioridades e saber quando escalar |
| Skills | Tratar as exceções daquele procedimento pelos casos que o especialista já decidiu |

Ao final, o resultado de cada elemento é conferido contra o **seu próprio** critério. O artigo ilustra com uma arquitetura de um orquestrador, três agentes e cinco skills, cada nó com seu arquivo.

### Quando critérios de níveis diferentes se contradizem

Como cada elemento tem seu critério, dois níveis podem se contradizer. A regra tem três partes:

1. **Julgamento: vale o nível mais baixo.** Em prioridades, heurísticas, casos e critérios de sucesso, vale o critério do nível responsável pela atividade fim, porque quem está mais perto do trabalho o conhece melhor.
2. **Limites: vale o mais restritivo.** Em restrições e autonomia, vale o mais restritivo, venha de que nível vier. Um nível de baixo pode **apertar** um limite, nunca **afrouxá-lo**.
3. **Registro.** Toda contradição entre níveis é apontada para um humano resolver. Resolver em silêncio esconderia um problema de desenho.

!!! example "Exemplo"
    O orquestrador prioriza **custo**, e a skill de atendimento prioriza **resolver o problema do cliente**. Dentro daquela atividade, **vale a skill** (julgamento do nível mais baixo).

    Mas se o orquestrador exige **aprovação humana para reembolsos acima de R$ 500**, nenhuma skill pode dispensar essa aprovação (limite mais restritivo).

### Três caminhos de conexão técnica

1. O **arquivo de critério ao lado** do elemento a que pertence.
2. Um **servidor MCP** que expõe os critérios a qualquer cliente compatível.
3. Uma **camada no orquestrador** que injeta o critério de cada elemento antes da execução e verifica depois.

!!! warning "Só o terceiro garante"
    Os dois primeiros dependem de o modelo decidir consultar o critério. Só a injeção pelo orquestrador garante a aplicação. É a mesma lição de "regras advisory não bastam" do [caso Portal/Spotify](portal-spotify-shunt.md), e da resposta de Lamis sobre codificar no harness o que deve ser determinístico.

## A ordem das decisões

Com o critério carregado, o elemento não decide tudo de uma vez. Ele passa por **cinco perguntas, sempre na mesma ordem**, e a ordem importa:

1. **Limites.** Primeiro verifica restrições e proibições. Vale a mais restritiva, venha de onde vier, e se alguma se aplica, **a ação não acontece**.
2. **Autonomia.** Depois verifica se a decisão está entre as que pode tomar sozinho. Se não, **leva ao humano antes de agir**.
3. **Prioridades.** Só então resolve conflitos entre objetivos, na ordem declarada no critério do nível mais baixo.
4. **Casos e heurísticas.** Para o que as prioridades não resolvem, raciocina a partir de como o especialista decidiu situações parecidas, e por quê.
5. **Conferência.** Antes de entregar, confere o resultado contra os critérios de sucesso e os não-objetivos.

O artigo resume isso como "5 perguntas, 3 saídas": **bloquear** (limite), **escalar** (autonomia) ou **entregar** (depois da conferência).

!!! tip "Por que limites vêm antes de julgamento"
    Bom julgamento **não autoriza cruzar um limite**. Se a ordem fosse invertida, um caso convincente poderia justificar justamente a exceção que a empresa proibiu.

    E o julgamento vem do nível mais baixo porque é ele que responde pela atividade fim. Qualquer contradição entre níveis, em qualquer etapa, é registrada para um humano resolver.

## Por que não é o prompt nem a skill

O prompt e a skill dizem **o que fazer** e **como fazer**. O critério diz **como decidir**.

| | Prompt do agente | Skill | Critério |
| --- | --- | --- | --- |
| Pergunta | Quem sou e o que faço | Como executo esta tarefa | Como decido quando a instrução não basta |
| Conteúdo | Papel, tom e instruções | Passos, formatos e ferramentas | Prioridades, limites e casos de julgamento |
| Quem escreve | Quem constrói o agente | Quem domina o procedimento | Quem responde pelo resultado no negócio |
| Alcance | Um agente | Uma tarefa | Um arquivo por elemento |
| Como se verifica | Teste de comportamento | Resultado da tarefa | Placar contra decisões reais do especialista |

Três diferenças práticas:

- **Separação de responsabilidades.** O especialista do negócio mantém o critério sem mexer no prompt nem na skill. Mudar uma prioridade da empresa não exige reescrever o agente.
- **Cobertura.** Um prompt pertence a um agente, e a camada de critério cobre o sistema inteiro, no mesmo formato.
- **Verificação.** Um prompt é uma instrução. O critério também é **régua**: o mesmo arquivo que guia a execução serve para conferir o resultado.

## A entrevista guiada: Critério Creator

O critério nasce de uma **entrevista conduzida pela própria IA**, a partir do arquivo que a empresa já tem. A ferramenta se chama **Critério Creator**:

1. **Upload.** A pessoa envia o arquivo do orquestrador, do agente ou da skill.
2. **Mapa de lacunas.** A IA lê o arquivo e classifica cada campo do critério: já está no arquivo, só sugerido ou faltando.
3. **Entrevista.** A IA faz **uma pergunta por vez, só sobre as lacunas**, e a ficha vai se preenchendo enquanto a pessoa acompanha.
4. **Conflitos.** Quando uma resposta contradiz o arquivo original, a contradição é registrada para a pessoa resolver.
5. **Geração.** Sai o arquivo de critério, ligado ao original por uma linha de referência e com a versão de origem registrada.

!!! tip "Pede histórias, não princípios"
    A entrevista não pede princípios, pede **casos**. As pessoas recitam regras com facilidade, mas o julgamento real só aparece em situações concretas: a vez em que a regra dizia uma coisa e o especialista fez outra, o erro típico de iniciante, dois casos parecidos com decisões diferentes.

A entrevista é feita **por elemento**: entra um arquivo, sai um critério. Como o arquivo gerado aponta para o original, o orquestrador sabe qual critério vai junto com cada delegação.

!!! note "Detalhe do repositório"
    O arquivo final é **montado pelo código** a partir da ficha, não pelo modelo: nada entra nele que não esteja na ficha. É mais um exemplo de lógica determinística envolvendo o trabalho do modelo.

## Como o ganho é medido

Parte dos casos coletados fica **reservada**, fora do critério (*held-out*, como num conjunto de teste em aprendizado de máquina). Depois, só a situação é apresentada ao agente, e a decisão dele é comparada com a do especialista.

### Dois tipos de número

O painel do Critério Creator separa números que dizem **quanto do julgamento está declarado** de um único número que mede **desempenho**:

| Indicador | O que diz | De onde vem |
| --- | --- | --- |
| Cobertura | Quanto do critério está confirmado (o repositório fala em 11 campos), e o ganho sobre o que o arquivo original já dizia | A ficha |
| Onde o critério age | A cobertura em três etapas: **análise** (objetivo, motivação, não-objetivos), **resposta** (prioridades, heurísticas, casos) e **entrega** (restrições, autonomia, critérios de sucesso) | A ficha |
| Prontidão | Nota de 0 a 100: se o critério tem o mínimo para ser usado e o que falta (o validador exige, entre outros, pelo menos 5 casos) | A ficha |
| **Aderência ao especialista** | Em quantos casos o elemento decide como o especialista, sem e com o critério | **Uma medição** |

Só a aderência mede desempenho, e os outros números dizem apenas quanto foi declarado.

### O protocolo da aderência

1. O elemento decide cada situação reservada **só com o arquivo original**.
2. Decide as mesmas situações **com o original e o critério**.
3. Um **juiz** compara cada decisão com a do especialista, **sem saber** qual resposta usou o critério.

Cada resposta vale **1** se bate com o especialista, **0,5** se é parcial e **0** se é diferente. A aderência é a média, e o ganho é a diferença entre as duas rodadas:

$$
\text{aderência} = \frac{1}{n}\sum_{i=1}^{n} s_i, \qquad s_i \in \{0;\ 0{,}5;\ 1\}
$$

$$
\text{ganho} = \text{aderência}_{\text{com critério}} - \text{aderência}_{\text{sem critério}}
$$

!!! warning "Limites da medição (declarados pelo autor)"
    - No Critério Creator, **o mesmo modelo decide e julga**.
    - A amostra é pequena: **um terço** dos casos coletados.
    - O teste cobre só a decisão, não o texto nem o tempo de resposta.

    O resultado **indica direção**. A prova definitiva seria rodar os casos reservados no elemento real, com suas próprias ferramentas e contexto.

## O que muda para a IA

O critério **troca inferência por declaração**. O autor pediu ao modelo com que prototipou a solução (o Claude) que descrevesse o efeito do próprio ponto de vista, e a resposta apontou quatro mudanças:

- **Conflitos.** Sem critério, o modelo adivinha o que sacrificar. Com ele, segue a ordem declarada de prioridades.
- **Escopo.** Os não-objetivos evitam que ele entregue demais ou resolva o problema errado.
- **Autonomia.** Ele sabe quando decidir sozinho e quando escalar.
- **Julgamento.** Os casos decididos pelo especialista funcionam como exemplos, que o modelo generaliza melhor do que regras.

E apontou os limites, que fazem parte da proposta: o critério **não deixa a IA mais inteligente**, só entrega a ela julgamento humano explícito. E **um critério mal escrito faz o agente errar com mais confiança**. Por isso a qualidade da entrevista e o teste com casos reservados são partes obrigatórias do método.

## O resultado em uso

O critério foi aplicado a uma arquitetura **que já estava em operação**: o orquestrador, os agentes e a skill receberam cada um o seu arquivo de critério. Segundo o autor:

- os elementos melhoraram com o critério;
- o ganho apareceu **na entrega**, onde importa;
- o critério **continua em uso**, não foi um experimento pontual.

A síntese do autor: a skill ensinou o agente a fazer o trabalho, e o critério o ensina a decidir.

!!! warning "Leitura crítica"
    O artigo não traz números desse caso real: nem a aderência medida, nem o domínio, nem o tamanho da arquitetura. A evidência é qualitativa e vem do próprio autor. O repositório também avisa que os testes do app e da medição usam **respostas simuladas**, que o servidor escolhe o critério aplicável por **sobreposição de palavras** e que a regra de contradição entre níveis **está documentada, mas o servidor ainda não a aplica** (versão 0.1).

## O que já existe, limites e próximos passos

A proposta não inaugura o tema, ela ocupa um recorte específico:

| Trabalho relacionado | Diferença do critério |
| --- | --- |
| **Intent engineering** (Nate Jones, Paweł Huryn, arXiv) | Define a disciplina, mas não tem um componente operável ligado a cada elemento |
| **IntentSpec** (Pathmode) | Estrutura a intenção do que deve ser *construído*, com foco em agentes de código. O critério trata de agentes *em operação* |
| **Captura de conhecimento tácito** (ex.: proposta Tacit Fragments) | Transforma conhecimento não escrito em contexto. O critério se concentra em julgamento e decisão, verificados por casos |

**Três limites declarados:**

1. O resultado vem de **um caso só**, e o teste ainda precisa ser repetido em outros agentes, skills e domínios.
2. A qualidade depende do especialista entrevistado: **critério raso, agente raso**.
3. O critério e o arquivo original podem **se distanciar com o tempo**. Por isso o critério registra a versão de origem.

**Próximos passos:** estender o uso a outros elementos e domínios, medir com e sem critério de forma sistemática e publicar a especificação do formato. A medição deve cobrir retrabalho, violações de restrição, escaladas corretas e o placar dos casos reservados.

## O repositório

O [criterio-creator](https://github.com/rafavieiraxd/criterio-creator) (versão 0.1) traz:

| Pasta | O que é |
| --- | --- |
| `index.html` | O app web **Critério Creator**: um arquivo só, sem build. Lê o arquivo original, entrevista o especialista, gera o critério e mede o ganho no painel. Funciona com a API da Anthropic, com provedores compatíveis com OpenAI (OpenRouter, Ollama local) ou como artefato dentro do Claude, sem chave |
| `skill/criterio-creator/` | A mesma entrevista como skill, com um validador (`validate_criterio.py`) |
| `server/` | **Critério Server**, um servidor MCP que entrega os arquivos de critério a orquestradores e agentes |
| `examples/` | Um exemplo completo: arquivo original, critério gerado e casos reservados |
| `docs/MANUAL.md` | Manual de uso |

!!! note "Licenças"
    O artigo no Zenodo está sob **CC BY 4.0**. O código do repositório está sob **PolyForm Noncommercial 1.0.0**: uso livre para fins não comerciais, e uso comercial só com autorização por escrito do autor.

## Ideia para levar

- Prompt, tools, skill e RAG dão instrução, acesso, procedimento e conhecimento. Falta o **julgamento**, e o critério tenta declará-lo num arquivo por elemento.
- A ordem importa: **limites → autonomia → prioridades → casos → conferência**. Limites vêm antes do julgamento para que nenhum bom argumento justifique uma exceção proibida.
- Nas contradições entre níveis, **o julgamento desce** (vale o mais próximo do trabalho) e **o limite sobe** (vale o mais restritivo). Os conflitos vão para um humano.
- Casos concretos com o porquê generalizam melhor que regras, e casos reservados permitem **medir** se o critério ajudou.
- Ponto fraco atual: a evidência ainda é de um caso só, sem números publicados.

## Fontes

- Artigo: [The criterion layer: bringing human judgment to AI agents (Zenodo)](https://zenodo.org/records/24248512).
- Código: [rafavieiraxd/criterio-creator (GitHub)](https://github.com/rafavieiraxd/criterio-creator).
- Referências citadas no artigo: [Klarna (Nate Jones)](https://natesnewsletter.substack.com/p/klarna-saved-60-million-and-broke), [Intent engineering framework (Paweł Huryn)](https://www.productcompass.pm/p/intent-engineering-framework-for-ai-agents), [arXiv 2603.09619](https://arxiv.org/pdf/2603.09619), [IntentSpec (Pathmode)](https://github.com/pathmodeio/intentspec) e [Tacit Fragments (Preprints)](https://www.preprints.org/manuscript/202608.0927).
