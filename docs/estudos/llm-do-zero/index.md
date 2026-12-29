# LLM DO ZERO

Como um modelo de linguagem é construído por dentro, do gradiente de um único número até um pipeline completo de treino (e, no fim, um agente que faz pesquisa de treino sozinho). O fio condutor é uma trilha de sete repositórios públicos de Andrej Karpathy, organizada por Hao Hoang num post do LinkedIn sobre o que separa quem apenas chama uma API de LLM de quem entende como ele é feito. A regra de ordenação do post: **cada parada responde à pergunta que a anterior deixa em aberto**.

As páginas desta seção não apontam para vídeos: elas registram o conhecimento em si, tirado do código dos notebooks, das aulas escritas e dos registros de experimento dos repositórios.

## Mapa da trilha

| # | Página | Pergunta que responde | Peça central |
|---|---|---|---|
| 1 | [Autograd do zero (micrograd)](micrograd-autograd.md) | Como uma rede aprende? | Grafo de computação + regra da cadeia em ~100 linhas |
| 1,5 | [microgpt: um GPT em ~200 linhas](microgpt.md) | O que sobra de um GPT quando se tira toda a engenharia? | Autograd + Transformer + Adam em Python puro |
| 2 | [makemore: de bigramas a WaveNet](makemore.md) | Como ir de um neurônio a uma rede profunda que se treina bem? | Inicialização, BatchNorm, diagnósticos, backprop manual |
| 3 | [Tokenização e BPE (minbpe)](tokenizacao-bpe.md) | O que o modelo realmente lê? | Byte Pair Encoding em nível de byte |
| 4 | [Transformer e GPT (nanoGPT)](transformer-gpt-nanogpt.md) | Como é um modelo e um loop de treino completos? | ~300 linhas de modelo + ~300 de treino, contas de FLOPs e memória |
| 5 | [llm.c: o que o PyTorch esconde](llm-c-kernels.md) | O que o framework faz por você? | Forward e backward à mão em C/CUDA |
| 6 | [nanochat: o pipeline inteiro](nanochat.md) | Quanto custa e como se faz o pipeline completo hoje? | Um único botão (`depth`), Muon, scaling laws, ablações |
| 7 | [autoresearch: um agente rodando o treino](autoresearch.md) | O que acontece quando um agente faz as experiências por você? | Laço keep/discard com métrica fixa |

## Além da trilha

- [Atenção linear e Gated DeltaNet](atencao-linear-gated-deltanet.md): o que substitui a maior parte da atenção nos modelos atuais de contexto longo, da atenção linear (2020) ao Stable GDN-2 (2026). Leia depois da parada 4.

## Como as peças se encaixam

1. **Aprendizado é cálculo de gradiente.** Tudo o que vem depois é a mesma regra da cadeia, só que em tensores e em escala.
2. **Treinar bem é um problema de estatística das ativações.** Inicialização e normalização existem para manter ativações e gradientes numa faixa saudável.
3. **O texto precisa virar inteiros.** A tokenização define o que é "átomo" para o modelo e explica boa parte das falhas que parecem do modelo.
4. **O Transformer alterna comunicação (atenção) e computação (MLP)** sobre um fluxo residual; o resto é eficiência.
5. **Eficiência é conhecimento de hardware.** FLOPs, memória, utilização (MFU) e kernels decidem o custo.
6. **Pesquisa de treino é um processo empírico.** O nanochat mostra o método (miniséries, scaling laws, ablações, log de resultados negativos) e o autoresearch mostra que esse método pode ser delegado a um agente.

!!! tip "Conexões com o resto da wiki"
    A derivação matemática do backpropagation está em [Redes Neurais](../../faculdade/periodo-7/redes-neurais.md); aqui ela vira código. O autoresearch é um caso concreto do que a seção de [Agentes de IA](../agentes-de-ia/index.md) descreve: [harness](../agentes-de-ia/harness-e-pi.md) minimalista, métrica reservada como juiz e instruções em Markdown como "skill".

## Ordem de estudo sugerida

1. Reescrever o motor do micrograd sem consultar (o critério do post para avançar).
2. Percorrer o makemore em ordem, conferindo cada gradiente manual contra o do PyTorch.
3. Treinar um tokenizador BPE pequeno e comparar com o do GPT-4.
4. Ler o nanoGPT e refazer as contas de parâmetros e FLOPs à mão.
5. Ler o LayerNorm do llm.c e perfilar um passo de treino (a maior parte do tempo vai para matmuls e atenção).
6. Estudar o nanochat: arquitetura, otimizador, scaling laws e o log de experimentos.
7. Só então olhar o autoresearch.

## Fonte

- Post: [Hao Hoang, LinkedIn](https://www.linkedin.com/posts/hoang-van-hao_i-screen-ai-engineer-candidates-the-gap-share-7531134560613449728-8PO7/)
- Repositórios: `karpathy/micrograd`, `nn-zero-to-hero`, `minbpe`, `nanoGPT`, `llm.c`, `nanochat`, `autoresearch`.
