# OTIMIZAÇÃO POR DIVISÃO E CONQUISTA, MATRIZES MONGE E MEDIANAS

**Capítulos 4 e 11 da revista:** *Introdução à Otimização por Divisão e Conquista* (Pedro V. Sousa da Silva, André L. P. Guedes) e *Um Problema Interessante sobre Medianas* (Ivan Henrique Costa Petrin).

**Referências aprofundadas:** Codeforces 868F *Yet Another Minimization Problem*; BOJ 11001 (Baekjoon); CSES *Subarray Squares* (Laaksonen); ICPC WF 2017 *Money for Nothing*; Victor Sena Molero, *Algoritmos em matrizes monótonas e Monge convexas* (2021); Arvind Ramaswami, *A technique for some median-related problems*. (Atribuição ao capítulo por tema — a revista não separa as referências por capítulo.)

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
    - **BOJ 11001 (Baekjoon):** problema de D&C opt citado pelo capítulo; não verifiquei o enunciado, então confira-o antes de usá-lo como exemplo.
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

## 6. Por que Monge implica $\text{opt}$ monótono

Suponha $j_1=\text{opt}(i)$ e $i'>i$. Para qualquer $j<j_1$, aplicando Monge a $j<j_1<i<i'$:

$$C(j,i)+C(j_1,i')\le C(j,i')+C(j_1,i).$$

Como $j_1$ é ótimo para $i$, vale $dp[j_1]+C(j_1,i)\le dp[j]+C(j,i)$. Somando as duas desigualdades, $dp[j_1]+C(j_1,i')\le dp[j]+C(j,i')$, ou seja, $j$ nunca vence $j_1$ em $i'$. Logo $\text{opt}(i')\ge\text{opt}(i)$.

## 7. Comparação das técnicas de otimização de DP

| Técnica | Condição | Custo por camada/DP |
|---|---|---|
| D&C opt | Monge (opt monótono) | $O(n\log n)$ por camada |
| Knuth | $\text{opt}[i][j-1]\le\text{opt}[i][j]\le\text{opt}[i+1][j]$ | $O(n^2)$ para DP de intervalo |
| Convex Hull Trick | Custo da forma $a_jb_i$ | $O(n)$ ou $O(n\log n)$ |
| SMAWK | Totalmente monótona | $O(n)$ por camada |
| Aliens trick (Lagrange) | $dp$ convexo em $k$ | $O(n\log C)$ no total, sem fator $K$ |

O **aliens trick** troca a restrição "exatamente $k$ segmentos" por uma penalidade $\lambda$ por segmento e faz busca binária em $\lambda$, eliminando a dimensão $k$.

## 8. Mediana: exemplo resolvido

Dado $a_1..a_n$, contar subarrays cuja mediana (superior) é $\ge x$. Defina $b_i=+1$ se $a_i\ge x$ e $-1$ caso contrário. A mediana superior do subarray é $\ge x$ se e só se $\sum b\ge 0$ no subarray. Com prefixos $P_i$, conta-se pares $j<i$ com $P_i\ge P_j$ (BIT ou merge sort), em $O(n\log n)$. Para a mediana **máxima** de um subarray de tamanho $\ge k$, faz-se busca binária em $x$ e sliding minimum dos prefixos em $O(n\log V)$.

!!! warning "Convenção de mediana"
    Defina logo se a mediana de tamanho par é a inferior, a superior ou a média. A conversão para $\pm1$ muda o limiar ($\ge0$ vs $>0$) conforme a convenção.

## 9. Problemas para praticar

- CF 321E *Ciel and Gondolas* (D&C opt clássico, custo por prefixos 2D).
- CF 868F (D&C + custo incremental) e CF 1527E *Partition Array*.
- CSES *Subarray Squares*; ICPC WF 2017 *Money for Nothing*.
- Para medianas: qualquer problema "mediana de subarray $\ge x$" via $\pm1$.
