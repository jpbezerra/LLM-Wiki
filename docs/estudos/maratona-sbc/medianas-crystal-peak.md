# MEDIANAS: O PROBLEMA CRYSTAL PEAK

**Capítulo 11 da revista:** *Um Problema Interessante sobre Medianas* (Ivan Henrique Costa Petrin, UNICAMP).

**Referências do capítulo (3):** Ramaswami, *A technique for some median-related problems* (CF blog 154631, 2026); Kulkarni, *Invitation to GoForGold long challenge Jan 2025* (CF blog 138266); *Hollow Knight* (Wikipedia), o jogo que inspira os enunciados.

!!! note "Fonte"
    Escrita após ler o PDF. As partes "O que o capítulo diz" seguem o artigo; "Aprofundamento" é meu.

## O que o capítulo diz

### Contexto

A iniciativa indiana **GoForGold** apoia times na busca de ouro no ICPC e na IOI; em janeiro de 2025 abriu contests longos mensais (10 dias) no Codeforces, com enunciados temáticos de *Hollow Knight*. *Crystal Peak* era, segundo os autores, o segundo problema mais difícil do contest.

### Enunciado

Uma colina de cristal com $N$ níveis; o nível $i$ tem $2i-1$ números. É dado o nível mais baixo, $a$, com $2N-1$ números. Cada célula dos níveis $1..N-1$ é a **mediana das três células abaixo**. Imprimir o topo. Exemplo: $N=4$, $a=[5,1,4,7,6,2,3]$ → topo $6$. Restrições: $1\le N\le10^5$, $|a_i|\le10^9$.

### Solução ingênua

A colina tem $\sum(2k-1)=N^2$ células, então $O(N^2)$, que não passa.

### Versão fácil: $a_i\in\{0,1\}$

Observações do autor:

1. **Dois valores iguais lado a lado "flutuam"** do nível mais baixo ao mais alto, independentemente dos vizinhos.
2. Dois iguais lado a lado **bloqueiam** a coluna central para valores mais afastados.
3. Se não há iguais adjacentes mais perto, a resposta é o valor do **par de iguais adjacentes mais próximo da coluna central** (valores iguais na borda "deslizam" para o centro).
4. Se a sequência é **alternada** (010101...), só importa o número de níveis: com nível par obtém-se o **complemento** do elemento central de $a$; com ímpar, o próprio elemento.

Isso resolve a versão fácil em $O(N)$.

### Versão difícil: busca binária na resposta

A mediana depende só da **ordem relativa** dos elementos. Para um palpite $g$: converte-se $a_i\le g$ em 0 e $a_i>g$ em 1, resolve-se a versão fácil e obtém-se 0 ou 1. Se o resultado é 1, a resposta é $>g$; se é 0, a resposta é $\le g$. Busca binária sobre os valores ordenados de $a$: $O(N\log N)$ no total (ordenação + $\log N$ chamadas de $\text{solve\_easy}$ em $O(N)$).

!!! example "Verificação com o exemplo"
    $a=[5,1,4,7,6,2,3]$: $g=4$ dá resultado 1 (resposta $>4$); $g=6$ dá 0 (resposta $\le6$); $g=5$ dá 1 (resposta $>5$). Logo a resposta é 6.

### Moral do autor

O enunciado é simples, a transformação difere da versão difícil para a fácil e, afora a exploração inicial, só é preciso conhecer **busca binária**.

## Aprofundamento

### A técnica geral

"A mediana é $\ge x$?" depende só de saber, para cada elemento, se é $\ge x$ — um problema **binário**. Muitas tarefas com mediana viram **busca binária na resposta + problema 0/1**, que costuma admitir estrutura (prefixos, observações combinatórias) que a mediana não admite. Foi isso que o blog de Ramaswami (2026) sistematizou, com problemas relacionados.

### Outro uso da mesma ideia: mediana de subarray

Para contar subarrays com mediana superior $\ge x$, defina $b_i=+1$ se $a_i\ge x$ e $-1$ caso contrário; a condição é $\sum b\ge0$ no subarray, resolvível com prefixos e uma BIT em $O(n\log n)$. Para a maior mediana de um subarray de tamanho $\ge k$, busca binária em $x$ e mínimo deslizante dos prefixos.

!!! warning "Convenção"
    Defina se a mediana de tamanho par é a inferior, a superior ou a média; isso muda o limiar da conversão.

### Por que a busca binária é válida

A função "topo da colina $\le g$" é **monótona** em $g$: aumentar $g$ só transforma 1s em 0s, e a mediana de três é monótona em cada argumento. Logo o conjunto de $g$ que dão 0 é um prefixo.
