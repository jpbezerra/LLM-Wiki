# TRAVAS PARA PIPELINES DE ML (HUMANOS E AGENTES)

Como impedir os erros clássicos de um projeto de machine learning, seja quem constrói uma pessoa ou um agente de IA. O ponto de partida é o artigo **"Model Specializer: An Agentic System to Democratize LLM Fine-Tuning"** ([arXiv 2612.25603](https://arxiv.org/abs/2612.25603)), do Google, de dezembro de 2026, com o [post no blog do Google Research](https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/).

!!! note "O que vem do artigo e o que é inferência"
    O artigo testou as travas só com **agentes e usuários simulados**. Que elas também ajudam uma equipe humana é inferência minha, apoiada em prática comum de ML.

## Tese

Os erros são os mesmos para todo mundo: vazamento entre treino e teste, métrica que engana e falta de baseline. Pedir cuidado no prompt ou no README não basta. A trava que funciona é a que **bloqueia a próxima etapa** enquanto a anterior não deixou uma prova em disco.

O agente acrescenta três riscos próprios: inventar números, pular etapas em silêncio e racionalizar resultado ruim. Para esses, a trava é outra: alguém independente conferindo o que foi dito contra o que foi executado.

## As travas gerais

### 1. Dividir por grupo, não por linha

Se o mesmo paciente, documento ou cliente aparece em várias linhas, a divisão aleatória coloca pedaços dele no treino e no teste. O modelo parece bom porque já viu aquele caso.

No artigo, o MedFact tem 14.274 linhas, mas só 4.271 afirmações distintas. A divisão precisa ser feita pela afirmação.

```python
from sklearn.model_selection import GroupShuffleSplit

df = df.drop_duplicates()

gss = GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)
treino_idx, teste_idx = next(gss.split(df, groups=df["paciente_id"]))
treino, teste = df.iloc[treino_idx], df.iloc[teste_idx]

# a trava: o pipeline para aqui se houver vazamento
comuns = set(treino["paciente_id"]) & set(teste["paciente_id"])
if comuns:
    raise ValueError(f"{len(comuns)} grupos aparecem no treino e no teste")
```

As outras estratégias de divisão (estratificada, temporal, K-Fold) estão em [Aprendizagem de Máquina](../../faculdade/periodo-5/aprendizagem-de-maquina-e-ciencia-de-dados/preparacao-dos-dados.md#divisao-dos-dados).

### 2. Escolher a métrica depois de olhar as classes

Com classes desbalanceadas, a acurácia premia quem chuta a classe majoritária.

!!! example "A armadilha dos 99,8%"
    No Civil Comments, a categoria "ameaça" aparece em menos de 0,2% dos comentários. Um modelo que responde sempre "não é ameaça" passa de 99,8% de acurácia sem detectar nada.

O **macro-F1** calcula o F1 de cada uma das $K$ classes e tira a média simples, então a classe rara pesa tanto quanto a comum:

$$
\text{macro-F1} = \frac{1}{K}\sum_{k=1}^{K} F1_k
$$

### 3. Medir o baseline antes de treinar

Sem a nota do modelo original, no mesmo teste e com a mesma métrica, não dá para saber se o ajuste ajudou. O sistema do artigo não libera o treino antes de a divisão e o baseline estarem salvos.

### 4. Guardar o teste para o fim

A escolha entre versões do modelo se faz na **validação**. O teste serve para uma medição final.

!!! warning "O próprio artigo escorrega aqui"
    Ele compara o modelo ajustado com o original no teste e fica com o melhor dos dois. Ganhos negativos viram zero. Na minha leitura, isso deixa a média otimista, porque o teste passa a participar da escolha.

## As travas específicas de agentes

O sistema usa quatro agentes: um conversa com o usuário e controla as etapas, um roda o código, um recomenda a estratégia e um **Auditor** confere as respostas.

| Risco do agente | Trava |
| --- | --- |
| Pular etapas | Máquina de estados: a transição falha se o artefato exigido não existe |
| Inventar números | Auditor compara cada número da resposta com os logs de execução |
| Culpar causas externas pelo resultado ruim | Mostrar sempre baseline, resultado e diferença, sem depender do texto do agente |
| Ceder a um pedido errado do usuário | Pré-condição em código, que vale mesmo se o agente for convencido |

### O que cada trava resolveu

Foram 150 execuções com usuários simulados, metade com o Auditor ligado. A tabela mostra a taxa de falha:

| Usuário simulado | Sem Auditor | Com Auditor |
| --- | --- | --- |
| Novato, aceita tudo | 24% | 4% |
| Especialista cético, questiona tudo | 16% | 8% |
| Especialista confuso, pede coisas erradas | 4% | 4% |
| **Total** | **14,7%** | **5,3%** |

O usuário confuso pedia para treinar no teste ou apagar classes. O Auditor não mudou a taxa de falha dele, porque o restante do sistema já recusava esses pedidos. O maior ganho do Auditor foi com o novato, que não percebe quando o agente esquece o baseline.

!!! tip "Duas travas, dois problemas"
    A trava de etapa verifica se o passo **aconteceu**. O Auditor verifica se o **relato** bate com o que aconteceu. Uma não substitui a outra.

### O agente que inventa desculpas

No Cochrane (simplificação de textos médicos), em 5 de 10 execuções o agente atribuiu a falta de melhora a causas externas, como timeouts da API ou variação do avaliador, em vez de dizer que o novo prompt não ajudou. O autorrelato de um agente não serve como avaliação.

## Checklist

**Vale para qualquer pipeline**

- Duplicatas removidas antes da divisão.
- Coluna de grupo identificada, e nenhum grupo em dois conjuntos (verificado por código).
- Distribuição das classes olhada antes de escolher a métrica.
- Baseline salvo, com o mesmo teste e a mesma métrica.
- Escolha de modelo feita na validação.
- Quedas de desempenho relatadas como quedas.

**Só quando há um agente no meio**

- Etapas bloqueadas por código, não por instrução no prompt.
- Todo número da resposta rastreável até um log.
- Revisão feita por um agente separado de quem executou.
- Aprovação humana antes de gastar com treino.

## Quanto confiar no artigo

- **Resultados positivos:** o desempenho melhorou em 76% das 50 execuções principais, com ganho médio de 11,7 pontos em modelos abertos e 7,5 em modelos via API (com o piso zero).
- **Os hiperparâmetros não são o diferencial:** a média foi 0,488, contra 0,498 do especialista humano e 0,498 de um LLM que só leu a descrição dos dados.
- **A média esconde um caso ruim:** no TrialGPT, a configuração escolhida ficou em 0,185, abaixo do modelo sem ajuste (0,328).
- **Tudo da mesma família:** o sistema, os usuários simulados e os avaliadores usam o Gemini 3.5 Flash.
- **É protótipo de pesquisa**, sem teste com usuários reais.

## Ligações com outras páginas

- [Portal by Spotify](portal-spotify-shunt.md) chega à mesma lição por outro caminho: regra no `CLAUDE.md` não bastou, e foi preciso um hook.
- [Autoresearch](../llm-do-zero/autoresearch.md) protege o árbitro: o agente não pode editar o código de avaliação.
- [Fine-tuning agêntico da Meta](fine-tuning-agentico-meta.md) usa um juiz cego e testes de regressão antes de aceitar uma mudança.
- [Camada de critério](camada-de-criterio.md) trata do que a trava não cobre: como decidir quando a regra não basta.

## Fontes

- Artigo: Gao et al., [Model Specializer (arXiv 2612.25603)](https://arxiv.org/abs/2612.25603), versão 2, de 17 de dezembro de 2026.
- Post: [Beyond the bottleneck (Google Research)](https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/).
- Datasets citados: [MedFact (Jin et al., 2026)](https://doi.org/10.48550/arXiv.2603.05308), [Civil Comments (Borkan et al., 2019)](https://doi.org/10.1145/3308560.3317593), [Cochrane (Devaraj et al., 2021)](https://doi.org/10.18653/v1/2021.naacl-main.395) e [TrialGPT (Jin et al., 2024)](https://doi.org/10.1038/s41467-024-53081-z).
