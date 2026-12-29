# ESTUDOS DE CASO: NUBANK, REVOLUT E VISA

Comparação das **escolhas** de cada empresa. Os conceitos estão em [Conceito e arquitetura](arquitetura.md).

!!! warning "Não compare os ganhos entre si"
    Cada empresa mede uma coisa diferente (pontos de AUC, variação relativa de PR-AUC, métrica própria), nos seus dados e contra o seu modelo anterior. Um "+130%" e um "+3,4 pontos" não estão na mesma régua.

## Lado a lado

| | Nubank (NuFormer 2.x) | Revolut (PRAGMA) | Visa (TREASURE) |
|---|---|---|---|
| Ano | 2026 | 2026 | 2025 |
| Estilo | decoder | encoder | decoder |
| Tamanho | 134M (produção) a 1,9B | 10M, 100M e 1B | 3 camadas, largura 256 |
| Dados | ~9 trilhões de tokens processados no treino | 26 milhões de usuários, 24 bilhões de eventos | 30 milhões de portadores, ~6 bilhões de transações |
| Unidade | cliente, 24 fontes | cliente, eventos + perfil | cartão |
| Tarefas | 40 alvos com prompt de tarefa | uma base, ajuste de 2 a 4% dos pesos por tarefa | embeddings para outros modelos |
| Dados de tabela | fusão com rede própria | perfil do cliente entra como tokens | atributos fixos entram primeiro na sequência |
| Situação | em produção, segundo a empresa | resultados do artigo são de teste interno | o artigo só traz teste offline |
| Código, pesos e dados abertos | não | não encontrei | não encontrei |

## Nubank: da fusão conjunta ao modelo único

**1.0 (2025).** Decoder de até 330M, com fusão conjunta. A tese era que treinar sequência e tabela juntas supera a fusão tardia. Em recomendação, melhorou o AUC em 1,25% (relativo) sobre um LightGBM, e o modelo em produção reduziu o churn em 4,4%.

**2.x (2026).** Um decoder só para 40 alvos, contexto de 32 mil tokens e arquitetura híbrida. A fusão passou a poder ser treinada à parte, sobre embeddings guardados.

![NuFormer 1.0 com um sistema por tarefa e 2.1 com um decoder compartilhado](imagens/nuformer-1-e-2.webp)

*De um sistema por tarefa (a) para um decoder único, treinado uma vez, com uma fusão pequena por aplicação (b). Fonte: [NuFormer 2.0](https://arxiv.org/abs/2612.30145), Nubank, 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), recortada.*

- Cartão no Brasil: cerca de 3,4 pontos de AUC. É a **soma** de quatro etapas, cada uma contra um modelo diferente.
- Transferência entre países: começar do modelo brasileiro rendeu 3 pontos em empréstimos no México. Só os pesos saíram do país.
- O artigo não mostra efeito em perdas ou aprovação, e não encontrei análise de viés.

## Revolut: três encoders e uma falha bem contada

O PRAGMA tem um encoder para o perfil, um para cada evento e um para o histórico, que junta os dois. Ler evento por evento separadamente evita que campos demais encham o contexto.

![Arquitetura do PRAGMA com os encoders de evento, perfil e histórico](imagens/pragma-arquitetura.webp)

*Cada evento é resumido num único vetor (`EVT`), e o perfil em outro (`USR`). Só esses resumos chegam ao encoder de histórico. Fonte: [PRAGMA](https://arxiv.org/abs/2604.08649), Revolut, 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), recortada.*

- Crédito: PR-AUC 130% maior que o modelo interno anterior, em termos relativos. O ROC-AUC subiu 12,4%. Os valores absolutos não são divulgados.
- Crescer ajuda de forma desigual: de 10M para 1B, o PR-AUC de crédito subiu 35%, mas o de valor do cliente só 3%.
- **Onde falhou:** em lavagem de dinheiro, ficou 47% abaixo do modelo atual ($F_{0,5}$). O modelo antigo olha as ligações entre contas, e o PRAGMA lê cada cliente isolado.

Publicar a falha é o que torna esse artigo mais útil que a média.

## Visa: pequeno, sobre muito dado

O TREASURE separa os atributos fixos do cartão dos que mudam a cada transação, e prevê a próxima transação. Os nomes dos campos não são divulgados.

- O problema técnico interessante é o **vocabulário enorme**: são milhões de lojas. Em vez de calcular a probabilidade de todas, ele compara a certa com uma amostra de erradas, compartilhada no lote. Com amostras independentes, o acerto da loja caiu de 14,2% para 6,0%.
- O artigo cita ganhos de 90% e de 104% para a mesma tarefa de recomendação, em trechos diferentes.
- A métrica de detecção de anomalia é própria e não é explicada.

## Notas curtas: sem artigo técnico

| Empresa | O que se sabe | Dá para conferir? |
|---|---|---|
| **Stripe** | modelo de pagamentos treinado em dezenas de bilhões de transações (2025); diz ter elevado a detecção de teste de cartões em grandes empresas de 59% para 97% | não, só anúncio |
| **Itaú** | anunciou em outubro de 2026 a compra da NeoSpace por cerca de R$ 2,9 bilhões; a startup fala em *Large Data Model*, que analisaria qualquer formato de dado | não, sem detalhe de arquitetura |
| **Inter** | não encontrei modelo próprio publicado; aparece como cliente da Avra, startup com um modelo que mapeia relações entre clientes, transações e dispositivos | não, e o uso no banco não é detalhado |

O caminho da Avra chama atenção porque ataca justamente o ponto em que o PRAGMA falhou: as ligações entre pessoas.

## O que os casos têm em comum

1. **Preservam a grandeza dos números**, com faixas ou com uma saída própria, em vez de tratá-los como texto.
2. **Não descartam o que já existia.** Tabela e perfil continuam entrando.
3. **Crescer ajuda, mas depende da tarefa.** Crédito ganhou muito mais que valor do cliente na Revolut.
4. **Quase nada é reproduzível.** Leia as decisões como referência e os ganhos como propaganda até prova em contrário.

## Fontes

- Braithwaite et al., 2025. [NuFormer 1.0](https://arxiv.org/abs/2507.23267)
- Nubank, 2026. [NuFormer 2.0](https://arxiv.org/abs/2612.30145)
- Ostroukhov et al., 2026. [PRAGMA](https://arxiv.org/abs/2604.08649)
- Yeh et al., 2025. [TREASURE](https://arxiv.org/abs/2511.19693)
- Stripe: [anúncio, 2025](https://stripe.com/newsroom/news/sessions-2025) e [PYMNTS](https://www.pymnts.com/payments-as-a-service/2025/stripe-debuts-expansion-of-money-movement-capabilities/)
- Itaú e NeoSpace: [NeoFeed, 2026](https://neofeed.com.br/negocios/itau-compra-neospace-por-r-29-bilhoes-e-avanca-na-inteligencia-artificial/)
- Avra e Inter: [Business Moment, 2026](https://businessmoment.com.br/avra-capta-us-6-milhoes-seed-ia-credito/)
