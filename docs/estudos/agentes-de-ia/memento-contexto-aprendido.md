# MEMENTO: LLMS QUE GERENCIAM O PRÓPRIO CONTEXTO

Estudo do artigo **"Memento: teaching LLMs to manage their own context"**, da Microsoft Research ([link](https://www.microsoft.com/en-us/research/articles/memento-teaching-llms-to-manage-their-own-context/)). Enquanto [harnesses e a API](cookbook-ferramentas-contexto.md) gerenciam o contexto **por fora** do modelo, o Memento treina o próprio modelo para decidir o que lembrar e o que esquecer **durante o raciocínio**.

## Problema

Modelos de raciocínio resolvem problemas difíceis gerando muita cadeia de pensamento. Em tarefas complexas, uma única chamada pode produzir centenas de milhares de tokens, e todos ficam no **cache KV** com o mesmo custo de atenção, mesmo quando já não servem.

Hoje o remédio é externo: sumarizadores separados, reinício de chamadas com contexto condensado ou lógica de orquestração. Os autores defendem que decidir o que lembrar e o que esquecer deveria ser uma **habilidade aprendida** pelo modelo no treinamento.

## Método

1. **Blocos.** O modelo segmenta o raciocínio em blocos semanticamente coerentes.
2. **Memento.** Ao fechar um bloco, ele gera um *memento*: uma versão curta e densa, com conclusões, valores intermediários, fórmulas e decisões estratégicas. É o registro mínimo para o raciocínio continuar.
3. **Descarte.** Gerado o memento, o bloco deixa de ser visível para a atenção e suas entradas no cache KV são removidas. O modelo passa a ver só os mementos anteriores e o bloco atual.

O uso de memória cresce durante cada bloco e cai de uma vez quando ele é descartado, num padrão de **dente de serra**. O pico fica numa fração do que um raciocínio linear exigiria.

Tudo acontece em **uma única chamada**: sem reinícios, sem sumarizador externo, sem orquestração. O modelo segmenta, comprime e mascara o próprio raciocínio. O método foi aplicado a cinco modelos: Qwen2.5-7B, Qwen3 8B e 32B, Phi-4 Reasoning (14B) e OLMo3-7B-Think.

!!! note "Compressão de estado, não resumo"
    A instrução dada ao compressor é fazer **compressão de estado**, e não um resumo comum: o memento precisa conter o que o raciocínio futuro vai usar.

## Dados: OpenMementos

Os autores partiram de traços do OpenThoughts gerados pelo QwQ-32B e montaram um pipeline de anotação:

1. Dividir o traço em unidades atômicas (frases, blocos de código, equações).
2. Um LLM dá nota de 0 a 3 a cada fronteira entre frases, pela qualidade do ponto de corte.
3. Um algoritmo de **programação dinâmica** escolhe os cortes, equilibrando qualidade das fronteiras e blocos de tamanho parecido. Pedir isso direto a um LLM não funcionou bem.
4. Um LLM compressor escreve o memento de cada bloco.
5. Um LLM juiz avalia cada memento em seis critérios e dá feedback para nova tentativa.

Uma passagem única aprovava cerca de 28% dos mementos. Com duas rodadas de feedback, a aprovação chegou a 92%. O conjunto final tem **228 mil traços** (54% matemática, 19% código, 27% ciência) e compressão média de cerca de **6x**: de uns 11 mil tokens de raciocínio para menos de 2 mil de mementos.

## Treinamento em dois estágios

Bloquear a atenção desde o início não funcionou: o modelo precisava aprender formato, compressão e dependência dos mementos ao mesmo tempo. A solução foi um currículo.

| Estágio | Atenção | O que o modelo aprende |
|---|---|---|
| 1 | Causal normal | O formato: onde terminar blocos e como escrever mementos |
| 2 | O bloco é mascarado depois do memento | A empacotar nos mementos tudo o que o raciocínio futuro precisa |

Modelos que já raciocinam bem (Qwen3, OLMo3, Phi-4) usam os dois estágios. Modelos base sem raciocínio, como o Qwen2.5-7B, precisam antes de um SFT de raciocínio padrão. Bastaram cerca de 30 mil exemplos dos 228 mil.

## Resultados

- **Memória:** pico do cache KV reduzido de 2x a 3x.
- **Throughput:** numa B200 com 240 requisições simultâneas, cerca de 1,75x mais tokens por segundo que o vLLM padrão.
- **Precisão:** pequena queda em relação ao baseline, que diminui com o tamanho do modelo e se fecha com RL. Parte da queda vem do SFT sobre traços de outro modelo (QwQ-32B), não da compressão. Contra esse controle, o efeito extra da compressão é pequeno.
- **Capacidade preservada:** no AIME 2024/25/26, a sobreposição de problemas resolvidos entre o modelo base e o Memento foi de 96,4% em média. A perda está mais na **consistência entre tentativas** que na capacidade. Com votação majoritária em k=3, o Memento alcançou o baseline.
- **RL:** o ajuste com CISPO no Qwen3-8B recuperou pontuações em AIME'26 e GPQA-Diamond, em alguns casos acima do baseline, mantendo boa parte da economia de memória.
- **Escala:** o Qwen3-32B teve lacuna menor que o 8B com os mesmos dados.

### O canal implícito

Um achado curioso: mesmo com o bloco mascarado, **informação vaza pelas representações KV** dos mementos. Reiniciar o cache a cada memento, sem que os mementos vejam os blocos, derrubou o AIME'24 de 66,1% para 50,8%. Sondas lineares também recuperaram um código de cinco dígitos injetado num bloco mascarado a partir dos estados KV de mementos posteriores.

Esse vazamento decai com a distância, concentra-se nas camadas mais profundas e cresce com a capacidade do modelo. Um experimento num transformer pequeno e controlado indicou que ele é consequência arquitetural de conexões residuais, atenção causal e mascaramento.

## Limitações

- **Lacuna de precisão:** ainda há perda de consistência, sobretudo em modelos menores e sem RL.
- **Descompasso de dados:** os traços vêm do QwQ-32B, possivelmente mais fraco que alguns modelos-alvo.
- **RL preliminar:** só testado no Qwen3-8B, com muito espaço para melhorar.
- **Infraestrutura:** o mascaramento de blocos exige um fork do vLLM e não é suportado nativamente em frameworks de produção. Reiniciar chamadas é mais simples, mas prejudica a precisão.
- **Canal implícito não compreendido:** os autores não sabem até onde ele pode ser explorado, principalmente com RL.
- **Escopo:** a avaliação cobre matemática, código e ciência. Aplicação em **agentes** é apontada como próximo passo, não como algo testado.
- **Pipeline caro:** a geração dos dados depende de várias chamadas a LLMs avançados.

## Ligações com outras páginas

- [Engenharia de contexto para agentes](engenharia-de-contexto-anthropic.md): o Memento é a "compactação" feita pelo modelo, dentro do raciocínio, e não pelo harness.
- [Cookbook de ferramentas de contexto](cookbook-ferramentas-contexto.md): compaction e clearing externos, para comparar com a abordagem aprendida.
- [Transformer e GPT (nanoGPT)](../llm-do-zero/transformer-gpt-nanogpt.md): base de atenção causal e cache KV, útil para entender o mascaramento.
