# TOKENIZAÇÃO E BPE (MINBPE)

A tokenização é o passo que transforma texto em inteiros antes de entrar no modelo, e vice-versa. Ela é um componente "feio" dos LLMs modernos, mas é necessário entendê-la em detalhe, porque muitas falhas que parecem do modelo (ou da rede neural) na verdade vêm dela. O repositório *minbpe* implementa o algoritmo de **Byte Pair Encoding (BPE) em nível de byte** em código curto e comentado.

## Do caractere ao pedaço de caractere

Num modelo de caracteres (como o [makemore](makemore.md)), o vocabulário é o conjunto de caracteres do texto (65 no Shakespeare, 27 nos nomes). Cada inteiro indexa uma linha de uma tabela de embeddings treinável, e essa linha é o vetor que entra no Transformer naquela posição. Isso funciona, mas é ineficiente: sequências ficam longas e o contexto (finito) rende pouco.

Modelos de ponta trabalham com **pedaços de caracteres** (subpalavras), construídos com BPE. O GPT-2 popularizou o BPE em nível de byte (a referência original de BPE em PLN é Sennrich et al., 2015), com vocabulário de **50.257** tokens e contexto de **1.024** tokens (o GPT-1 tinha 512). Os tokens são os "átomos" do LLM: o contexto, o custo e o treino são medidos em tokens (o Llama 2, por exemplo, foi treinado em 2 trilhões de tokens).

## Por que se deve entender tokenização: o que ela causa

Vários comportamentos estranhos de LLMs têm raiz na tokenização:

| Sintoma | Causa ligada à tokenização |
|---|---|
| O modelo não soletra bem, não inverte strings, erra contagem de letras | Palavras viram poucos tokens (pedaços), e o modelo não "vê" caracteres individuais |
| Pior desempenho em japonês e outras línguas | Texto não inglês gera muito mais tokens por frase, o que gasta contexto e dilui o treino |
| Aritmética ruim | Números são quebrados de forma arbitrária (127 é um token, mas 677 vira `" 6"` + `"77"`); o modelo precisa aprender que os pedaços compõem o número |
| GPT-2 ruim em Python | Cada espaço de indentação virava um token separado, desperdiçando contexto |
| Parada abrupta ao ver a string "endoftext" entre símbolos de controle | Token especial tratado como instrução de controle, não como texto |
| Aviso de "trailing whitespace" | Espaço no fim do prompt altera a tokenização do que vem depois |
| Comportamento errático com tokens raros (caso `SolidGoldMagikarp`) | Token que existe no vocabulário, mas quase nunca aparece no treino do modelo, ficando com embedding não treinado |
| YAML costuma render melhor que JSON | Menos tokens de pontuação/estrutura para o mesmo conteúdo |
| "LLM não é de fato end-to-end" | Há um treino separado (do tokenizador) antes do treino do modelo |

Detalhe de espaço: o token `" is"` (com espaço à frente) é diferente de `"is"` (sem espaço). O espaço é sempre parte do texto e é tokenizado junto, mas costuma ser omitido nas visualizações.

## O algoritmo BPE

Entrada: texto. Saída: um conjunto ordenado de **fusões** (*merges*) e um vocabulário.

1. Converter o texto em **bytes UTF-8**; cada byte é um id de 0 a 255 (os 256 tokens iniciais).
2. Contar a frequência de todos os **pares adjacentes** de ids.
3. Escolher o par mais frequente, criar um **novo token** com o próximo id livre (256, 257, ...) e **substituir** todas as ocorrências desse par pelo novo id.
4. Repetir até atingir o tamanho de vocabulário desejado. O número de fusões é `vocab_size - 256`.

Exemplo clássico (o da Wikipédia): em `aaabdaaabac`, com 3 fusões. Os bytes são $a=97$, $b=98$, $c=99$, $d=100$. A primeira fusão cria $Z = aa$ (id 256), a segunda cria $Y = ab$ (id 257) e a terceira cria $X = ZY$ (id 258). A string vira `XdXac`, ou seja, `[258, 100, 258, 97, 99]`, e o `decode` devolve `aaabdaaabac`. Note que o minbpe sempre reserva os 256 bytes como tokens e só então numera as fusões.

!!! note "Por que bytes e não caracteres Unicode"
    Rodar BPE sobre bytes UTF-8 garante que **qualquer** texto possa ser codificado (nunca existe "caractere desconhecido") e mantém o vocabulário base em 256. O custo é que um caractere fora do ASCII ocupa 2 a 4 bytes e, antes de fusões, mais tokens.

### Código das três funções

- `get_stats(ids)`: devolve um dicionário `{(a, b): contagem}` dos pares consecutivos.
- `merge(ids, par, novo_id)`: percorre a lista e substitui cada ocorrência do par pelo novo id.
- `train(texto, vocab_size)`: laço de `vocab_size - 256` iterações escolhendo `max(stats, key=stats.get)`, registrando `merges[par] = novo_id` e `vocab[novo_id] = vocab[a] + vocab[b]` (concatenação de bytes).
- `decode(ids)`: junta `vocab[i]` de cada id em bytes e decodifica em UTF-8 com `errors="replace"`, porque uma sequência arbitrária de tokens pode não formar UTF-8 válido.
- `encode(texto)`: converte em bytes e aplica as fusões **na ordem em que foram aprendidas**: a cada passo escolhe, entre os pares presentes, o de **menor índice de fusão** e o funde; para quando nenhum par está em `merges`. Detalhe sutil: quando não há par fundível, o `min` com chave infinita devolve um par arbitrário, então é preciso checar `if par not in merges: break`.

## Regex: não deixar fusões atravessarem categorias

O BPE puro pode fundir letras com pontuação (por exemplo `"dog."`, `"dog!"`, `"dog?"` virando tokens diferentes, o que desperdiça vocabulário). O GPT-2 introduziu uma **pré-divisão do texto por um padrão regex** em categorias (letras, números, pontuação, espaços); cada pedaço é tokenizado **separadamente** e os resultados são concatenados. Assim nenhuma fusão cruza fronteiras de categoria. O GPT-4 (`cl100k_base`) usa:

```
'(?i:[sdmt]|ll|ve|re)|[^\r\n\p{L}\p{N}]?+\p{L}+|\p{N}{1,3}| ?[^\s\p{L}\p{N}]++[\r\n]*|\s*[\r\n]|\s+(?!\S)|\s+
```

Lendo por partes:

- `'(?i:[sdmt]|ll|ve|re)`: contrações em inglês (`'s`, `'ll`, `'re`...), sem diferenciar maiúsculas;
- `[^\r\n\p{L}\p{N}]?+\p{L}+`: uma palavra de letras, opcionalmente precedida de um único caractere que não seja letra, número nem quebra de linha (tipicamente o espaço);
- `\p{N}{1,3}`: números em grupos de **no máximo 3 dígitos** (por isso `677` pode ser um token e `6773` vira dois);
- ` ?[^\s\p{L}\p{N}]++[\r\n]*`: pontuação e símbolos, com espaço opcional antes e quebras de linha depois;
- `\s*[\r\n]`: quebras de linha e o espaço antes delas;
- `\s+(?!\S)` e `\s+`: espaços em branco restantes (o primeiro não "rouba" o espaço que pertence à próxima palavra).

!!! tip "O limite de dígitos é uma escolha de vocabulário"
    No nanochat, com vocabulário de 32 mil, foi medido que agrupar `{1,2}` dígitos é melhor que `{1,1}` ou `{1,3}` (val_bpb 0,965 contra 0,969 e 0,972): agrupar três dígitos desperdiça tokens em combinações raras, e um dígito só infla o tamanho das sequências. O autoresearch também usa `{1,2}` com vocabulário de 8.192. Ver [nanochat](nanochat.md).

## Tokens especiais

São tokens fora do BPE que carregam significado de controle: fim de documento (`<|endoftext|>`), início de documento (BOS), separadores de papéis em conversas. Eles são registrados à parte (um dicionário texto → id) e o `encode` precisa permitir ou proibir explicitamente a presença deles no texto de entrada (no tiktoken, o parâmetro `allowed_special`; sem ele, um texto que contém `<|endoftext|>` dá erro, justamente para evitar injeção de controle). Para treinar chat e agentes, os formatos de conversa (`<|im_start|>` etc.) são só tokens especiais.

## Reproduzindo o tokenizador do GPT-4

A parte mais instrutiva do exercício é igualar a saída do tiktoken (`cl100k_base`), que traz duas dificuldades:

1. O tiktoken guarda o vocabulário (`_mergeable_ranks`, mapa bytes → rank), não as fusões. É preciso **recuperar as fusões** a partir dos ranks (função `recover_merges` do repositório): para cada token, aplicar o próprio BPE à sequência de bytes dele usando só os tokens de rank menor que o seu, o que revela em quais dois filhos ele se divide.
2. Os 256 bytes iniciais aparecem **permutados** (o tokenizador do GPT-4 embaralha os bytes por razões históricas), e essa permutação fica nos primeiros 256 ranks (`byte_shuffle = {i: ranks[bytes([i])]}`). Encode e decode precisam aplicá-la.

Estrutura das classes do repositório: `Tokenizer` (base, com salvar/carregar), `BasicTokenizer` (BPE direto), `RegexTokenizer` (com a pré-divisão e tokens especiais) e `GPT4Tokenizer` (um envelope fino que carrega as fusões e a permutação do GPT-4).

## SentencePiece

Llama e Mistral usam **SentencePiece**, que difere em ponto central: roda BPE diretamente sobre **pontos de código Unicode**, não sobre bytes UTF-8. É mais fiel a línguas com muitos caracteres, mas tem mais opções de configuração e comportamentos menos óbvios.

## O que treinar e quanto

- O tokenizador é treinado **antes** do modelo, num corpus próprio, e depois fica fixo.
- O tamanho do vocabulário é um compromisso: vocabulário maior comprime mais o texto (sequências mais curtas, mais texto no contexto), mas aumenta as tabelas de embedding e de saída e deixa tokens raros pouco treinados.
- Para comparar modelos com vocabulários diferentes, usa-se **bits por byte** (BPB), que normaliza a perda pelo número de bytes do texto, e não por token. É a métrica do nanochat e do [autoresearch](autoresearch.md).

## Detalhes e aprendizados do vídeo do tokenizador

### Por que o texto não entra "como está"

Um `str` do Python é uma sequência imutável de **pontos de código Unicode** (cerca de 150 mil caracteres definidos; `ord('h')` = 104, um emoji passa de 128 mil). Usá-los diretamente como tokens daria um vocabulário enorme e instável (o padrão Unicode continua mudando). O passo seguinte são as codificações: UTF-8, UTF-16 e UTF-32.

- **UTF-8** é variável (1 a 4 bytes por ponto de código), é compatível com o ASCII e é de longe a mais usada (existe até o manifesto "UTF-8 Everywhere").
- **UTF-16 e UTF-32** desperdiçam muito: para texto em inglês, cheios de zeros à esquerda.

Se usássemos os bytes UTF-8 "puros", o vocabulário seria de apenas 256, mas as sequências ficariam esticadas demais, e o contexto da atenção (que é finito e quadrático em custo) renderia pouco. Queremos um vocabulário maior e ajustável, **mantendo a base em UTF-8**: é para isso que serve o BPE. Existe pesquisa para modelar bytes diretamente com Transformers hierárquicos, mas é preciso mudar a arquitetura.

### O algoritmo, mais uma vez, em pequeno

Sequência de 11 símbolos com vocabulário {a, b, c, d}: o par mais frequente (`aa`) vira um novo símbolo `Z` (sequência de 9, vocabulário de 5); o par mais frequente seguinte vira `Y`, e assim por diante, até a sequência encolher para 5 símbolos com vocabulário 7. Em bytes, parte-se de 256 símbolos e cada fusão cria um novo. O número de fusões é um **hiperparâmetro**: vocabulário final = 256 + nº de fusões (276 = exatamente 20 fusões). Na demonstração, com um parágrafo de texto, 20 fusões levam de ~24 mil bytes para ~19 mil tokens (razão de compressão ≈ 1,27), e mais fusões comprimem mais.

- `get_stats(ids)`: dicionário de contagens de pares consecutivos (itera sobre `zip(ids, ids[1:])`).
- O par mais frequente sai de `max(stats, key=stats.get)`. No exemplo, o par mais comum de bytes foi `101, 32` (`e` e espaço), 20 vezes.
- `merge(ids, pair, idx)`: percorre a lista e troca cada ocorrência do par pelo novo ID.
- `merges` é um dicionário `(filho1, filho2) -> novo_id`. **Não é uma árvore, é uma floresta**: as folhas são os 256 bytes e cada fusão junta dois nós; um token novo é elegível para fusões nas rodadas seguintes (a 20ª fusão do exemplo juntou o token 259 a outro).
- **O tokenizador é um estágio separado do modelo**: tem seu próprio conjunto de treino (executado uma vez, no início) e depois funciona como camada de tradução entre texto e sequências de tokens, nos dois sentidos. Em seguida o LLM é treinado sobre o texto já convertido em tokens. A **proporção de línguas** no conjunto de treino do tokenizador determina quantas fusões cada língua recebe e, portanto, quão densa é sua representação: mais japonês no conjunto do tokenizador significa sequências mais curtas em japonês.

### Decodificar e codificar

- **Decodificação**: monta-se `vocab` (ID para bytes): começa com os 256 bytes e, **na ordem das fusões**, soma os bytes dos dois filhos (a ordem de inserção do dicionário só é garantida a partir do Python 3.7). Concatenam-se os bytes e decodifica-se com `utf-8`. Pegadinha: **IDs arbitrários podem não ser UTF-8 válidos** (por exemplo, o token 128, um byte de continuação, dá "invalid start byte"). A correção é `decode('utf-8', errors='replace')`, que troca o trecho inválido pelo caractere de substituição (�), o mesmo que se vê em modelos quando geram sequência de bytes inválida.
- **Codificação**: converte o texto em bytes e **reaplica as fusões na ordem em que foram aprendidas**. A cada passo calcula-se `stats`, escolhe-se entre os pares presentes o de **menor índice de fusão** (`min(stats, key=lambda p: merges.get(p, float('inf')))`; `inf` torna não elegível quem nunca foi fundido) e funde-se. Para quando nenhum par existe em `merges`. Casos de borda: com 0 ou 1 token não há pares e é preciso sair antes (um `min` de dicionário vazio dá erro). Testes: `decode(encode(texto)) == texto` e também em texto novo (validação).

### Por que o regex de pré-divisão (a motivação do GPT-2)

O artigo do GPT-2 observa que, sem restrição, o BPE pode fundir "dog" com os sinais que aparecem junto (`dog.`, `dog!`, `dog?`...), misturando semântica com pontuação; isso é subótimo. Então eles impõem, de cima para baixo, que **certos tipos de caracteres nunca sejam fundidos**: o texto é primeiro dividido por um regex em pedaços (letras, números, pontuação, espaços) e o BPE roda **dentro** de cada pedaço. O padrão de divisão do GPT-2 é: `'s|'t|'re|'ve|'m|'ll|'d| ?\p{L}+| ?\p{N}+| ?[^\s\p{L}\p{N}]+|\s+(?!\S)|\s+`. Comentários do autor sobre cada parte:

- as **contrações** fixas (`'s`, `'t`...): o autor não gosta, porque só cobrem o apóstrofo ASCII (com o apóstrofo Unicode, "house’s" se comporta diferente) e **diferenciam maiúsculas** (o próprio artigo diz que deveria ter usado `re.IGNORECASE`; "HOUSE'S" separa diferente de "house's"); também são específicas do inglês;
- `?\p{L}+`: espaço opcional seguido de uma ou mais letras de qualquer língua (o espaço fica **grudado no início da palavra**);
- `?\p{N}+`: o mesmo para números, de modo que letras e números nunca se fundem;
- ` ?[^\s\p{L}\p{N}]+`: o resto, em geral pontuação;
- `\s+(?!\S)`: espaços em branco, **menos o último** (lookahead negativo), para que o último espaço fique com a palavra seguinte;
- `\s+`: espaços restantes.

Um detalhe de implementação do GPT-2: há **regras extras** além do regex, pois no código Python com indentação cada espaço fica um token isolado (220), o que desperdiça muito contexto.

### GPT-4 (`cl100k_base`) versus GPT-2

O vocabulário dobra (~50 mil → ~100 mil) e o mesmo texto vira cerca de metade dos tokens (no exemplo do autor, 300 para 185). O regex mudou: o casamento passa a ser **sem diferenciar maiúsculas**, o tratamento de espaços é diferente e **números só são casados em grupos de 1 a 3 dígitos** (para não gerar tokens de números longos). Espaços de indentação em Python agora **se fundem** (quatro espaços viram um token, sete espaços também), o que adensa o código e deixa a atenção ver mais código antes do ponto a prever; parte da melhora do GPT-4 em Python vem do tokenizador, não só do modelo. O autor ressalta que nada disso está documentado. A "ordem" dos IDs também é informativa: a primeira fusão do GPT-4 juntou dois espaços.

**Arquivos do GPT-2**: `encoder.json` (o vocabulário) e `vocab.bpe` (as fusões), com um passo de "byte encoder" que mapeia bytes para caracteres imprimíveis (detalhe espúrio). A biblioteca `tiktoken` (Rust) carrega equivalentes e é só para inferência, não treina.

### Tokens especiais

Além dos 256 bytes e das fusões, o vocabulário tem tokens inseridos manualmente para delimitar e estruturar os dados. No GPT-2 há um: `<|endoftext|>` (ID 50256, o último). Ele é colocado **entre documentos** no conjunto de treino para sinalizar que o que vem a seguir não tem relação com o que veio antes. Ele **não passa pelo BPE**: o código de codificação tem tratamento especial que troca a string pelo ID (por isso, ao digitá-la letra por letra no Tiktokenizer, aparecem tokens comuns até que se complete a string e, então, vira 50256). O GPT-4 acrescenta `FIM prefix/middle/suffix` (*fill in the middle*) e outros; os modelos de chat usam `<|im_start|>` e `<|im_end|>` ("imaginary monologue start") para marcar o começo e o fim de cada mensagem. Em `tiktoken` dá para estender o tokenizador (por exemplo, o `cl100k_base`) com novos tokens especiais. Para **adicionar** um token a um modelo já treinado é preciso "cirurgia": acrescentar uma linha à matriz de embeddings (iniciada com números pequenos aleatórios) e uma coluna à projeção final (`lm_head`). É comum ao transformar um modelo base em modelo de chat.

### SentencePiece (Llama, Mistral)

Usado e treinado por Llama e Mistral. Diferenças-chave em relação ao `tiktoken`:

- o BPE roda **diretamente sobre pontos de código Unicode**, não sobre bytes; os pontos de código **raros** (definidos por `character_coverage`) viram um token desconhecido `<unk>` ou, com **`byte_fallback`** ligado (como no Llama 2), são codificados como bytes UTF-8;
- ordem do vocabulário: tokens especiais (`<unk>`, `<s>`, `</s>`...), depois os 256 bytes do fallback, depois as fusões, depois os pontos de código observados;
- `add_dummy_prefix`: acrescenta um espaço antes do texto, para que "world" no começo e " world" no meio tenham a mesma tokenização;
- muitas opções, como separar dígitos e regras de espaço (o Llama 2 separa todos os dígitos, em parte para melhorar a aritmética);
- o autor **não é fã**: não gosta do `byte_fallback`, nem de fazer BPE em pontos de código, e acha que há muitas configurações fáceis de errar (por exemplo, truncar frases por um parâmetro mal entendido). Reproduzir o Llama 2 exige copiar exatamente as opções do arquivo `.model` da Meta.

### Tamanho do vocabulário

O tamanho do vocabulário aparece em dois lugares: a tabela de embeddings (linhas) e a camada `lm_head` final (colunas), ou seja, mais custo de computação e mais parâmetros. Por que não infinito? (1) o `lm_head` e a tabela crescem; (2) tokens raros são pouco treinados (poucas atualizações; risco de ficarem sub-treinados); (3) sequências muito curtas podem comprimir demais a informação para um único passo do Transformer. Em compensação, vocabulário maior encurta as sequências, e a atenção alcança mais texto. É um **hiperparâmetro empírico**, hoje tipicamente algumas dezenas de milhares até cerca de 100 mil.

### Estender o vocabulário de um modelo pronto, e outras ideias

- Adicionar tokens (especiais ou novos) em um modelo treinado é só **redimensionar**: acrescentar linhas à tabela de embeddings e colunas ao `lm_head`. Pode-se até **congelar o modelo** e treinar só os novos embeddings.
- **Gist tokens** (compressão de prompts): em vez de um prompt longo, treinam-se poucos tokens novos cujo efeito, no modelo congelado, reproduz o do prompt original; no teste, descarta-se o prompt e usam-se só os tokens.
- **Multimodalidade**: a mesma ideia de tokens vale para imagens e vídeo. No Sora, os "tokens" são *patches* visuais; podem ser discretos (modelos autorregressivos) ou contínuos (difusão).

### O que a tokenização explica sobre os "defeitos" dos LLMs

- **Ortografia e tarefas de caractere**: o modelo enxerga tokens, não letras. Perguntar quantos "L" há em "default style", que é **um único token**, ou pedir para inverter a string, falha; pedir primeiro para listar os caracteres separados por espaços e depois inverter funciona (cada caractere vira um token).
- **Línguas diferentes do inglês**: não só há menos dados no treino do modelo, mas o **tokenizador** também foi pouco treinado nelas, então o mesmo texto vira muitos tokens (um "olá, como vai você" de 5 tokens em inglês vira 15 em coreano, um aumento de 3×): sequências inchadas, contexto gasto e desempenho pior.
- **Aritmética**: a soma é um algoritmo por dígito (unidades, dezenas, centenas), mas os números são quebrados em tokens de forma **arbitrária** (um número de 4 dígitos pode ser 1 token, 1+3, 2+2...), o que o modelo precisa contornar. O Llama 2 separa todos os dígitos por isso.
- **Python no GPT-2**: cada espaço de indentação é um token (220), "um bug de tokenização", corrigido no GPT-4.
- **O modelo trava ao ver `<|endoftext|>`**: manipular tokens especiais no texto do usuário (que é controlado por quem ataca) é uma superfície de ataque; se o código de codificação aceita tokens especiais na entrada, a string vira o token real.
- **Aviso sobre espaço no fim ("trailing whitespace")**: em modelos de completar texto, terminar o prompt com um espaço faz o modelo ver um espaço isolado, que quase nunca aparece sozinho no treino (o espaço normalmente faz parte do token da palavra seguinte, como " o"); o modelo sai da distribuição e pode emitir logo o fim do texto. É parte de um problema mais geral de **tokens instáveis**, tratado em vários trechos do código Rust do `tiktoken` e nada documentado.
- **`SolidGoldMagikarp`**: um aglomerado de tokens estranhos (como "SolidGoldMagikarp" e "StreamerBot") foi descoberto ao agrupar tokens pelo embedding; pedir ao modelo para repeti-los gerava evasão, alucinações e até insultos. Explicação mais provável: o conjunto de dados do **tokenizador** continha muito texto do Reddit em que esse usuário aparecia, então a string virou um token próprio; mas no treino do **modelo** esse texto não estava, e a linha do embedding **nunca foi atualizada**: é como "memória não alocada". Usá-la em teste dá comportamento indefinido, fora de distribuição.
- **Formatos**: JSON é denso em tokens, YAML é mais econômico (no exemplo, 116 contra 99 tokens). Como se paga por token e o contexto é limitado, vale **medir a densidade** de cada formato no Tiktokenizer.

### Recomendações finais do autor

1. Se puder, **reutilize o vocabulário do GPT-4 com o `tiktoken`** (eficiente para inferência); o BPE em nível de byte do `tiktoken` é bom.
2. Para treinar o próprio vocabulário do zero, o ideal seria "o `tiktoken` mas com código de treino", que não existe; o `minbpe` é uma implementação disso, mas lenta (Python). Se for usar SentencePiece, copie com cuidado as configurações usadas pela Meta.
3. Não subestime: a tokenização tem muitas arestas (segurança, alinhamento) e é a origem de problemas que parecem ser do modelo. "Glória eterna a quem conseguir eliminar esse estágio."


## Exercício de fixação

1. Escrever `BasicTokenizer` (`train`, `encode`, `decode`), treinar num texto qualquer e olhar os tokens aprendidos.
2. Convertê-lo em `RegexTokenizer` com o padrão do GPT-4 e verificar que nenhum token mistura letras, números e pontuação.
3. Reproduzir `tiktoken.get_encoding("cl100k_base")` com recuperação de fusões e permutação de bytes.
4. Opcional: tokens especiais com `allowed_special`.
5. Estender: reescrever o BPE sobre pontos de código Unicode para casar com o tokenizador do Llama 2.
