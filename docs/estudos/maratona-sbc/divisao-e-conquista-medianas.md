# OTIMIZAÇÃO POR DIVISÃO E CONQUISTA, MATRIZES MONGE E MEDIANAS

**Capítulos 4 e 11 da revista:** *Introdução à Otimização por Divisão e Conquista* (Pedro V. Sousa da Silva, André L. P. Guedes) e *Um Problema Interessante sobre Medianas* (Ivan Henrique Costa Petrin).

**Referências aprofundadas:** Codeforces 868F *Yet Another Minimization Problem*; BOJ 11001 *Cooking*; CSES *Subarray Squares* (Laaksonen); ICPC WF 2017 *Money for Nothing*; Victor Sena Molero, *Algoritmos em matrizes monótonas e Monge convexas* (2021); Arvind Ramaswami, *A technique for some median-related problems*. (Atribuição ao capítulo por tema — a revista não separa as referências por capítulo.)

## 1. A DP que se quer acelerar

$$dp[k][i]=\min_{j<i}\bigl(dp[k-1][j]+C(j,i)\bigr)$$

Ingenuamente $O(K\,n^2)$. Se a escolha ótima $\text{opt}(i)$ é **monótona** ($\text{opt}(i)\le\text{opt}(i+1)$), cada camada $k$ sai em $O(n\log n)$.

## 2. Algoritmo

Calcula-se $dp[k][\text{mid}]$ varrendo $j\in[\text{optL},\text{optR}]$, obtém $\text{opt}(\text{mid})$ e recursa:

```cpp
void solve(int l, int r, int optl, int optr) {
    if (l > r) return;
    int mid = (l + r) / 2, best = optl; ll bv = INF;
    for (int j = optl; j <= min(mid - 1, optr); j++) {
        ll v = prev[j] + cost(j, mid);
        if (v < bv) bv = v, best = j;
    }
    cur[mid] = bv;
    solve(l, mid - 1, optl, best);
    solve(mid + 1, r, best, optr);
}
```

Cada nível da recursão percorre $O(n)$ candidatos no total e há $\log n$ níveis.

## 3. Quando vale a monotonicidade: condição de Monge

$C$ satisfaz a **desigualdade quadrangular** (Monge) se, para $a\le b\le c\le d$:

$$C(a,c)+C(b,d)\le C(a,d)+C(b,c).$$

Isso implica $\text{opt}$ monótono. Exemplos: $C(j,i)=(S_i-S_j)^2$ (soma de prefixos), e o custo "número de pares iguais no intervalo" do CF 868F, em que $C$ se mantém **incrementalmente** movendo os ponteiros do intervalo (técnica de Mo): o custo de $\text{cost}(j,i)$ vira $O(1)$ amortizado.

!!! example "Exemplos dos problemas das referências"
    - **CF 868F:** particionar um array em $k$ segmentos minimizando a soma de pares iguais em cada segmento → D&C opt + Mo-like.
    - **BOJ 11001:** custo $T_j(i - j)$... versão com custo linear/Monge, resolvida direto por D&C opt.
    - **CSES Subarray Squares:** minimizar soma dos quadrados das somas de $k$ subarrays → o mesmo esquema, com $C(j,i)=(S_i-S_j)^2$.

## 4. Matrizes monótonas e SMAWK

Uma matriz é **totalmente monótona** se a posição do mínimo em cada linha é não decrescente. O algoritmo **SMAWK** acha todos os mínimos de linha em $O(n+m)$, melhorando o D&C ($O(n\log n)$). A monografia de Molero (2021) cobre D&C opt, Knuth, SMAWK, Lagrange/aliens-trick e Monge convexas. Para o WF 2017 *Money for Nothing*, o truque é a monotonicidade das duplas "produtor/consumidor" dominantes, resolvidas por D&C com os pares ótimos crescentes.

## 5. Medianas

Dois fatos-base para problemas de mediana:

1. A mediana minimiza a soma dos desvios absolutos: $\sum|x_i-m|$ é mínimo em $m=\text{mediana}$.
2. A técnica de Arvind Ramaswami: transformar a pergunta "a mediana é $\ge x$?" em um problema de **soma de $\pm1$** ($+1$ se $a_i\ge x$, $-1$ caso contrário) e fazer **busca binária na resposta**; a condição vira "a soma é $\ge 0$", resolvível com prefixos, segment tree ou estruturas de ordem.

Ou seja, "mediana" quase sempre vira **busca binária + soma de sinais**, o que é muito mais fácil de manter dinamicamente do que a própria mediana.

!!! tip "Receita"
    Viu "mediana de subarray/subsequência" → defina $b_i=\pm1$ por limiar $x$, busque $x$ binariamente, mantenha sobre $b$ prefixos/estrutura. Viu DP com custo de intervalo e `opt` crescente → D&C.
