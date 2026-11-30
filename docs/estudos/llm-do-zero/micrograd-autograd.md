# AUTOGRAD DO ZERO (MICROGRAD)

O micrograd é um motor de diferenciação automática com cerca de 100 linhas, mais uma biblioteca de redes neurais de cerca de 50 linhas por cima. Ele opera só sobre **escalares**: cada neurônio é decomposto em somas e multiplicações individuais. É lento, mas é suficiente para treinar uma rede de verdade, e mostra que backpropagation não tem mistério além da regra da cadeia aplicada a um grafo.

## Derivada como inclinação

Tudo parte da definição numérica de derivada. Para $f(x) = 3x^2 - 4x + 5$, a inclinação em um ponto é

$$
\frac{f(x+h) - f(x)}{h}, \quad h \to 0
$$

e pode ser medida com $h$ pequeno (por exemplo $10^{-6}$). Em $x = 2/3$ a inclinação é praticamente zero, o fundo da parábola. Para uma função de várias variáveis, como $d = a \cdot b + c$ com $a=2$, $b=-3$, $c=10$, a derivada em relação a cada entrada é medida mexendo só nela:

- aumentar $c$ de um pouquinho aumenta $d$ na mesma proporção, então $\partial d / \partial c = 1$;
- aumentar $a$ muda $d$ por $b$, então $\partial d / \partial a = b = -3$;
- aumentar $b$ muda $d$ por $a$, então $\partial d / \partial b = a = 2$.

Essa verificação numérica é o jeito de testar qualquer gradiente calculado à mão: se a conta analítica e a diferença finita discordam, a conta está errada.

## O objeto `Value`

Cada número é embrulhado numa classe que guarda quatro coisas:

| Campo | O que guarda |
|---|---|
| `data` | o valor escalar |
| `grad` | a derivada da saída final em relação a este valor (começa em 0) |
| `_prev` | o conjunto de nós que o produziram (os "filhos" no grafo) |
| `_backward` | uma função que, dado `out.grad`, propaga gradiente para os `_prev` |

Cada operação cria um nó novo e, no momento da criação, define seu `_backward` local. A regra de cada operação é a derivada local multiplicada pelo gradiente que chega:

| Operação | Gradiente propagado |
|---|---|
| $c = a + b$ | $a.grad \mathrel{+}= c.grad$ e $b.grad \mathrel{+}= c.grad$ (a soma só "distribui") |
| $c = a \cdot b$ | $a.grad \mathrel{+}= b.data \cdot c.grad$ e $b.grad \mathrel{+}= a.data \cdot c.grad$ |
| $c = a^k$ | $a.grad \mathrel{+}= k \cdot a.data^{k-1} \cdot c.grad$ |
| $c = \tanh(a)$ | $a.grad \mathrel{+}= (1 - c.data^2) \cdot c.grad$ |
| $c = e^a$ | $a.grad \mathrel{+}= c.data \cdot c.grad$ |
| $c = \text{ReLU}(a)$ | $a.grad \mathrel{+}= (c.data > 0) \cdot c.grad$ |

Divisão, subtração e negação não precisam de regra própria: $a/b = a \cdot b^{-1}$, $a - b = a + (-b)$, $-a = a \cdot (-1)$. Inclusive, $\tanh$ pode ser reescrita com $\exp$, soma, subtração e divisão e dá exatamente o mesmo gradiente, o que prova que o motor só precisa de um conjunto pequeno de operações primitivas.

!!! warning "O `+=` é essencial"
    O gradiente **acumula**. Se um valor é usado em mais de um lugar (como em `b = a + a`, ou em $f = (a b)(a + b)$ onde $a$ aparece em dois caminhos), o gradiente dele é a **soma** das contribuições de cada caminho. Usar `=` em vez de `+=` perde contribuições e produz gradientes errados; o notebook original tem justamente um comentário corrigindo esse erro numa operação (`exp`).

## Backward: ordenação topológica

Para propagar do fim para o começo, cada nó só pode rodar o seu `_backward` depois que **todos** os nós que dependem dele já rodaram. Isso é uma ordenação topológica do grafo (busca em profundidade que acrescenta o nó depois de visitar os filhos):

1. construir a lista topológica a partir da saída;
2. definir `saida.grad = 1` (a derivada de $L$ em relação a $L$);
3. percorrer a lista **ao contrário** chamando `_backward()` em cada nó.

O sinal do gradiente informa a direção: para **diminuir** a perda, move-se cada parâmetro no sentido oposto ao gradiente, $p \leftarrow p - \eta \cdot p.grad$. Se, ao contrário, o objetivo fosse aumentar o valor, soma-se.

## Neurônio, camada e MLP

Com o motor pronto, a biblioteca de redes é trivial:

- **Neuron(nin)**: `nin` pesos e um viés iniciais sorteados em $[-1, 1]$; a saída é $\tanh\left(\sum_i w_i x_i + b\right)$ (a versão final do repositório usa ReLU opcionalmente).
- **Layer(nin, nout)**: uma lista de neurônios que recebem a mesma entrada.
- **MLP(nin, [n1, n2, ...])**: uma sequência de camadas; `parameters()` junta todos os pesos para o laço de otimização.

## Laço de treino (o ciclo que nunca muda)

```python
for k in range(passos):
    # forward
    ypred = [mlp(x) for x in xs]
    loss = sum((yout - ygt)**2 for ygt, yout in zip(ys, ypred))
    # backward
    for p in mlp.parameters():
        p.grad = 0.0          # zerar antes de acumular!
    loss.backward()
    # atualização (gradiente descendente)
    for p in mlp.parameters():
        p.data += -taxa * p.grad
```

!!! warning "Esquecer de zerar o gradiente"
    Como o gradiente acumula, não zerar `grad` antes de cada `backward()` soma gradientes de passos diferentes. É um dos bugs mais comuns de quem treina redes à mão; em PyTorch, é o motivo de `optimizer.zero_grad()` (ou `p.grad = None`) existir.

No demo do repositório, uma rede de 2 camadas escondidas de 16 neurônios, com perda *max-margin* (SVM) e SGD, separa o conjunto "luas" (*moons*) em classificação binária.

## Conferindo contra o PyTorch

Os testes do repositório usam o PyTorch como referência para verificar os gradientes calculados. No notebook, o mesmo neurônio é refeito com tensores `requires_grad=True` em precisão dupla (para evitar ruído numérico) e `x.grad`, `w.grad` etc. são comparados com os do micrograd. O mesmo vale como método de depuração para qualquer implementação manual de gradiente: sempre ter uma referência que se sabe estar certa.

## Intuições que a aula acrescenta

### O que o motor faz e o que não faz

- **Backpropagation não "sabe" de redes neurais.** Ela só diz como a saída de uma expressão matemática arbitrária reage a cada entrada; uma rede neural é apenas uma classe particular de expressão (entradas, pesos e a saída, que é a predição ou a perda).
- **Escalares são só pedagógicos.** Em produção empacotam-se escalares em **tensores** (arrays n-dimensionais) para aproveitar o paralelismo do hardware; "a matemática não muda, é só eficiência". O motor inteiro tem ~100 linhas e a biblioteca de redes ~50, e o argumento é que isso é tudo o que existe de essencial no treino de redes.
- **Derivar à mão não escala.** Ninguém escreve a expressão simbólica da derivada de uma rede (seriam dezenas de milhares de termos); usa-se a definição numérica e a regra da cadeia aplicada localmente.

### Derivada: o que ela diz

Aumentar um pouco uma entrada e olhar a resposta da saída, dividido pelo passo, é a inclinação (subida sobre percurso). Pontos de checagem usados: para $f(x) = 3x^2 - 4x + 5$, a inclinação em $x=3$ é 14 (a conta $6x - 4$), em $x=-3$ é $-22$ (negativa, a função desce quando $x$ sobe), e em $x=2/3$ é zero. Cuidado com passos pequenos demais: em ponto flutuante há perda de precisão, então o passo não pode tender a zero na prática.

Para o exemplo $L = (a \cdot b + c) \cdot f$ com $a = 2$, $b = -3$, $c = 10$, $f = -2$ (de modo que $e = ab = -6$, $d = e + c = 4$ e $L = -8$), os gradientes que a aula deriva à mão e confere numericamente são:

| Nó | Gradiente $\partial L / \partial \cdot$ | Como se obtém |
|---|---|---|
| $L$ | $1$ | caso base |
| $f$ | $4$ | vale $d$ (o outro fator) |
| $d$ | $-2$ | vale $f$ (o outro fator) |
| $c$ e $e$ | $-2$ cada | a soma só repassa o gradiente |
| $a$ | $6$ | $\partial L / \partial e \cdot b = -2 \cdot -3$ |
| $b$ | $-4$ | $\partial L / \partial e \cdot a = -2 \cdot 2$ |

!!! tip "A regra da cadeia como multiplicação de taxas"
    Se um carro anda 2× mais rápido que uma bicicleta e a bicicleta 4× mais que um pedestre, o carro anda $2 \times 4 = 8$× mais rápido que o pedestre. É isso que a regra da cadeia diz: para derivar através de uma composição, **multiplicam-se as taxas de variação**. Cada nó só conhece sua derivada **local** (um nó de soma sabe que $\partial d/\partial c = 1$, sem saber nada do grafo em que está inserido), e o gradiente global é a derivada local multiplicada pelo gradiente que chegou.

Duas consequências práticas da tabela:

- um nó de **soma distribui** o gradiente igualmente a todos os filhos;
- um nó de **multiplicação** manda a cada filho o gradiente de saída vezes o valor do **outro** filho. Se uma entrada vale zero, o gradiente do peso associado é zero: mexer nesse peso não muda a saída, e zero é a resposta certa.

### Um passo de otimização à mão

Para fazer $L$ **subir**, move-se cada entrada folha no sentido do gradiente (por um passo pequeno); refazer o forward mostra $L$ passando de $-8$ para cerca de $-7$. Essa é a essência de uma atualização de otimizador: o gradiente é uma bússola local.

### Gradient check

Sempre que se deriva à mão, confere-se com a diferença finita: aumentar a variável de $h$, recalcular a saída e comparar $(L_2 - L_1)/h$ com o gradiente analítico. É a verificação que a aula repete a cada nó, e que serve de rede de segurança para qualquer backward manual.

### O neurônio e a escolha de $\tanh$

Um neurônio recebe entradas $x_i$, multiplica cada uma por um peso (sinapse) $w_i$, soma um **viés** (a "propensão a disparar" do neurônio, independente da entrada) e passa o total por uma função de ativação que "amassa" o valor. $\tanh$ leva $0$ a $0$ e satura suavemente em $+1$ e $-1$. No exemplo, o viés é $6{,}8813735870195432$ de propósito: com ele a saída é $0{,}7071$ e o gradiente local $1 - o^2$ dá exatamente $0{,}5$, o que deixa todos os gradientes legíveis ($x_1$: $-1{,}5$; $w_1$: $1{,}0$; $x_2$: $0{,}5$; $w_2$: $0$, porque $x_2 = 0$).

!!! note "O nível de abstração das operações é uma escolha"
    $\tanh$ não é uma operação "atômica": pode-se implementá-la como nó único (sabendo sua derivada $1 - t^2$) ou decompô-la em exponenciação, soma, subtração e divisão. As duas formas dão **exatamente os mesmos** valores e gradientes. O que importa é saber o forward e a derivada local de cada pedaço; quão composta a operação é, é decisão de quem projeta. Isso é o que permite ao PyTorch ter um `backward` por função "Lego" e a você registrar novas funções.

Detalhes de Python que aparecem na construção: sobrecarregar `__add__` e `__mul__`; embrulhar constantes (`a + 1`) em `Value`; definir `__radd__`/`__rmul__` para que `2 * a` funcione (o Python tenta `2.__mul__(a)`, falha e cai no "fallback" refletido, que troca a ordem dos operandos); implementar potência com expoente constante (regra $n x^{n-1}$) e, com ela, divisão como multiplicação por potência $-1$, e subtração como soma da negação.

## Treinando uma rede à mão (o demo da aula)

**Arquitetura**: MLP com entrada de 3 dimensões, duas camadas escondidas de 4 neurônios e 1 saída; são $(3 \cdot 4 + 4) + (4 \cdot 4 + 4) + (4 \cdot 1 + 1) = 41$ parâmetros. A rede é construída em classes que imitam a API do PyTorch (`Neuron`, `Layer`, `MLP`, com `parameters()` e `__call__`), e uma camada é só uma lista de neurônios avaliados de forma independente sobre a mesma entrada.

**Dados**: 4 exemplos com alvos $+1, -1, -1, +1$ (um classificador binário minúsculo). Na inicialização as predições ficam em torno de 0,8 a 0,9 para todos (longe dos $-1$), e é isso que a perda precisa medir.

**Perda**: erro quadrático médio (soma de $(y_{\text{pred}} - y_{\text{alvo}})^2$). Elevar ao quadrado descarta o sinal e só zera quando a predição é exatamente o alvo; a perda inicial no exemplo é cerca de 7,1. O gradiente dos pesos em relação à perda é então calculado com um único `loss.backward()`, que atravessa todos os quatro forwards do grafo (um grafo enorme só para 4 exemplos), e os gradientes nos **dados de entrada** existem, mas são inúteis: a entrada é fixa e só os pesos e vieses são mudados.

**Sinal do passo**: o gradiente aponta para onde a perda **aumenta**; para minimizá-la, o passo é $p \leftarrow p - \eta \cdot p.grad$ (o sinal negativo é um erro típico de esquecer).

**Taxa de aprendizado**: com $\eta$ muito baixo converge devagar; com $\eta$ alto demais a perda "estoura" (o gradiente só conhece a vizinhança local da superfície de perda, e um passo longo cai numa região completamente diferente). No demo, um passo grande demais fez a perda explodir brevemente e depois cair a valores absurdamente baixos, o que mostra que acertar a taxa é "uma arte sutil" no gradiente descendente simples.

**O bug do `zero_grad`**: a primeira versão do laço de treino não zerava os gradientes antes de cada `backward()`. Como cada operação faz `+=`, os gradientes se acumulavam entre os passos. O treino "funcionou" só porque o problema é trivial: o acúmulo virou um passo gigante disfarçado. Corrigido o bug, a descida fica mais lenta e controlada. É o erro nº 3 da lista de "erros mais comuns de redes neurais" do autor ("esquecer de zerar o gradiente antes do backward"), e mostra por que um bug pode passar despercebido em problemas simples e arruinar problemas reais.

**Recapitulação da aula**: uma rede neural é uma expressão matemática simples cujas entradas são dados e pesos; uma **função de perda** mede a qualidade das predições (baixa quando as predições batem com os alvos); o backpropagation dá o gradiente de cada parâmetro; e o **gradiente descendente** repete "forward, backward, atualiza" até a perda cair. Um GPT usa exatamente os mesmos princípios, com bilhões de parâmetros, prevendo a próxima palavra, trocando o erro quadrático por **entropia cruzada** e o SGD simples por variantes.

### O repositório real, e o PyTorch

- `engine.py` do repositório usa **ReLU** em vez de $\tanh$ (equivalentes para MLPs pequenos; $\tanh$ foi usada na aula por ser mais suave e exercitar mais as derivadas locais).
- `nn.py` tem uma classe base `Module` com `zero_grad()` e `parameters()`, espelhando `torch.nn.Module`.
- O `test` compara o micrograd com o PyTorch em expressões mais ou menos complexas.
- O demo de classificação (pontos vermelhos e azuis em 2D) usa **lotes** (*batches*: subconjuntos aleatórios, em vez de passar todos os exemplos a cada passo), perda de **margem máxima**, **regularização L2** (controla overfitting) e **decaimento da taxa de aprendizado** (alta no começo, baixa no fim para os detalhes finos).
- No PyTorch tudo é tensor; `requires_grad=True` precisa ser pedido explicitamente nas folhas (por padrão é falso, por eficiência), o tipo padrão é `float32` (por isso se converte para `double`, como o Python) e `.item()` extrai o número de um tensor de um só elemento. O resultado do neurônio da aula (saída $0{,}7071$ e gradientes $0{,}5$; $0$; $-1{,}5$; $1$) é idêntico.
- Encontrar a derivada de $\tanh$ no código do PyTorch é difícil (a biblioteca tem milhares de ocorrências); ela está em kernels de CPU e CUDA, e a linha equivalente é a mesma $(1 - b^2) \cdot grad$. A moral: bibliotecas de produção são feitas para serem usadas, não lidas, e por isso o micrograd é didático. Para estender o PyTorch, basta subclassear `torch.autograd.Function` e fornecer `forward` e `backward`.

## Melhoria posterior: gradientes locais no forward

A versão atual do README aponta uma variante mais eficiente do motor (usada no [microgpt](microgpt.md)): em vez de uma closure `_backward` por operação, cada nó guarda no momento do forward as **derivadas locais** em relação aos filhos. O `backward()` então só multiplica as derivadas locais pelo gradiente que chega, percorrendo o grafo em ordem topológica reversa.

## Ligação com o que vem depois

- No [makemore](makemore.md) o mesmo raciocínio passa de escalares para **tensores**: o gradiente de um produto de matrizes $C = A B$ é $\partial A = \partial C \, B^\top$ e $\partial B = A^\top \, \partial C$.
- A regra "operações de broadcast no forward viram somas no backward" nasce da mesma acumulação do `+=`.
- A derivação matemática completa do backpropagation, com exemplo numérico, está em [Redes Neurais](../../faculdade/periodo-7/redes-neurais.md).
