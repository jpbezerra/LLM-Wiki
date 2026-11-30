# OTIMIZAÇÃO POR DIVISÃO E CONQUISTA

**Capítulo 4 da revista:** *Introdução à Otimização por Divisão e Conquista* (Pedro V. Sousa da Silva e André L. P. Guedes, UFPR). O texto é "fortemente inspirado" na monografia de Molero.

**Referências do capítulo (7):** Gutiérrez, *Analyzing Contracts* (CF Gym 104736 A, 2023); Codeforces 868F *Yet Another Minimization Problem*; ICPC WF 2017 *Money for Nothing*; Koo, BOJ 11001 (*Kimchi*); Laaksonen, CSES 2086 *Subarray Squares*; Tikhomirov, análise do Codeforces 438 (blog 55046, sobre o algoritmo de Mo); Molero (2021), *Algoritmos em matrizes monótonas e Monge convexas*.

!!! note "Fonte"
    Escrita após ler o PDF. "O que o capítulo diz" segue o artigo; "Aprofundamento" é material meu.

## O que o capítulo diz

### Problema base

Dada uma matriz $A$ ($N\times M$) acessível por uma função $C$ em $O(1)$, achar para cada linha a coluna do menor elemento. Sem estrutura, $\Omega(NM)$. Define-se $\text{opt}[i]$ (coluna mínima da linha $i$, empate pela esquerda) e diz-se que $\text{opt}$ é **monotônico** se $\text{opt}[i]\le\text{opt}[i+1]$. Nessa condição, calcula-se todo $\text{opt}$ em $O\bigl((N+M)\log N\bigr)$.

### Algoritmo

Para o intervalo de linhas $[l_i,r_i]$ com colunas candidatas $[l_j,r_j]$: acha-se $\text{opt}[i]$ da **linha do meio** por busca linear e recursa-se nas duas metades — as linhas anteriores buscam em $[l_j,\text{opt}[i]]$, as posteriores em $[\text{opt}[i],r_j]$. Chamada inicial `solve(0, n-1, 0, m-1)`.

### Propriedade de Monge (Teorema 1)

Se para quaisquer $a\le b\le c\le d$ vale

$$C(a,d)+C(b,c)\le C(a,c)+C(b,d),$$

então $\text{opt}[i]\le\text{opt}[i+1]$. A volta nem sempre vale; nesses casos exigem-se argumentos mais criativos.

### Problema 1 (adaptado do Kimchi, BOJ 11001)

Vetores $T$ e $V$ de tamanho $N$, $T_i\ge T_{i+1}$, $C(i,j)=(j-i)\,T_j+V_i$; achar $\min C(i,j)$ com $N\le 10^5$. Ingênuo $O(N^2)$; com a técnica, $O(N\log N)$. Verificação de Monge: o termo $V_i$ cancela (depende de um só índice), basta $x(i,j)=-iT_j$, e $(b-a)(T_c-T_d)\ge0$ porque $b\ge a$ e $c\le d$ com $T$ não crescente.

### DP e Problema 2 (adaptado de Subarray Squares, CSES 2086)

Para a recorrência $E[k,i]=\min_j\bigl(C(i,j)+E[k-1,j+1]\bigr)$, direto custa $O(KN^2)$. Se $C$ é Monge (ou $\text{opt}$ é monotônico), aplica-se a técnica em cada camada $k$: $O(KN\log N)$. O termo $E[k-1,\cdot]$ depende só de $j$ e não afeta a monotonicidade. Problema 2: particionar $V$ em exatamente $K$ subvetores contíguos minimizando a soma dos **quadrados das somas**, com $C(i,j)=(\sum_{x=i}^{j}V_x)^2$, $K\le N\le3000$.

### Outros exemplos citados

*Money for Nothing* (WF 2017) e sua variação *Analyzing Contracts*; e CF 868F, que **combina D&C com o algoritmo de Mo** para calcular o custo do intervalo.

## Aprofundamento

### Código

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

Cada nível da recursão varre $O(n)$ candidatos no total; há $\log n$ níveis.

### Por que Monge implica $\text{opt}$ monótono

Seja $j_1=\text{opt}(i)$, $i'>i$ e $j<j_1$. Monge em $j<j_1<i<i'$ dá $C(j,i)+C(j_1,i')\le C(j,i')+C(j_1,i)$. Como $j_1$ é ótimo para $i$, $dp[j_1]+C(j_1,i)\le dp[j]+C(j,i)$. Somando, $dp[j_1]+C(j_1,i')\le dp[j]+C(j,i')$: $j$ nunca vence $j_1$ em $i'$.

### Quando o custo não é $O(1)$: Mo dentro do D&C

No CF 868F o custo é "pares iguais no intervalo". Mantém-se uma janela com ponteiros $(L,R)$ e contagens; mover um ponteiro em 1 é $O(1)$. Como a recursão visita intervalos de forma quase monotônica, o total de movimentos é $O(n\log n)$ por camada.

### Comparação de técnicas

| Técnica | Condição | Custo |
|---|---|---|
| D&C opt | Monge / opt monótono | $O(n\log n)$ por camada |
| Knuth | $\text{opt}[i][j-1]\le\text{opt}[i][j]\le\text{opt}[i+1][j]$ | $O(n^2)$ em DP de intervalo |
| CHT | Custo $a_jb_i$ | $O(n)$ a $O(n\log n)$ |
| SMAWK | Matriz totalmente monótona | $O(n)$ por camada |
| Aliens trick | $dp$ convexo em $k$ | Elimina o fator $K$ |

### Para praticar

CF 321E *Ciel and Gondolas*, CF 1527E *Partition Array*, CF 868F, CSES 2086, e os problemas citados (Kimchi/BOJ 11001, *Money for Nothing*, *Analyzing Contracts*).
