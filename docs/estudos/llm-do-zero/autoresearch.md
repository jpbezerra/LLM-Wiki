# AUTORESEARCH: UM AGENTE FAZENDO PESQUISA DE LLM SOZINHO

O autoresearch (Karpathy, março de 2026) leva uma ideia simples ao limite: dá-se a um **agente de IA** um ambiente pequeno, mas real, de treino de LLM (uma versão simplificada do [nanochat](nanochat.md) para **uma única GPU**) e deixa-se que ele **experimente sozinho durante a noite**. O agente altera o código, treina por 5 minutos, vê se o resultado melhorou, **mantém ou descarta** a mudança e repete. De manhã, a pessoa encontra um registro de experimentos e, com sorte, um modelo melhor.

A mudança de papel é o ponto central: o pesquisador **deixa de editar os arquivos Python** e passa a **programar o arquivo `program.md`**, que dá contexto ao agente e define a "organização de pesquisa" autônoma. O `program.md` padrão é deliberadamente simples (uma linha de base), e a expectativa é que, com o tempo, se encontre o "código da organização de pesquisa" que gera o progresso mais rápido.

## Os três arquivos

| Arquivo | Quem edita | Papel |
|---|---|---|
| `prepare.py` | ninguém (somente leitura) | constantes fixas, preparo dos dados (baixa o conjunto e treina um tokenizador BPE), utilitários de execução (carregador de dados, avaliação). Contém a função `evaluate_bpb`, a **métrica de verdade** |
| `train.py` | **o agente** | o modelo GPT completo, o otimizador (Muon + AdamW) e o laço de treino. Tudo é permitido: arquitetura, hiperparâmetros, otimizador, tamanho de lote, tamanho do modelo |
| `program.md` | **o humano** | as instruções do agente; é, na prática, um **"skill"** muito leve |

Valores por omissão (em `prepare.py` e `train.py`): vocabulário de 8.192 tokens, contexto máximo de 2.048, profundidade 8, razão de aspecto 64, lote total de 2¹⁹ tokens, padrão de janela `SSSL`; taxas de aprendizado de 0,6 (embeddings), 0,004 (unembedding), 0,04 (matrizes), 0,5 (escalares) e *weight decay* de 0,2.

## Decisões de projeto

1. **Um único arquivo para modificar**: mantém o escopo pequeno e os *diffs* revisáveis.
2. **Orçamento de tempo fixo de 5 minutos** (tempo de relógio, sem contar partida e compilação), qualquer que seja a máquina. Consequências: cerca de **12 experimentos por hora** e uns **100 durante uma noite**; todos os experimentos são **diretamente comparáveis** entre si, mesmo que o agente mude o tamanho do modelo, o lote ou a arquitetura; e o resultado é o **modelo ótimo para aquela plataforma naquele orçamento** (a desvantagem é que os resultados não são comparáveis com os de outras pessoas, em outros equipamentos).
3. **Métrica única: `val_bpb`** (bits por byte de validação, menor é melhor), invariante ao tamanho do vocabulário, para que mudanças de tokenizador ou de arquitetura sejam comparáveis.
4. **Autocontido**: só PyTorch e alguns pacotes pequenos; sem treino distribuído nem configurações complexas. "Uma GPU, um arquivo, uma métrica."

## O que o agente pode e não pode fazer (`program.md`)

- **Pode**: editar só o `train.py`.
- **Não pode**: editar o `prepare.py`, instalar pacotes, nem mexer no código de avaliação (`evaluate_bpb`). Isso impede de "ganhar" alterando o árbitro.
- **Objetivo**: o menor `val_bpb`. A memória de vídeo (VRAM) é uma restrição "suave".
- **Critério de simplicidade**: tudo o mais igual, o mais simples é melhor. Uma melhora de 0,001 que custa 20 linhas feias provavelmente não vale; uma melhora de 0,001 obtida **apagando** código vale; resultado igual com código mais simples também é uma vitória.
- A **primeira execução** é sempre a linha de base, com o código como está.

## O laço de experimentos

Cada rodada de experimentos acontece em um ramo próprio do git (`autoresearch/<tag>`, com a tag derivada da data), e o `results.tsv` fica fora do controle de versão. O laço é:

1. Ver o estado do git.
2. Alterar o `train.py` com uma ideia.
3. `git commit`.
4. Rodar `uv run train.py > run.log 2>&1` (**redirecionando tudo**, sem `tee`, para não inundar o contexto do agente).
5. Ler o resultado com `grep "^val_bpb:\|^peak_vram_mb:" run.log`.
6. Se o `grep` vier vazio, houve falha: ler o final do log, tentar consertar um erro bobo (um *typo*, um *import* faltando) e, se a ideia estiver quebrada, registrar `crash` e seguir adiante.
7. Registrar no `results.tsv` (separado por **tabulação**, porque vírgulas quebram nas descrições), com as colunas `commit`, `val_bpb`, `memory_gb`, `status` (`keep`, `discard` ou `crash`) e `description`.
8. Se o `val_bpb` **melhorou**, "avançar" o ramo, mantendo o commit.
9. Se ficou igual ou pior, dar `git reset` para onde estava.

Mais detalhes: uma execução que passe de 10 minutos é interrompida e tratada como falha; o final de cada execução imprime um resumo (`val_bpb`, tempos, pico de VRAM, MFU, tokens totais, número de passos, parâmetros e profundidade). Um exemplo ilustrativo da saída: `val_bpb` de 0,9979, com 953 passos e ~50 milhões de parâmetros, no tamanho padrão.

**"NEVER STOP"** (nunca pare): uma vez iniciado o laço, o agente **não deve pedir confirmação** ao humano nem perguntar se deve continuar, pois a pessoa pode estar dormindo. Se faltarem ideias, deve **pensar mais**: reler os arquivos, ler os artigos citados no código, combinar quase-acertos anteriores, tentar mudanças arquiteturais mais radicais. Só uma interrupção manual o para. É um exemplo bem concreto de como se escreve a autonomia em um prompt.

## Por que funciona (e por que a estrutura importa)

- **Git como memória e como mecanismo de reversão**: cada ideia é um commit; o que não ajuda é desfeito. O histórico é a trilha de auditoria.
- **Métrica fixa e inalterável**: o agente só consegue "ganhar" melhorando de fato o modelo; o árbitro é intocável.
- **Experimentos baratos e iguais em custo** (5 minutos): permite buscar muito, com comparação justa.
- **O humano programa o processo, não o código**: iterar o `program.md` é iterar a *política de pesquisa* (o que tentar, quando desistir, como registrar).
- O resultado alimenta o [nanochat](nanochat.md): as duas rodadas de autoresearch reduziram o "tempo até o GPT-2" de 2,02 h para 1,80 h e depois 1,65 h no placar do repositório.

Veja também, na seção de [Agentes de IA](../agentes-de-ia/index.md): [Harness e Pi](../agentes-de-ia/harness-e-pi.md) (o `program.md` faz o papel de um pequeno *harness* em volta do agente) e [A camada de critério](../agentes-de-ia/camada-de-criterio.md) (aqui o critério de aceitação é totalmente automático: o `val_bpb`).

## Rodando em máquinas menores

O código exige uma GPU NVIDIA (testado numa H100). Para máquinas bem menores, o autor sugere, a quem fizer um *fork*: usar um conjunto de dados de **entropia menor** (por exemplo, o TinyStories, histórias curtas geradas pelo GPT-4), reduzir o `vocab_size` (de 8.192 para 4.096, 2.048, 1.024 ou até 256 bytes), reduzir muito o `MAX_SEQ_LEN` (até 256) compensando com o `DEVICE_BATCH_SIZE`, reduzir `EVAL_TOKENS`, baixar `DEPTH` (por exemplo, para 4), usar `WINDOW_PATTERN = "L"` (porque `SSSL` pode ser ineficiente) e baixar muito o `TOTAL_BATCH_SIZE` (potências de 2, por exemplo 2¹⁴). Há forks para macOS, Windows e AMD.

## Fontes

- Repositório `karpathy/autoresearch`: `README.md`, `program.md`, `train.py`, `prepare.py`.
