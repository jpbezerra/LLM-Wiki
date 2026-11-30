# RADIX HEAP E DIJKSTRA COM PESOS INTEIROS PEQUENOS

**Capítulo 9 da revista:** *Radix Heap: Acelerando o Dijkstra com Pesos Inteiros Pequenos* (Lucas Pavanelli).

**Referências do capítulo (3):** Ahuja, Mehlhorn, Orlin & Tarjan (1990); Costa, Castro & de Freitas (2025); Dial (1969).

!!! note "Fonte"
    Escrita após ler o PDF. Dados do capítulo: bucket de $k$ = $b+1$, onde $b$ é o bit mais significativo em que $k$ difere de $u$ (bucket 0 só para $k=u$); com $u=0$, a chave $13=1101_2$ cai no bucket 4 (faixa 8–15); 65 buckets cobrem valores de 64 bits; custo $O(m+n\log C)$. **Variante de dois níveis** (base $K=16$): $O(m+n\log C/\log\log C)$, que nos experimentos do autor supera a de um nível em quase todos os cenários. **Experimentos** (grid, sparse, dense, layered): com $C=10$ o radix vence em todas as famílias, até ~1,7× mais rápido em grafos esparsos, ~1,8× com $C=10^3$; o cruzamento está entre $10^3$ e $10^6$; regra prática: trocar quando $C\lesssim10^3$ e o grafo é grande e esparso, e manter o binary heap para $C\ge10^6$ ou grafos pequenos e densos. O código completo do autor está em github.com/pavalucas/monotone-dijkstra.

## 1. O problema

O Dijkstra com *binary heap* custa $O((V+E)\log V)$. Se os pesos são **inteiros pequenos** (máximo $C$), dá para explorar duas propriedades:

1. A fila é **monótona**: as chaves extraídas nunca diminuem.
2. As chaves na fila estão sempre num intervalo $[d,\,d+C]$, onde $d$ é a última chave extraída.

Filas de prioridade que aproveitam isso são ditas **monotone priority queues**.

## 2. Linha do tempo

| Estrutura | Ano | Custo |
|---|---|---|
| Dial (buckets) | 1969 | $O(E+VC)$ |
| Radix heap (Ahuja et al.) | 1990 | $O(E+V\log C)$ |
| Radix heap + Fibonacci (two-level) | 1990 | $O(E+V\sqrt{\log C})$ |

O **Dial** usa um vetor circular de $C+1$ baldes; é ótimo se $C$ é minúsculo, mas lento ao varrer baldes vazios quando $C$ cresce.

## 3. Como funciona o radix heap

Guarda $\lceil\log_2(C+1)\rceil+1$ baldes. Para uma chave $x$ e a última chave mínima extraída $\text{last}$, o balde de $x$ é o índice do bit mais significativo em que $x$ e $\text{last}$ diferem:

$$b(x)=\begin{cases}0 & x=\text{last}\\ \lfloor\log_2(x\oplus\text{last})\rfloor+1 & \text{caso contrário}\end{cases}$$

- **push** $(x)$: coloca no balde $b(x)$ em $O(1)$.
- **pop**: se o balde 0 está vazio, acha o primeiro balde $i>0$ não vazio, descobre o mínimo $m$ dele, define $\text{last}\leftarrow m$ e **redistribui** os elementos desse balde — cada um cai para um balde estritamente menor.

!!! note "Por que o custo amortizado é $O(\log C)$"
    Um elemento só pode mover para balde de índice menor, e há $O(\log C)$ baldes. Logo cada elemento é redistribuído no máximo $O(\log C)$ vezes, e o custo total das operações é $O(n\log C)$ para $n$ inserções.

## 4. Código compacto (chaves de 32 bits)

```cpp
struct RadixHeap {
    vector<pair<uint32_t,int>> b[33]; uint32_t last = 0; size_t sz = 0;
    static int bk(uint32_t x, uint32_t l) { return x == l ? 0 : 32 - __builtin_clz(x ^ l); }
    void push(uint32_t k, int v) { b[bk(k,last)].emplace_back(k,v); sz++; }
    pair<uint32_t,int> pop() {
        if (b[0].empty()) {
            int i = 1; while (b[i].empty()) i++;
            last = min_element(b[i].begin(), b[i].end())->first;
            for (auto &p : b[i]) b[bk(p.first,last)].push_back(p);
            b[i].clear();
        }
        auto r = b[0].back(); b[0].pop_back(); sz--; return r;
    }
};
```

No Dijkstra, use *lazy deletion*: ao extrair $(d,v)$ com $d>\text{dist}[v]$, ignore.

## 5. Quando vale a pena

- Pesos inteiros (ou que se discretizam) e grafos grandes ($10^6$ arestas).
- No benchmark do autor o ganho chegou a ~1,7–1,8× sobre o binary heap (não é um ganho de ordens de grandeza).
- **Não** funciona com pesos negativos nem reais arbitrários (a monotonicidade e o limite $C$ se perdem).
- O trabalho de Costa et al. (2025) compara empiricamente essas filas monótonas e é bom ponto de partida para decidir entre Dial, radix heap e heap binário.

## 6. Exemplo de execução

Chaves inseridas com $\text{last}=0$: $5,\,9,\,3$. Em binário: $5=101$, $9=1001$, $3=011$.

| Chave | $x\oplus 0$ | balde |
|---|---|---|
| 5 | 101 | 3 |
| 9 | 1001 | 4 |
| 3 | 011 | 2 |

(Convenção: balde = índice do bit mais significativo + 1, como no capítulo; com $u=0$, 13 = 1101₂ cai no balde 4.)

`pop`: balde 0 vazio; primeiro balde não vazio é o 2 (chave 3), logo $\text{last}=3$ e sai 3. Depois, balde 3 (chave 5): $\text{last}=5$, e o 5 é extraído. O 9 ($1001\oplus 0101=1100$) permanece no balde 4 até virar o mínimo. As chaves **nunca voltam** a um balde de índice maior, que é a base da prova.

## 7. Dijkstra com radix heap

```cpp
vector<ll> dijkstra(int s, const vector<vector<pair<int,int>>> &g) {
    vector<ll> d(g.size(), INF); RadixHeap h;
    d[s] = 0; h.push(0, s);
    while (h.sz) {
        auto [du, u] = h.pop();
        if (du > d[u]) continue;           // entrada obsoleta
        for (auto [v, w] : g[u])
            if (d[v] > du + w) { d[v] = du + w; h.push(d[v], v); }
    }
    return d;
}
```

Requisito: as chaves empurradas são sempre $\ge$ `last`, o que vale porque $w\ge 0$. Chaves de 32 bits limitam $d$ a $<2^{32}$; use 64 bits (`__builtin_clzll`, 65 baldes) para distâncias maiores.

## 8. Escolha da estrutura

| Cenário | Escolha |
|---|---|
| Pesos pequenos, $C\le 10^3$ | Dial (baldes circulares) |
| Pesos até $2^{32}$ ou mais | Radix heap |
| Pesos reais ou negativos | `priority_queue` / Bellman–Ford |
| Grafo pequeno | `priority_queue` basta, sem ganho |

## 9. Por que a localidade de cache importa

O radix heap só lê e escreve vetores sequenciais curtos, ao contrário das trocas aleatórias do heap binário. Em grafos com milhões de arestas, é o acesso à memória, e não a contagem de operações, que domina o tempo — por isso os ganhos práticos superam o que a diferença $\log V$ vs $\log C$ sugere.

## 10. Problemas para praticar

CSES *Shortest Routes I*, Library Checker *Shortest Path*, e qualquer problema de grade com pesos 0/1 (aí basta uma deque, caso extremo do Dial com $C=1$).
