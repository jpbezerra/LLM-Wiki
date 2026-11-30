# PROCESSAMENTO EM BATCHES COM DECOMPOSIÇÃO EM RAIZ QUADRADA

**Capítulo 6 da revista:** *Processamento em Batches com Decomposição em Raiz Quadrada* (Paulo Correia, UFPE). Motivado pelo editorial do problema *Xenia and Tree* (Codeforces).

**Referências do capítulo (4):** Qi, Wang & Wang, *Euler Tour Technique* (USACO Guide); Kholkin, *Codeforces Round #199 (Div. 2) Editorial* (blog 8800, com *Xenia and Tree*); *Queries on the Tree* (2015 CodeCraft IIIT Hyderabad Replay, CF Gym 100589 A); Wikipedia, *Delta Encoding*.

!!! note "Fonte"
    Escrita após ler o PDF. Em uma versão anterior desta página eu havia atribuído a este capítulo o CF 438; ele pertence ao capítulo 4 (algoritmo de Mo).

## O que o capítulo diz

### A ideia

Troca-se dinamismo por **reconstruções periódicas**: em vez de atualizar a estrutura principal a cada operação, acumulam-se as modificações num vetor `batch` e aplica-se tudo de uma vez.

### Problema introdutório

Array $a$ de tamanho $N$ e $Q$ consultas: (1) $l\ r\ x$: somar $x$ em $[l,r]$; (2) $i$: imprimir $a_i$. (Resolvível com segment tree; usado só para introduzir a técnica.)

### Solução geral

Guarda as atualizações no `batch`. Numa consulta, percorre todo o batch somando a contribuição de cada uma: correto, mas $O(Q^2)$ no pior caso. Limitando o batch a $T$ atualizações, com $C_c$ o custo da contribuição de uma atualização e $C_a$ o de aplicar o batch:

$$O\bigl(Q\cdot T\cdot C_c + C_a\cdot (Q/T) + N\bigr).$$

### Solução 1 (soma em intervalo, consulta pontual)

Contribuição: testar $l\le i\le r$ ($C_c=O(1)$). Estrutura global: um vetor; aplicação do batch por **delta encoding** em $O(N+T)$. Complexidade $O\bigl(Q(T+N/T)+Q+N\bigr)$, minimizada em $T=\Theta(\sqrt N)$:

$$O\bigl(Q\sqrt N+N+Q\bigr).$$

### Queries on the Tree (CodeCraft 2015)

Árvore com $N$ nós enraizada em 1, moedas zero. Tipo 1: `d x` soma $x$ moedas a todos os nós à distância $d$ da raiz; tipo 2: `u` imprime a soma da subárvore de $u$.

- **Estrutura global:** vetor com a soma de moedas de cada subárvore.
- **Aplicar o batch:** acumular as atualizações pendentes por profundidade em `add` e fazer uma **DFS** que recalcula as somas das subárvores, $C_a=O(N+T)$.
- **Consulta:** **Euler tour** (tempo de entrada $tin$ e saída $tout$; $u$ está na subárvore de $v$ sse $tin[v]\le tin[u]\le tout[v]$). Para cada profundidade $d$ guarda-se `lvl[d]` com os $tin$ dos vértices nela, em ordem. Para cada atualização $(d_i,x_i)$ pendente, conta-se por **duas buscas binárias** quantos nós de `lvl[d_i]` estão em $[tin[u],tout[u]]$: $C_c=O(\log N)$.
- **Total:** $O\bigl(N+Q(T\log N+N/T)\bigr)$; com $T=\Theta(\sqrt N)$, $O(N+Q\sqrt N\log N)$.

### Considerações do autor

Técnica simples e útil quando atualizações individuais são difíceis de aplicar e as consultas podem absorver um pequeno custo extra, sem estruturas mais sofisticadas.

## Aprofundamento

### Delta encoding

Guardar $d_i=a_i-a_{i-1}$ transforma "somar $x$ em $[l,r]$" em $d_l\mathrel{+}=x$ e $d_{r+1}\mathrel{-}=x$ (duas escritas $O(1)$); um único passe de soma de prefixos reconstrói o array em $O(N)$. É por isso que aplicar um batch de $T$ intervalos custa $O(N+T)$, e não $O(NT)$.

### Escolha de $T$ na prática

$T=\sqrt N$ equilibra os termos em teoria; constantes de $C_c$ e $C_a$ deslocam o ótimo, e vale testar $T\in[\sqrt N/4,\,4\sqrt N]$. No caso das árvores, o fator $\log N$ do lado da consulta sugere $T$ menor que $\sqrt N$.

### Esqueleto geral

```cpp
vector<tuple<int,int,int>> batch;       // atualizações pendentes
void flush() { /* aplicar batch em O(N+T) e esvaziar */ }
void update(int l, int r, int x) {
    batch.emplace_back(l, r, x);
    if ((int)batch.size() >= T) flush();
}
ll query(int i) {
    ll v = base[i];                      // estrutura global
    for (auto [l, r, x] : batch) if (l <= i && i <= r) v += x;
    return v;
}
```

### Relação com outras técnicas

| Técnica | Quando |
|---|---|
| Segment tree / BIT | Operações online, composíveis |
| Batches | Aplicar uma atualização é difícil, reconstruir em $O(N)$ é fácil |
| Blocos de $\sqrt N$ | Operação difícil de compor, atualização em blocos |
| Mo (cap. 4) | Consultas offline com estado fácil de adicionar/remover |

### Para praticar

*Xenia and Tree* (CF 342E, citado no editorial da Round #199), *Queries on the Tree* (CF Gym 100589 A).
