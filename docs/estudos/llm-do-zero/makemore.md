# MAKEMORE: DE BIGRAMAS A UMA REDE PROFUNDA

O *makemore* é um modelo de linguagem de **caracteres** que gera nomes novos a partir de uma lista de ~32 mil nomes. Ele serve de laboratório: o problema é simples, mas todos os conceitos de um LLM aparecem em ponto pequeno (vocabulário, contexto, perda, amostragem, treino, validação). Esta página segue a evolução do modelo em cinco etapas e termina nos diagnósticos que dizem se uma rede profunda está saudável.

## Etapa 1: bigramas

### Versão por contagem

Cada nome é cercado por um símbolo especial `.` (início e fim), e o vocabulário tem 27 símbolos (26 letras + `.`). Contam-se todos os pares consecutivos numa matriz $N$ de $27 \times 27$ (`N[i, j]` = quantas vezes o caractere $j$ vem depois de $i$). Normalizando cada linha obtém-se $P$, a distribuição do próximo caractere dado o atual.

!!! warning "Broadcasting ao normalizar"
    `P /= P.sum(1, keepdims=True)` divide cada linha pela sua soma: formas $(27,27)$ e $(27,1)$ casam. Sem `keepdims=True` a soma tem forma $(27,)$, é tratada como $(1,27)$ e divide por **colunas**, um bug silencioso que ainda gera probabilidades "plausíveis".

Para gerar: parte-se de `.`, sorteia-se o próximo caractere de `P[atual]` com `torch.multinomial` e repete-se até sortear `.`.

**Suavização.** Se um par nunca apareceu, sua probabilidade seria 0 e o logaritmo explodiria. Somar 1 a todas as contagens (`N + 1`) garante probabilidade positiva para tudo; quanto maior a constante somada, mais uniforme o modelo.

### Como medir a qualidade: verossimilhança

O objetivo é maximizar a probabilidade que o modelo atribui aos dados. Como a probabilidade de um nome é um produto de muitos números pequenos, usa-se o logaritmo (monotônico), que transforma produto em soma:

$$
\log(a \cdot b \cdot c) = \log a + \log b + \log c
$$

A cadeia de equivalências usada na aula:

- maximizar a verossimilhança $\Leftrightarrow$ maximizar a log-verossimilhança;
- $\Leftrightarrow$ minimizar a log-verossimilhança **negativa** (NLL);
- $\Leftrightarrow$ minimizar a NLL **média** (a perda reportada).

Um modelo que acerta tudo teria perda 0; um modelo que chuta uniformemente entre 27 símbolos teria perda $\ln 27 \approx 3{,}30$.

### Versão neural do mesmo modelo

O mesmo bigrama vira uma rede de uma camada linear:

1. entrada: o índice do caractere atual em **one-hot** ($27$ dimensões);
2. `logits = xenc @ W` com $W$ de $27 \times 27$ (multiplicar um one-hot por $W$ apenas **seleciona uma linha** de $W$, que se interpreta como log-contagens);
3. `counts = logits.exp()` e `probs = counts / counts.sum(1, keepdims=True)`: essas duas linhas juntas são o **softmax**;
4. `loss = -probs[range(n), y].log().mean()`.

Com `requires_grad=True`, chama-se `loss.backward()` e atualiza-se $W$ por gradiente descendente (a aula usa taxa alta, em torno de 50, porque o problema é muito pequeno). O resultado converge para o mesmo modelo da tabela de contagens, o que mostra que a rede neural está aprendendo estatística de contagem.

!!! note "Regularização equivale a suavização"
    Somar $0{,}01 \cdot \text{mean}(W^2)$ à perda puxa $W$ para zero, o que deixa as probabilidades mais uniformes: é o análogo gradiente da suavização `N + 1`. Quanto maior o coeficiente, mais suave o modelo.

### Detalhes e armadilhas da etapa 1

**O que cada nome ensina.** Um nome como "isabella" contém vários exemplos de uma vez: `i` é provável como primeiro caractere, `s` depois de `i`, `a` depois de `is`, e assim por diante, e também que depois de "isabella" o nome provavelmente **termina**. Esse último fato precisa virar um símbolo explícito, daí o token especial de fim. O conjunto tem ~32 mil nomes; o menor tem 2 caracteres e o maior 15.

**Pares com `zip`.** `zip(w, w[1:])` percorre pares consecutivos e para quando o menor iterador acaba, sem nenhum índice explícito. A primeira versão usava dois símbolos especiais (`<S>` e `<E>`), o que desperdiça uma linha e uma coluna inteiras de zeros (o fim nunca é o primeiro elemento de um par, o início nunca é o segundo). A versão final usa **um só símbolo, `.`, no índice 0**, e as letras ficam nos índices 1 a 26; a matriz fica $27 \times 27$ e a linha 0 passa a conter as contagens de "primeira letra".

**Amostragem.** `torch.multinomial` recebe um vetor de probabilidades e devolve índices sorteados; `replacement=True` é necessário (o padrão é falso). Um `torch.Generator` com semente fixa torna tudo reprodutível, e `.item()` extrai o inteiro de um tensor escalar. Como primeira letra, o `m` aparece em cerca de 2.500 dos 32 mil nomes (algo como 8% a 10%).

**Por que o bigrama é um modelo ruim.** Os nomes gerados soam um pouco como nomes, mas são ruins. O modelo só enxerga o caractere anterior: ele não sabe se aquele `h` é o primeiro ou o último, então pode gerar "h" como um nome inteiro. Comparar com o modelo **não treinado** (probabilidade uniforme, $1/27 \approx 4\%$ para tudo) mostra que há aprendizado real; para a avaliação, qualquer probabilidade acima de 4% significa que o modelo aprendeu algo útil (alguns pares chegam a 35% a 40%).

**Eficiência: pré-normalizar $P$.** Recalcular a normalização da linha a cada passo do laço de amostragem é desperdício; constrói-se uma matriz $P$ inteira de uma vez, de preferência com operações *in-place* (`P /= ...`), que não alocam memória nova.

### Broadcasting: o bug silencioso

As regras (alinhar as formas pela **direita** e comparar da direita para a esquerda; cada dimensão tem de ser igual, ou uma delas 1, ou inexistente) decidem se uma operação é permitida e como o tensor menor é "esticado". Para normalizar linhas de $P$ de forma $(27, 27)$ por suas somas, a soma precisa ter forma $(27, 1)$ (`keepdim=True`). Sem isso, a forma $(27,)$ vira silenciosamente $(1, 27)$, um **vetor linha** replicado verticalmente, e a divisão normaliza as **colunas** em vez das linhas. O código roda, os números parecem razoáveis, e o resultado é errado: a primeira linha deixa de somar 1 (soma 7) e é a primeira coluna que soma 1. A lição repetida pelo autor: tratar broadcasting com respeito, conferir a direção e validar com uma soma de verificação.

### Avaliação: da verossimilhança à perda

Cada probabilidade atribuída a um par é um número entre 0 e 1; o produto delas (a verossimilhança) é minúsculo e inconveniente, por isso se usa o logaritmo, que transforma produto em soma (a log-verossimilhança vale 0 no melhor caso e vai a $-\infty$). Inverte-se o sinal para ter uma **perda** (menor é melhor, mínimo 0) e tira-se a média para ter um número comparável entre conjuntos de tamanhos diferentes. Para o bigrama, a perda média no conjunto de treino é cerca de **2,45**. Um nome individual pode custar caro: "andrej" tem perda alta porque o par `ej` é raro; e acrescentar `q` ao fim dá perda **infinita**, porque o par `jq` nunca ocorreu e o logaritmo de zero é $-\infty$. A correção é a **suavização**: somar contagens falsas (por exemplo 1) a todos os pares, e, quanto mais se soma, mais uniforme o modelo, quanto menos, mais "pontudo".

### Versão neural, passo a passo

1. **Conjunto de treino**: listas de entradas $x$ (índice do primeiro caractere) e alvos $y$ (índice do segundo). Só a palavra "emma" já dá 5 exemplos (`. e`, `e m`, `m m`, `m a`, `a .`); o corpus inteiro dá cerca de **228 mil** pares.
2. **Cuidado com tipos e APIs**: `torch.tensor` (minúsculo) infere o tipo (inteiro aqui), enquanto `torch.Tensor` (maiúsculo) devolve sempre `float32`; o autor recomenda o minúsculo e ler a documentação e as discussões com cuidado, porque a doc nem sempre é clara.
3. **One-hot**: inteiros não podem ser multiplicados por pesos de forma significativa, então cada índice vira um vetor de 27 posições com um 1 só (`F.one_hot(x, num_classes=27)`). Atenção: ele devolve inteiros de 64 bits e não aceita `dtype`, então é preciso `.float()` antes de alimentar a rede.
4. **Neurônios**: `W = torch.randn(27, 27)` (normal padrão); `xenc @ W` avalia **todos os 27 neurônios em todos os 5 exemplos em paralelo** (forma $5 \times 27$); o elemento $(3, 13)$ é o "disparo" do neurônio 13 no exemplo 3, o produto escalar da entrada 3 com a coluna 13 de $W$.
5. **Interpretação**: esses 27 números por exemplo são **logits**, interpretados como **log-contagens**. Exponenciar dá "contagens" (sempre positivas); normalizar dá probabilidades. As duas últimas operações juntas são o **softmax**, uma camada diferenciável que transforma números reais arbitrários em uma distribuição de probabilidade.
6. **Perda**: a probabilidade atribuída ao caractere correto, em log, com o sinal trocado, e a média. Com $W$ aleatório, a perda em "emma" é cerca de 3,76 (alta: o modelo dava ~1% ao `m` depois de `e`, mas por acaso dava 7% ao `a` depois de `m`).
7. **Otimização**: as mesmas ideias do micrograd. É preciso `requires_grad=True` em $W$, zerar o gradiente (em PyTorch, `W.grad = None` é mais eficiente que zerar e tem o mesmo efeito), `loss.backward()` e `W.data += -taxa * W.grad`. Rodando em todos os 228 mil pares sem mudar uma linha de código, uma taxa de aprendizado **de 50** funciona nesse problema tão simples, e a perda converge para cerca de **2,46 a 2,47**: praticamente o mesmo que a contagem direta dava (2,45 sem suavização, 2,47 com).

**Os dois métodos são o mesmo modelo.** Como a entrada é um one-hot, `xenc @ W` apenas **seleciona uma linha** de $W$, que é exatamente como se indexava a linha da matriz de contagens. $W$ exponenciada é a matriz de contagens, só que não foi preenchida por contagem: foi descoberta aos poucos, seguindo a perda. As amostras geradas com $W$ são idênticas às da matriz $P$. A vantagem do caminho neural é a flexibilidade: dá para trocar o bloco linear por redes cada vez maiores, até Transformers, mantendo igual o que vem depois (logits, softmax, perda e otimização). A tabela de contagens, ao contrário, **não escala**: com 10 caracteres de contexto seriam combinações demais para qualquer tabela.

**Regularização é suavização.** Se $W$ for toda zero, os logits são zero, as contagens são 1 e as probabilidades são uniformes. Portanto, incentivar $W$ a ficar perto de zero é o equivalente de somar contagens falsas. Adiciona-se à perda um termo $\lambda \cdot \text{mean}(W^2)$: uma força de "gravidade" que puxa $W$ para zero enquanto a perda de dados o puxa para casar com as estatísticas; quanto maior $\lambda$, mais forte a suavização, e com $\lambda$ enorme todas as predições viram uniformes.

## Etapa 2: MLP com contexto de 3 caracteres

Bigramas só olham um caractere. Para olhar mais, o contexto de `block_size = 3` caracteres alimenta uma rede (a ideia de Bengio et al., 2003):

1. cada caractere vira um vetor aprendido por uma **tabela de embeddings** $C$ ($27 \times 10$); indexar `C[X]` produz um tensor $(N, 3, 10)$;
2. os 3 vetores são concatenados (`emb.view(-1, 30)`);
3. camada escondida: `h = tanh(emb @ W1 + b1)` com $W1$ de $30 \times 200$;
4. camada de saída: `logits = h @ W2 + b2` com $W2$ de $200 \times 27$;
5. `F.cross_entropy(logits, Y)`, que é mais eficiente e numericamente mais estável que escrever softmax e log à mão.

São cerca de **11,9 mil parâmetros** nessa configuração (270 em $C$, 6.000 em $W1$, 200 em $b1$, 5.400 em $W2$, 27 em $b2$).

**Construção do conjunto de dados.** Para cada nome, desliza-se uma janela: contexto inicial `[0,0,0]` (três `.`), prevê-se o primeiro caractere, o contexto avança (`context[1:] + [ix]`) e assim por diante até o `.` final.

**Divisão treino/validação/teste** em 80%/10%/10%, com embaralhamento prévio e semente fixa. A divisão existe porque a perda no treino sempre subestima o erro em dados novos:

- **treino**: ajusta os parâmetros;
- **validação** (dev): ajusta hiperparâmetros (tamanho da rede, taxa de aprendizado);
- **teste**: usado pouquíssimas vezes, para o número final honesto.

**Minibatches.** Calcular o gradiente do conjunto inteiro a cada passo é caro; amostra-se um lote (32 exemplos) a cada iteração. O gradiente fica mais ruidoso, mas muito mais barato, e na prática compensa.

**Escolha da taxa de aprendizado.** Varre-se a taxa de forma exponencial (`lrs = 10**linspace(-3, 0, 1000)`, um valor por passo) e olha-se a curva da perda: ela cai, atinge um fundo e explode. Escolhe-se uma taxa no "vale" (aqui 0,1), e depois do meio do treino aplica-se **decaimento em degrau** (0,01).

**Overfitting e subajuste.** Se treino e validação têm perdas parecidas, o modelo ainda está subajustado (cabe aumentar a rede); se treino cai muito e validação não acompanha, o modelo está memorizando.

**Inspeção dos embeddings.** Projetar duas dimensões da tabela $C$ mostra que o modelo agrupa sozinho caracteres parecidos (as vogais ficam juntas, por exemplo): a rede descobre estrutura sem que ninguém a tenha dado.

### Detalhes da etapa 2 (o raciocínio por trás do MLP)

**Por que a tabela de contagens explode.** Com 1 caractere de contexto há 27 linhas; com 2, $27^2 = 729$; com 3, cerca de 20 mil. O número de linhas cresce exponencialmente com o contexto e cada linha passa a ter quase nenhuma contagem.

**A ideia de Bengio et al. (2003).** Cada palavra (no artigo, 17 mil palavras) recebe um vetor de, digamos, 30 dimensões, inicializado ao acaso e ajustado por backprop junto com o resto da rede. Palavras parecidas acabam em regiões parecidas do espaço, e isso permite **generalizar**: se "a dog was running in a ..." nunca apareceu, mas "the dog was running in a ..." sim, e "a" e "the" ficaram próximos, o conhecimento se transfere. O mesmo vale para "gato" e "cachorro". A arquitetura é: índices das 3 palavras anteriores → tabela de embeddings $C$ (compartilhada entre as posições) → concatenação (90 entradas) → camada oculta com `tanh` (tamanho é um **hiperparâmetro**) → camada de saída com um logit por palavra → softmax → maximizar a log-verossimilhança do próximo token. Os parâmetros são $C$ e os pesos e vieses das duas camadas. A camada de saída é a mais cara quando o vocabulário é grande. Aqui o autor mantém a abordagem, mas com **caracteres**.

**Montagem do conjunto.** `block_size = 3` é o comprimento do contexto. Começa-se com um contexto preenchido por zeros (`...`) e desliza-se uma janela: para "emma", os exemplos são `...→e`, `..e→m`, `.em→m`, `emm→a`, `mma→.`. Mudar `block_size` para 4, 5 ou 10 só muda o tamanho da janela.

**Embedding é indexação.** `C[5]` equivale a `one_hot(5) @ C`: o produto com um one-hot zera tudo exceto a linha 5. Ou seja, o embedding é uma primeira camada linear sem não linearidade, mas por eficiência usa-se indexação direta. O PyTorch aceita índices como lista, tensor ou **tensor multidimensional**: `C[X]` com `X` de forma $(32, 3)$ devolve $(32, 3, 2)$ (embeddings 2D no início).

**Achatar $(32, 3, 2)$ em $(32, 6)$.** Três opções: concatenar manualmente `torch.cat([emb[:,0,:], emb[:,1,:], emb[:,2,:]], 1)` (não generaliza), `torch.cat(torch.unbind(emb, 1), 1)` (generaliza, mas **cria memória nova**) e `emb.view(-1, 6)`, que é quase gratuito. O motivo: todo tensor tem um **storage**, um vetor unidimensional na memória, e `view` apenas muda atributos (forma, strides, offset) que dizem como interpretá-lo. Nada é copiado. `-1` deixa o PyTorch inferir a dimensão.

**Cuidado com o viés.** `emb.view(-1, 6) @ W1 + b1`: $(32, 100) + (100,)$ faz o viés virar $(1, 100)$ e ser somado a todas as linhas, que é o desejado. Vale sempre conferir.

**`F.cross_entropy` em vez de código manual.** O autor escreve exp, normalização, indexação e log só por didática e depois troca por `F.cross_entropy(logits, y)`, pelos três motivos: (1) não cria tensores intermediários e usa kernels fundidos; (2) o backward fica analiticamente mais simples (como no `tanh` do micrograd, em que a derivada $1 - t^2$ reaproveita o valor já calculado); (3) é numericamente estável: softmax não muda se somarmos uma constante aos logits, então o PyTorch subtrai o máximo antes de exponenciar. Sem isso, logits como 100 estouram `exp` e dão `nan`, enquanto logits muito negativos são inofensivos.

**Sobreajustar um lote.** Com 32 exemplos e ~3400 parâmetros, a perda cai quase a zero: a rede memoriza. Não chega exatamente a 0 porque a mesma entrada (`...`) tem rótulos diferentes (e, o, a, s) no conjunto.

**Mini-batches.** Com os 228 mil exemplos, cada passo completo é lento. Sorteia-se um lote (`torch.randint(0, X.shape[0], (32,))`), calcula-se forward/backward só nele e atualiza-se. O gradiente fica mais ruidoso, mas é melhor um gradiente aproximado com muitos passos do que um exato com poucos. A perda do lote oscila; para avaliar de verdade, mede-se a perda no conjunto inteiro.

**Procurando a taxa de aprendizado.** (1) Experimente taxas à mão: muito baixa quase não reduz a perda, muito alta instabiliza ou diverge (−10 não otimiza; −1 já é meio rápida). (2) Faça uma busca: `lre = torch.linspace(-3, 0, 1000)`, `lrs = 10**lre`, usando uma taxa diferente a cada passo e guardando (expoente, perda). Plotando, a curva tem um vale; a taxa boa fica perto do fundo do vale, antes de a perda explodir. Aqui o vale está em torno de $10^{-1} = 0{,}1$. (3) Treine com essa taxa por um tempo e, perto do platô, faça **decaimento**: reduzir 10× e dar mais passos. Com isso a perda chega a ~2,3, já melhor que os 2,45 do bigrama.

**Treino, validação e teste.** Uma rede maior consegue **sobreajustar**: perda de treino quase zero mas só memorizando (gera nomes iguais aos do treino e vai mal em dados novos). Por isso divide-se o conjunto em ~80% treino (otimiza os parâmetros), ~10% **dev/validação** (ajusta hiperparâmetros: tamanho da camada oculta, dimensão do embedding, força de regularização) e ~10% **teste** (avaliado raramente, no fim; a cada vez que se aprende algo com a perda de teste, ela vira dado de treino). No caderno os nomes são embaralhados e cortados em 25 mil / 3 mil / 3 mil.

**Subajuste e escala.** Com treino ≈ dev (~2,3), o modelo está **subajustado**: pequeno demais. Sobe-se a camada oculta de 100 para 300 neurônios (~10 mil parâmetros), mas melhora pouco; suspeita-se do gargalo da **dimensão do embedding (2)**. Antes de mudá-lo, visualizam-se os 27 embeddings em 2D: as **vogais ficam agrupadas**, `q` e o `.` ficam isolados, ou seja, há estrutura aprendida. Depois, com embeddings de 10 dimensões e 200 neurônios (~11 mil parâmetros, entrada da camada oculta $3 \times 10 = 30$), treino ≈ 2,16 a 2,19 e dev ≈ 2,19 a 2,2; os dois começam a se afastar, indício de início de sobreajuste. O melhor dev obtido ao fim do vídeo foi **2,17**, com 200 mil passos (taxa 0,1 nos primeiros 100 mil e 0,01 nos demais). Para plotar a perda usa-se o `log10`, que evita a forma de "taco de hóquei".

**Amostragem.** Começa-se com contexto de pontos, calcula-se o embedding, a camada oculta, os logits, `F.softmax`, sorteia-se com `torch.multinomial`, desliza-se a janela e repete-se até sair o `.`. Os nomes já soam mais como nomes.

**Exercício proposto.** Superar 2,17 mexendo em: neurônios, dimensão do embedding, número de caracteres de contexto, duração e decaimento da taxa, tamanho do lote, e ideias do artigo.


## Etapa 3: ativações, gradientes e BatchNorm

Aqui o foco deixa de ser o modelo e passa a ser **a saúde do treinamento**.

### A perda inicial deve ser previsível

Com 27 classes e nenhuma informação, a perda esperada no início é $-\ln(1/27) \approx 3{,}30$. Se a primeira perda é, por exemplo, 27, os logits iniciais estão enormes e o modelo está "confiantemente errado". A correção é iniciar a última camada com pesos pequenos (`W2 * 0.01`) e viés zero (`b2 * 0`).

### Saturação de $\tanh$

Se os pré-ativações da camada escondida são grandes, $\tanh$ satura em $\pm 1$, e o gradiente local $1 - t^2$ vai a zero: os neurônios "morrem" e param de aprender (o mesmo vale para ReLU que fica sempre negativa). Por isso se iniciam os pesos da camada escondida com escala controlada.

### Inicialização de Kaiming

Para que a variância da saída de uma camada linear seja igual à da entrada, os pesos são sorteados com desvio

$$
\sigma = \frac{g}{\sqrt{\text{fan\_in}}}
$$

em que o **ganho** $g$ compensa a não linearidade que vem depois: $g = 1$ para linear, $g = \sqrt{2}$ para ReLU e $g = 5/3$ para $\tanh$ (que "comprime" o sinal). O notebook ilustra empilhando muitas camadas e medindo o desvio padrão das ativações camada a camada: com $g$ pequeno demais as ativações encolhem para zero; com $g$ grande demais saturam.

### BatchNorm

Em vez de torcer a inicialização, normaliza-se a pré-ativação de cada neurônio **no lote**, forçando média 0 e desvio 1:

$$
\hat{x} = \frac{x - \mu_B}{\sqrt{\sigma_B^2 + \epsilon}}, \qquad y = \gamma \hat{x} + \beta
$$

$\gamma$ (ganho) e $\beta$ (viés) são parâmetros aprendidos, para o modelo poder desfazer a normalização quando convém. Pontos importantes:

- **Estatísticas de execução (running).** Para usar o modelo depois do treino, com um exemplo só, é preciso um $\mu$ e um $\sigma^2$ fixos. Mantêm-se médias móveis durante o treino (com `momentum`, tipicamente 0,1), ou, alternativamente, calibra-se passando o treino todo uma vez ao final. Por isso a camada tem modo treino e modo avaliação.
- **O viés da camada linear antes de BatchNorm é inútil**, porque a subtração da média o cancela; o $\beta$ da própria BN faz esse papel (`Linear(..., bias=False)`).
- **Acoplamento do lote.** A saída de um exemplo passa a depender dos outros exemplos do lote; isso age como regularização (um ruído leve), mas é também a origem de bugs sutis e de comportamento diferente entre treino e inferência.
- BatchNorm torna a rede muito menos sensível à inicialização e à escala dos pesos; é por isso que a "Kaiming" deixa de ser crítica em redes com BN.

### Diagnósticos: o que olhar

O notebook instrumenta cada camada para mostrar quatro visualizações:

| Medida | O que indica |
|---|---|
| Histograma das ativações por camada e % de neurônios saturados (valor absoluto acima de 0,97) | Saturação de $\tanh$; camadas com ativações encolhendo ou explodindo |
| Histograma dos gradientes por camada | Gradientes que somem ou explodem ao longo da profundidade |
| Razão gradiente/dado dos pesos (`grad.std() / data.std()`) | Escala relativa das atualizações por parâmetro |
| **Razão atualização/dado** ao longo do treino ($\log_{10}$ de `lr * grad.std() / data.std()`) | Regra prática: deve ficar perto de $10^{-3}$ (curva em torno de $-3$); muito abaixo = taxa baixa demais, muito acima = instável |

Resultado reportado no notebook para a MLP com BatchNorm: perdas de treino em torno de 2,07 e validação em torno de 2,10, contra 2,12/2,17 na primeira medida.

### Detalhes da etapa 3 (o raciocínio por trás das ativações e do BatchNorm)

**Motivação.** Antes de seguir para redes recorrentes (RNN, GRU, LSTM), é preciso entender as **ativações** e os **gradientes** durante o treino. RNNs são expressivas (em princípio, aproximadores universais), mas difíceis de otimizar com métodos de primeira ordem, e quase todas as variantes posteriores tentam resolver isso. O ponto de partida é o MLP anterior, refatorado: dimensões em variáveis (`n_embd`, `n_hidden`) em vez de números mágicos, ~11 mil parâmetros, 200 mil passos, lote 32, perdas de treino/validação em torno de 2,16/2,17. Uma função de avaliação decorada com `@torch.no_grad()` avisa ao PyTorch que nada ali terá `backward`, então ele não monta o grafo e economiza memória e tempo.

**Problema 1: perda inicial de 27.** Sem nenhuma informação, a rede deveria dar probabilidade uniforme aos 27 caracteres, e a perda esperada é $-\ln(1/27) \approx 3{,}29$. Observar 27 significa que a rede está **confiantemente errada**: logits extremos (positivos e negativos) dão alta confiança em caracteres errados. A causa são logits grandes na saída, e a correção é fazer os logits serem aproximadamente zero (ou, no mínimo, iguais entre si) na inicialização:

- $b_2 = 0$ (sem viés aleatório na saída);
- $W_2$ multiplicado por um fator pequeno (0,1 aproxima de 3,3; 0,01 chega bem perto de 3,29).

Não se zera $W_2$ por completo: o ruído residual quebra a simetria. Duas consequências: a curva de perda **perde o formato de "taco de hóquei"** (aquelas primeiras milhares de iterações servem só para encolher os logits, um ganho "fácil" que deixa de existir) e o resultado melhora (validação de 2,17 para 2,13), porque o treino gasta ciclos em aprender coisas úteis.

**Problema 2: `tanh` saturada.** Um histograma de $h$ mostra a maioria dos valores em $\pm 1$; as pré-ativações variam de −5 a 15. A derivada local do `tanh` é $1 - t^2$: quando a saída $t$ está perto de $\pm 1$, o gradiente é multiplicado por perto de zero e **o backprop é interrompido** naquele neurônio (o gradiente que passa pelo `tanh` só pode diminuir; com $t = 0$ ele passa intacto). Uma máscara booleana `|h| > 0,99` (32 exemplos × 200 neurônios) visualiza o problema: muito branco significa muita saturação. Um **neurônio morto** é uma coluna inteira branca (nenhum exemplo o ativa; ele nunca aprende). O mesmo vale para sigmoide e, de forma mais severa, para **ReLU** (região negativa totalmente plana, gradiente exatamente zero); a ReLU pode "morrer" na inicialização ou durante o treino, quando uma taxa de aprendizado alta joga o neurônio para fora da variedade dos dados, e é como uma "lesão cerebral permanente". Leaky ReLU não tem caudas planas; ELU tem partes planas e pode sofrer disso. A correção é aproximar as pré-ativações de zero (viés pequeno, por exemplo ×0,01 para manter alguma diversidade, e $W_1$ menor): com $W_1 \times 0{,}2$ as pré-ativações ficam entre ±1,5 e não há saturação acima de 99%. A validação cai para **2,10**. A rede é rasa e tolerante; em redes de dezenas de camadas, uma inicialização ruim pode impedir qualquer aprendizado.

**Inicialização com princípio (Kaiming).** Se $x$ é gaussiana padrão e $W$ também, a saída de $xW$ tem desvio-padrão maior (por exemplo 3 com fan-in 10). Dividir $W$ por $\sqrt{\text{fan\_in}}$ preserva o desvio-padrão 1, e é isso que a derivação da variância exige. O artigo "Delving Deep into Rectifiers" (He et al.) trata a ReLU, que descarta metade da distribuição, e por isso usa $\sqrt{2/\text{fan\_in}}$; a análise do backward mostra que, se o forward estiver bem calibrado, o backward também estará, a menos de um fator constante. No PyTorch, `torch.nn.init.kaiming_normal_` recebe `mode` (padrão `fan_in`) e `nonlinearity`; o ganho é $\sqrt{2}$ para ReLU, 1 para linear e **5/3 para `tanh`**. O `tanh`, como a ReLU, é uma transformação **contrativa** (aperta as caudas), e o ganho compensa isso. Desvio-padrão dos pesos = ganho / $\sqrt{\text{fan\_in}}$. No exemplo, o fan-in de $W_1$ é $3 \times 10 = 30$, então $(5/3)/\sqrt{30} \approx 0{,}3$ (contra os 0,2 achados "no olho"). Resultado: 2,10 de novo, mas **sem números mágicos**. O autor frisa que, hoje, a calibração fina importa bem menos por causa de **conexões residuais**, **camadas de normalização** (batch, layer, group) e **otimizadores melhores** (RMSProp, Adam).

**Batch normalization (Ioffe e Szegedy, 2015).** Em vez de calibrar pesos à mão, **padroniza-se** a pré-ativação de cada neurônio em cada lote: subtrai-se a média do lote e divide-se pelo desvio-padrão (média sobre a dimensão 0, com `keepdim=True`, forma $1 \times 200$). Tudo isso é diferenciável. Mas forçar gaussiana para sempre limitaria a rede, então acrescentam-se um **ganho** $\gamma$ (inicializado com 1) e um **viés** $\beta$ (inicializado com 0), ambos treináveis por backprop: na inicialização cada neurônio é gaussiano, e depois a rede pode deslocar e escalar a distribuição como quiser. Em uma rede de uma camada oculta, o BatchNorm quase não melhora nada (validação ~2,10), porque ali dava para calcular a escala dos pesos; em redes profundas com camadas variadas é intratável calibrar todas as escalas, e basta "espalhar" camadas de BatchNorm, tipicamente logo depois de uma camada linear ou convolucional.

**O custo do BatchNorm: acoplamento entre exemplos.** Antes, cada exemplo do lote era processado de forma independente; agora a saída de um exemplo depende dos demais do lote (as estatísticas mudam conforme os vizinhos sorteados). Isso dá um "jitter" nas ativações, que age como **regularizador** (uma espécie de aumento de dados), e é uma das razões pelas quais ele funciona tão bem, mas também causa muitos bugs e comportamentos estranhos; o autor diz que "se machucou" com essa camada várias vezes e recomenda evitá-la quando possível. Alternativas que não acoplam exemplos: layer norm, instance norm, group norm.

**Inferência.** Para prever com um único exemplo é preciso fixar a média e o desvio-padrão. A proposta original é uma segunda fase de calibração (passar o conjunto de treino uma vez e guardar estatísticas); na prática ninguém quer esse segundo estágio, então o artigo introduz a **média móvel exponencial durante o treino**: `running = 0.999 * running + 0.001 * atual` (momentum 0,001 no vídeo; o PyTorch usa 0,1 por padrão) em `torch.no_grad()`. A média móvel inicia em zero e o desvio em um. As estatísticas calibradas depois e as móveis ficam muito parecidas, e a perda de validação é praticamente igual. **Momentum**: com lotes pequenos (32), 0,1 é arriscado porque a estimativa de cada lote varia muito; com lotes grandes, 0,1 serve.

**Detalhes.** O **epsilon** (padrão $10^{-5}$) no denominador evita divisão por zero se a variância do lote for zero. O **viés da camada linear anterior é inútil**: a subtração da média o elimina (`b1.grad` é zero); por isso usa-se `bias=False` antes de um BatchNorm, e o viés é o $\beta$ do próprio BatchNorm. O PyTorch separa **parâmetros** (ganho e viés, treinados por gradiente) de **buffers** (média e variância móveis, atualizadas fora do gradiente).

**Exemplo real: ResNet.** O bloco "bottleneck" do ResNet repete o motivo *convolução → BatchNorm → ReLU*, com `bias=False` nas convoluções exatamente pelo mesmo motivo; convoluções são camadas lineares aplicadas a trechos sobrepostos da imagem. O padrão "camada de pesos + normalização + não linearidade" é o bloco que se empilha em redes profundas. O `nn.Linear` do PyTorch inicializa com distribuição **uniforme** entre $\pm 1/\sqrt{\text{fan\_in}}$ (o mesmo princípio, sem o ganho).

**Reescrevendo em módulos ("PyTorch-ificar").** O código passa a ter classes `Linear`, `BatchNorm1d`, `Tanh`, cada uma com `__call__` e `parameters()`, e uma flag `training` (BatchNorm se comporta de forma diferente no treino e na avaliação: no treino usa as estatísticas do lote e atualiza as móveis; na avaliação usa as móveis). A API é idêntica à de `torch.nn`; basta trocar por `nn.Linear` etc. O exemplo tem 6 camadas `Linear` + `Tanh` empilhadas e ~46 mil parâmetros. Cada camada guarda `.out` para estudar estatísticas, e o `retain_grad()` guarda os gradientes intermediários.

**Diagnósticos (o mais reaproveitável do vídeo).** Quatro gráficos, olhados **ao longo do tempo**:

1. **Histogramas das ativações** das camadas `tanh` (média, desvio e % de saturação com |t| > 0,97). Com ganho 5/3, o desvio estabiliza em ~0,65 e a saturação em ~5%. Com ganho 1, as ativações encolhem para zero ao longo das camadas; com ganho 3, saturam demais. O 5/3 é empírico (o autor diz não saber a origem teórica).
2. **Histogramas dos gradientes** nas mesmas camadas: devem ser parecidos entre camadas, sem encolher nem explodir. Ganho 0,5 ou 3 mostra assimetria entre camadas profundas e rasas.
3. **Histogramas dos pesos** e a razão gradiente/dado. A camada de saída é um problema no início: seus gradientes são ~10× maiores que os demais, então com SGD simples ela treina ~10× mais rápido; isso se corrige parcialmente com o treino. (Isso decorre de ter encolhido os pesos da saída em 0,1.)
4. **Razão atualização/dado**: $\log_{10}\big(\text{std}(\text{lr}\cdot g)/\text{std}(w)\big)$ para cada parâmetro de peso (2D), plotada por iteração. A regra prática: deve ficar por volta de **$-3$** (as atualizações são ~1/1000 do tamanho dos valores). Muito acima (por exemplo −1) é taxa alta demais; muito abaixo (por exemplo com lr = 0,001, tudo cai a ~−5) é treino lento demais. A camada de saída aparece como exceção temporária pelo mesmo motivo do item 3.

**Experimentos que ilustram o ponto.**

- **Sem `tanh`**, só camadas lineares com ganho 5/3: ativações se espalham e gradientes diminuem em profundidade, assimetria entre camadas. O ganho correto sem não linearidade é exatamente 1. Por que então ter `tanh`? Uma pilha de camadas lineares colapsa em uma única linear (em termos de função representada); as não linearidades tornam a rede um aproximador de funções arbitrárias. Curiosamente, a dinâmica de otimização de uma pilha linear *não* é idêntica à de uma camada só (a regra da cadeia gera dinâmicas diferentes).
- **Esquecer o $1/\sqrt{\text{fan\_in}}$**: neurônios saturados, gradientes bagunçados, camadas aprendendo em velocidades muito diferentes (razões de atualização acima de −1,5 em algumas).
- **Com BatchNorm antes de cada `tanh`** (e também pode ficar depois da última linear, com $\gamma$ no lugar de encolher $W$): as ativações e gradientes ficam homogêneos, desvio ~0,65, saturação ~2%. Mudar o ganho das camadas lineares (por exemplo 0,2) deixa as ativações **inalteradas** (a normalização explícita cancela a escala) mas **muda a escala das atualizações**, então a taxa de aprendizado precisa ser reajustada. Até remover o $1/\sqrt{\text{fan\_in}}$ funciona, com as atualizações ficando bem abaixo de −3, o que se corrige multiplicando a taxa por ~10. Ou seja, o BatchNorm torna a rede **muito mais robusta** à inicialização, mas não dispensa calibrar a taxa.

**O que o vídeo não conclui.** O desempenho não melhora de forma notável com BatchNorm porque o gargalo, nesse ponto, **não é a otimização**: é o contexto de 3 caracteres. Para ir além, serão necessárias arquiteturas mais capazes (RNNs, depois Transformers). O autor lembra também que inicialização e backprop **não são problemas resolvidos**, e que a compreensão intuitiva completa de por que o ganho muda a taxa necessária exigiria analisar o backward de cada camada.


## Etapa 4: backprop manual (o "ninja")

Aqui se faz o backward **sem** `loss.backward()`, derivando à mão cada tensor intermediário da MLP com BatchNorm e comparando com o PyTorch por uma função `cmp` (exata ou com erro numérico mínimo). O ponto não é usar isso na prática, e sim **perder o medo do backward**: depois de fazer, os gradientes deixam de ser mágica e os bugs de treino ficam diagnosticáveis.

Ordem do backward, do fim para o começo:

1. **Perda**: `dlogprobs` é $-1/n$ nas posições dos rótulos corretos e 0 nas demais (a perda é a média da NLL).
2. **log e normalização**: `dprobs = (1/probs) * dlogprobs`; a soma dos contadores e a divisão geram duas contribuições (a que flui pelo numerador e a que flui pelo denominador, `counts_sum_inv`).
3. **Estabilização do softmax**: subtrair o máximo do logit por estabilidade numérica não muda o resultado, e seu gradiente efetivo é zero (os termos se cancelam).
4. **Camada linear**: para $h W_2 + b_2$, `dh = dlogits @ W2.T`, `dW2 = h.T @ dlogits`, `db2 = dlogits.sum(0)` (o viés é somado a todas as linhas no forward, então no backward é a **soma** sobre elas).
5. **tanh**: `dhpreact = (1 - h**2) * dh`.
6. **BatchNorm**: passo a passo desmonta-se em média, diferença, variância (com correção de Bessel, $n-1$), inverso do desvio, normalizado, ganho e viés; cada operação de broadcast no forward vira **soma** no backward.
7. **Embeddings**: `dC` acumula, para cada linha de `demb`, a contribuição na linha de `C` indexada pelo caractere (um laço de acumulação, equivalente a um `scatter_add`).

!!! tip "Regra geral do broadcasting"
    Se no forward um tensor foi **replicado** (por broadcast) ao longo de uma dimensão, no backward o gradiente é **somado** sobre essa dimensão. Se foi **somado** no forward, no backward o gradiente é replicado.

### Atalhos analíticos (exercícios)

Derivar a expressão fechada de partes inteiras simplifica muito:

- **Entropia cruzada** (softmax + NLL de uma vez): para logits $z$ e rótulo $y$,

$$
\frac{\partial L}{\partial z_i} = \frac{1}{n}\left(\text{softmax}(z)_i - \mathbb{1}[i = y]\right)
$$

  Em código: `dlogits = softmax(logits); dlogits[range(n), Yb] -= 1; dlogits /= n`. O significado: em cada exemplo, o gradiente "empurra" para baixo as probabilidades dos erros e para cima a do rótulo correto, e soma zero ao longo da linha.

- **BatchNorm** (com $\hat{x}$ o normalizado e $n$ o tamanho do lote): o gradiente em relação à pré-ativação é

$$
\frac{\partial L}{\partial x} = \frac{\gamma}{n \sqrt{\sigma^2 + \epsilon}} \left( n\,\partial y - \sum \partial y - \frac{n}{n-1}\,\hat{x} \sum (\partial y \cdot \hat{x}) \right)
$$

  que no notebook é uma única linha de código. O resultado bate com o do PyTorch até erros da ordem de $10^{-9}$ (não é *bit-exact*, porque a ordem das operações em ponto flutuante difere).

Por fim, o exercício final treina a rede inteira com o backward escrito à mão (sob `torch.no_grad()`), chegando ao mesmo desempenho do treino com autograd.

### Detalhes da etapa 4 (o raciocínio por trás do "ninja")

**Por que fazer à mão.** O autor chama o backprop de **abstração com vazamento**: ele não faz a rede funcionar "magicamente", e quem não entende os detalhes se machuca. Exemplos: caudas planas de `tanh` e ReLU que matam gradientes, neurônios mortos, e um trecho de código real encontrado na internet que tenta limitar a *perda* em um valor máximo mas, sem querer, **zera o gradiente dos exemplos extremos** (cortar a perda de um outlier faz seu gradiente ser zero, e o outlier passa a ser ignorado; o que se queria era limitar o *gradiente*). O micrograd cobria escalares; aqui o exercício é o backprop **no nível de tensores**. Nota histórica: cerca de dez anos antes, escrever o backward manualmente era o padrão (o autor mostra seu código de 2010 em MATLAB/Python, com um tensor próprio); hoje ninguém faz isso fora do exercício.

**Estrutura da prática.** A mesma MLP de 2 camadas com BatchNorm, com a perda desmembrada em muitos passos intermediários (`logit_maxes`, `norm_logits`, `counts`, `counts_sum`, `counts_sum_inv`, `probs`, `logprobs`...), todos com `retain_grad()`, e uma função `cmp` que compara o gradiente calculado à mão com `.grad` do PyTorch: igualdade exata, `torch.allclose` e a diferença máxima. Nesse exercício os vieses são inicializados com **números pequenos aleatórios** em vez de zero, porque zeros podem simplificar tanto os gradientes que um erro de implementação passa despercebido. Os quatro exercícios: (1) backprop em todos os átomos; (2) fórmula fechada para a entropia cruzada; (3) fórmula fechada para o BatchNorm; (4) juntar tudo e treinar sem `loss.backward()`.

**Passo a passo do exercício 1 (cada linha de código dá uma lição).**

1. **`logprobs[range(n), Yb]` → `dlogprobs`.** Pluck de 32 de 32×27 valores, depois `-mean`. Como a perda é $-\tfrac{1}{n}\sum$ desses valores, a derivada é $-1/n$ nas posições escolhidas e **zero em todas as demais** (não participaram da perda). Em código: `zeros_like(logprobs)` e `dlogprobs[range(n), Yb] = -1.0/n`.
2. **`log` → `dprobs`.** $\partial\log x = 1/x$, vezes o gradiente que chega: `dprobs = (1.0/probs) * dlogprobs`. Intuição: se a probabilidade do caractere certo está baixa, $1/p$ é grande e **amplifica o gradiente dos exemplos mal previstos**.
3. **`probs = counts * counts_sum_inv`.** Aqui há uma multiplicação com **broadcasting implícito**: `counts` é 32×27 e `counts_sum_inv` é 32×1. O autor insiste: isso são **duas operações** (replicação da coluna e multiplicação). Para voltar pela replicação, **soma-se** (com `keepdim=True` para preservar a forma): `dcounts_sum_inv = (counts * dprobs).sum(1, keepdim=True)`. Uma variável usada várias vezes tem os gradientes **somados** (como no micrograd, quando um nó alimenta dois ramos). Já `dcounts = counts_sum_inv * dprobs` (broadcast cuida da replicação), mas é só a **primeira contribuição**: `counts` também alimenta `counts_sum`, então o gradiente final só aparece mais tarde, com `+=`.
4. **`counts_sum_inv = counts_sum ** -1`**: a derivada de $x^{-1}$ é $-x^{-2}$; o autor usa `**-1` em vez de `1/x` porque disse ter achado um problema no backward da divisão do PyTorch.
5. **`counts_sum = counts.sum(1, keepdim=True)`.** Dualidade: a soma na ida vira **replicação** na volta: `dcounts += torch.ones_like(counts) * dcounts_sum` (o broadcasting faz a replicação).
6. **`norm_logits = logits - logit_maxes`** (também com broadcasting de uma coluna): `dlogits = dnorm_logits.clone()` e `dlogit_maxes = (-dnorm_logits).sum(1, keepdim=True)`; ainda falta a segunda contribuição para `logits`, pela operação do máximo.
7. **O gradiente de `logit_maxes` deve ser (quase) zero**, porque somar a mesma constante a uma linha de logits não muda o softmax e, portanto, não muda a perda. Ele aparece com valores da ordem de $10^{-9}$ (ruído de ponto flutuante). O máximo só existe por estabilidade numérica, e mesmo desmembrando tudo em átomos o resultado é consistente com isso.
8. **`logits.max(1, keepdim=True)`.** O backward "espalha" (scatter) `dlogit_maxes` apenas na posição do máximo de cada linha: `dlogits += F.one_hot(logits.max(1).indices, num_classes=27) * dlogit_maxes`.
9. **`logits = h @ W2 + b2`.** Em vez de decorar fórmulas de multiplicação de matrizes, o autor usa a **regra dos formatos**: `dh` tem o formato de `h` (32×64) e só há um jeito de obtê-lo a partir de `dlogits` (32×27) e `W2` (64×27): `dlogits @ W2.T`. Do mesmo modo, `dW2 = h.T @ dlogits` (64×27) e `db2 = dlogits.sum(0)` (eliminar a dimensão do lote). O autor também mostra a dedução: ao escrever a multiplicação de matrizes 2×2 por extenso, a derivada em cada $a_{ij}$ sai como uma multiplicação de matrizes com a transposta.
10. **`h = tanh(hpreact)`.** $\partial\tanh = 1 - t^2$ (o Wolfram devolve a secante hiperbólica ao quadrado, que não ajuda): `dhpreact = (1.0 - h**2) * dh`.
11. **Camada de BatchNorm, passo a passo.** `bngain` e `bnbias` têm forma 1×64 enquanto `hpreact` tem 32×64: `dbngain = (bnraw * dhpreact).sum(0, keepdim=True)`, `dbnraw = bngain * dhpreact` (broadcast), `dbnbias = dhpreact.sum(0, keepdim=True)`. Daí para trás: `bnraw = bndiff * bnvar_inv`, `bnvar_inv = (bnvar + eps)**-0.5` (derivada $-\tfrac12 (x+\varepsilon)^{-3/2}$), `bnvar = 1/(n-1) * (bndiff**2).sum(0)` (replicação via `ones_like`, escala $1/(n-1)$), `bndiff2 = bndiff**2` (derivada $2\,\text{bndiff}$, com `+=` porque `bndiff` já tinha um ramo), `bndiff = hprebn - bnmeani` (aqui o gradiente é copiado para `hprebn` e, com sinal negativo, somado em linha para `bnmeani`), `bnmeani = 1/n * hprebn.sum(0)` (`+= ones_like * dbnmeani / n`).
12. **Camada linear 1.** Os mesmos truques de formato: `dembcat = dhprebn @ W1.T`, `dW1 = embcat.T @ dhprebn`, `db1 = dhprebn.sum(0)`.
13. **`embcat = emb.view(n, -1)`.** O backward de um `view` é só re-interpretar a forma: `demb = dembcat.view(emb.shape)`.
14. **`emb = C[Xb]`.** Para cada posição do lote e do contexto, **deposita-se** o gradiente na linha de `C` de onde ele veio, somando quando o mesmo caractere aparece várias vezes (um laço duplo `for k, for j` com `dC[ix] += demb[k, j]`; o autor não conhece uma versão vetorizada melhor).

**Correção de Bessel.** O autor normaliza a variância por $1/(n-1)$ (estimador não enviesado), e não por $1/n$ como no artigo. No artigo, o treino usa a versão enviesada ($1/n$), mas a inferência calibra a variância móvel com a não enviesada ($n-1$): há um **descompasso entre treino e teste**. A documentação do `BatchNorm1d` do PyTorch diz usar a versão enviesada, o que ele considera impreciso. Ele considera o descompasso um *bug* e não há opção para escolher a mesma versão nos dois modos; o efeito é menor com lotes maiores. Aqui usa-se $n-1$ de forma consistente.

**Exercício 2: gradiente fechado da entropia cruzada.** Escreve-se $p_i = \dfrac{e^{l_i}}{\sum_j e^{l_j}}$ e a perda de um exemplo $-\ln p_y$. Derivando e separando os casos $i = y$ e $i \neq y$, os termos se cancelam e sobra

$$\frac{\partial L}{\partial l_i} = p_i - \mathbb{1}[i = y].$$

Para o lote, divide-se por $n$ por causa da média: `dlogits = F.softmax(logits, 1); dlogits[range(n), Yb] -= 1; dlogits /= n`. A diferença máxima para o PyTorch fica em torno de $5\times 10^{-9}$ (ruído de ponto flutuante). **Interpretação**: cada linha de `dlogits` soma **zero**, funcionando como forças de **puxar para baixo** as probabilidades dos caracteres errados e **para cima** a do correto, em quantidades iguais; a força é proporcional ao erro. Se a rede já previsse tudo certo, a linha seria zero. O autor compara a rede a um grande sistema de polias: cada atualização "puxa" os parâmetros na direção desejada.

**Exercício 3: BatchNorm em fórmula fechada.** A ordem sugerida é percorrer o grafo de trás para frente: $\hat{x}$, depois $\sigma^2$, depois $\mu$, depois $x$ (como numa ordenação topológica do micrograd, mas com símbolos no papel). Detalhe importante: $\hat{x}$, $x$, $y$ são vetores (muitos nós), e $\mu$, $\sigma^2$ são **escalares**, com grande fan-out, por isso aparecem somas sobre $i$. O resultado simplificado é uma única expressão vetorizada em `dhprebn` que usa `dhpreact`, `bngain`, `bnvar_inv`, `bnraw`, e **funciona em paralelo para as 64 colunas**, com somas que fazem broadcast corretamente. A fórmula é difícil de obter, mas fácil de verificar (confere com o PyTorch).

**Exercício 4: tudo junto.** Colocam-se no laço de treino os pedaços já derivados: entropia cruzada fechada, camada 2, `tanh`, BatchNorm fechado, camada 1 e embedding, em cerca de 20 linhas; remove-se `loss.backward()`; a atualização passa a ser `p.data += -lr * grad` com os gradientes manuais (alinhados à lista de parâmetros e iterados com `zip`), e o bloco inteiro roda em `torch.no_grad()`. A perda final é praticamente a mesma de antes (os gradientes são iguais, a menos de ruído de $10^{-9}$), mas agora **com visibilidade total** do que acontece. Para lembrar: a exceção em dificuldade é o backward do BatchNorm; o restante é "cerca de três linhas por camada".


## Etapa 5: uma rede hierárquica (estilo WaveNet)

Em vez de achatar todo o contexto numa camada só (que "esmaga" tudo de uma vez), funde-se o contexto **em pares, progressivamente**: 8 caracteres viram 4 pares, depois 2 grupos, depois 1. É uma estrutura em árvore, como o WaveNet (DeepMind, 2016); o WaveNet original implementa essa mesma hierarquia de modo eficiente com **convoluções causais dilatadas**, que não aparecem no notebook.

Para isso as camadas ganham a forma dos módulos do `torch.nn`:

- `Embedding(vocab, n_embd)`: tabela de consulta;
- `FlattenConsecutive(n)`: remodela `(B, T, C)` em `(B, T/n, C*n)`, juntando `n` posições consecutivas (e remove a dimensão se sobrar 1);
- `Linear`, `BatchNorm1d`, `Tanh` como antes;
- `Sequential`: aplica as camadas em ordem.

!!! warning "Bug sutil de BatchNorm em 3D"
    Com entradas de forma `(B, T, C)`, a BatchNorm deve calcular média e variância sobre as dimensões `(0, 1)` (todos os exemplos **e** todas as posições), uma estatística por canal. Se calcular só sobre a dimensão 0, obtém-se `T` médias por canal e a rede treina, mas pior. No notebook, corrigir isso melhorou o resultado.

Resumo dos experimentos (perdas de treino/validação):

| Mudança | Parâmetros | Treino | Validação |
|---|---|---|---|
| MLP original, contexto 3 | 12 mil | 2,058 | 2,105 |
| Contexto 3 → 8 | 22 mil | 1,918 | 2,027 |
| Camada plana → hierárquica | 22 mil | 1,941 | 2,029 |
| Corrigir o bug da BatchNorm | 22 mil | 1,912 | 2,022 |
| Aumentar a rede (embedding 24, escondida 128) | 76 mil | 1,769 | 1,993 |

Leitura dos números: o ganho principal veio de **olhar mais contexto**; a hierarquia sozinha mal moveu a perda (sua vantagem é eficiência quando as redes ficam grandes); e o desenvolvimento de redes no dia a dia é, em boa parte, controle da forma dos tensores e leitura de documentação.

### Detalhes da etapa 5 (o raciocínio por trás da rede hierárquica)

**Ponto de partida.** O código vem da etapa 3 (a etapa 4 foi um desvio, o exercício de backprop manual). Contexto de 3 caracteres, ~182 mil exemplos, ~12 mil parâmetros, validação **2,10** e treino 2,05 (pouca diferença, então não há sobreajuste forte e escalar o modelo deve ajudar). O autor lista de novo por que o BatchNorm é "esquisito": tem **estado** (médias e variâncias móveis, treinadas fora do backprop), comporta-se de forma diferente em treino e avaliação, e **acopla os exemplos do lote**. Estado é perigoso, e o vídeo dá um exemplo prático logo adiante.

**Gráfico de perda mais legível.** A perda por passo (lista de floats com 32 exemplos por lote) é ruidosa. Truque: `torch.tensor(lossi).view(-1, 1000).mean(1)` agrupa 1000 passos consecutivos em linhas e tira a média por linha, produzindo uma curva suave de 200 pontos, e mostra claramente o efeito do decaimento da taxa de aprendizado, que "retira energia" do sistema e deixa a otimização assentar.

**Refatoração para módulos do estilo PyTorch.**

- `Embedding(num_embeddings, dim)`: guarda `weight` (antes a matriz `C`) e faz a indexação.
- `Flatten`: reorganiza o tensor com `view` (concatenação "gratuita").
- `Sequential(layers)`: contêiner que passa a entrada pelas camadas em ordem; `parameters()` junta os parâmetros dos filhos. Com isso o modelo vira `model = Sequential([...])`, o passo à frente é `logits = model(Xb)`, e a amostragem chama o modelo no contexto.
- Todos esses módulos existem em `torch.nn` com a mesma ideia (a versão do PyTorch aceita mais argumentos).

**Um bug causado por estado.** Depois de reescrever, a amostragem produziu lixo. Causa: o modelo foi recriado e **ficou em modo de treino**. Passar **um único exemplo** por um BatchNorm em modo de treino estima a variância a partir de um só número, e a variância de um número não é definida (resulta em `nan`), contaminando todo o resto. O erro nem aparece na perda (que foi calculada no modo certo) e só aparece na amostragem. Lição: **sempre colocar `training = False` nas camadas antes de avaliar ou gerar**, e desconfiar de camadas com estado.

**Passo 1: simplesmente aumentar o contexto.** Mudar `block_size` de 3 para 8, sem mexer na arquitetura (o número de parâmetros sobe cerca de 10 mil porque a primeira camada linear agora recebe 80 entradas): a validação cai de **2,10 para 2,02**, e os nomes melhoram qualitativamente. Mas a rede esmaga toda a informação logo na primeira camada, o que é um desperdício.

**A ideia do WaveNet (DeepMind, 2016).** É também um modelo autorregressivo (originalmente de áudio) que prevê o próximo elemento, mas **funde a informação progressivamente**, em árvore: dois caracteres viram uma representação de bigrama, dois bigramas viram uma de 4-grama, dois 4-gramas viram uma de 8-grama, e assim por diante. No artigo isso é descrito como pilha de **convoluções causais dilatadas**, mas o autor ressalta que isso é só um **detalhe de implementação para ganhar eficiência**; a ideia é a fusão progressiva. A rede aqui implementa só essa estrutura em árvore, sem as camadas com *gating*, nem as conexões residuais e de salto do artigo original.

**Como implementar: multiplicação de matrizes funciona em tensores de mais dimensões.** `@` opera apenas na **última** dimensão; as anteriores são tratadas como dimensões de lote. Assim, uma entrada $(4, 5, 80)$ vezes $(80, 200)$ dá $(4, 5, 200)$. Isso permite, em vez de achatar os 8 caracteres em 80 números, agrupá-los de dois em dois: a forma $(4, 8, 10)$ vira $(4, 4, 20)$ (quatro grupos de dois caracteres, cada um com 20 números), e a camada linear passa a esperar **20** entradas e processa os quatro grupos **em paralelo** como uma dimensão de lote adicional.

**Implementação do `FlattenConsecutive(n)`.** Dado $x$ de forma $(B, T, C)$, devolve `x.view(B, T // n, C * n)`. Duas ressalvas: o autor prefere ser explícito (`T // n`) em vez de usar `-1`, para que erros de forma apareçam; e, se o resultado tiver uma dimensão espúria de tamanho 1 (`x.shape[1] == 1`), usa `x.squeeze(1)` para voltar a uma saída 2D, como antes. Também deu outro nome (em vez de `Flatten`) porque `torch.nn.Flatten` tem argumentos diferentes. Equivalência verificada: `view` produz exatamente o mesmo resultado que **concatenar explicitamente** os embeddings das posições pares e ímpares (`emb[:, ::2, :]` e `emb[:, 1::2, :]`).

**A rede hierárquica.** `Embedding → FlattenConsecutive(2) → Linear → BatchNorm → Tanh` repetido três vezes (as camadas seguintes esperam `n_hidden * 2` entradas), e uma linear final para os logits. As formas ao longo da rede, para um lote de 4: $(4,8,10) \to (4,4,20) \to (4,4,200) \to (4,2,400) \to (4,2,200) \to (4,400) \to (4,200) \to (4,27)$. Com `n_hidden = 68`, o total de parâmetros é ~22 mil, igual ao modelo anterior, para comparar **com a mesma capacidade**. Resultado inicial: validação **2,029**, contra 2,027 do modelo plano; sem ganho ainda, mas a arquitetura mal foi ajustada (alocação de canais, dimensão do embedding etc.).

**Bug no BatchNorm com entrada 3D.** O BatchNorm foi escrito para entrada 2D $(N, D)$ e reduzia a média só sobre `dim=0`. Com entrada $(32, 4, 68)$, ele **não dava erro** (o broadcasting resolve), mas estava mantendo médias e variâncias de forma $(1, 4, 68)$, ou seja, **estatísticas separadas para cada uma das 4 posições**, estimadas com apenas 32 números cada, em vez de 68 canais estimados com $32 \times 4$ números. A correção: reduzir sobre as duas primeiras dimensões, `dim = 0` se `x.ndim == 2`, `dim = (0, 1)` se `x.ndim == 3`, e erro caso contrário (`torch.mean` aceita tupla de dimensões); a média móvel passa a ter forma $(1, 1, 68)$. A validação vai de 2,029 para **2,022**: pequeno e talvez estatisticamente insignificante, mas esperado, porque cada estimativa tem agora 4× mais amostras e fica mais estável. Nota: o `BatchNorm1d` do PyTorch assume entrada 3D como $(N, C, L)$ (canais na dimensão do meio, reduz sobre 0 e 2), enquanto aqui os canais ficam por último, $(N, L, C)$; o autor prefere assim e mantém.

**Escalando.** Subindo o embedding para 24 dimensões e aumentando as unidades ocultas (mesma arquitetura): **~76 mil parâmetros, validação 1,993**, passando abaixo de 2,0, mas o treino já demora e **falta uma estrutura experimental** (um "harness"): tudo é tentativa e erro, olhando só a perda de treino. Em prática real se montam scripts com argumentos, muitas execuções e buscas de hiperparâmetros olhando perda de treino e de validação ao mesmo tempo. A progressão total foi de 2,10 para ~1,99; o autor convida a superar 1,993 (por exemplo, com outra alocação de canais, outra dimensão de embedding, ou até uma MLP plana de uma camada, grande o suficiente: não é óbvio que a hierárquica ganhe, e seria "embaraçoso" se perdesse).

**Relação com convoluções.** Um nome como "deandre" (7 letras) gera 8 exemplos independentes. O que implementamos calcula uma única "árvore" (a estrutura destacada em preto no diagrama do artigo) por exemplo, e para os 8 exemplos seria preciso chamar o modelo 8 vezes. Uma **convolução** é o mesmo modelo, mas **deslizando** um filtro linear pela sequência: o laço `for` passa a ficar dentro dos kernels CUDA e, além disso, **reutiliza** valores intermediários (o filho direito de um nó é o filho esquerdo do vizinho, calculado uma vez só). Ou seja, a convolução é só **eficiência**, não muda o modelo. Isso será o assunto de um vídeo futuro, junto com conexões residuais e de salto, RNNs, LSTMs, GRUs e Transformers.

**Notas de processo (reflexões do autor).** (1) Ele reimplementou `torch.nn` sobre `torch.Tensor`, então daqui em diante se pode usar `torch.nn` diretamente. (2) Muito do tempo vai para **ler a documentação** (que ele diz ser incompleta ou até incorreta) e para **malabarismos com formas** (NCL ou NLC, `permute`, `view`). (3) Fluxo típico: prototipar no Jupyter para acertar as formas e depois copiar para o repositório (VS Code) e disparar os experimentos de lá.


## O que isto prepara

- A cabeça `Embedding → camadas → logits → entropia cruzada` é exatamente a de um LLM; o [Transformer](transformer-gpt-nanogpt.md) troca o miolo por atenção.
- O vocabulário de caracteres será substituído por [subpalavras via BPE](tokenizacao-bpe.md).
- Os diagnósticos (histogramas de ativação e razão atualização/dado) são a primeira ferramenta quando um treino não se comporta.
