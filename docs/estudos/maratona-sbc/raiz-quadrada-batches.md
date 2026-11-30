# DECOMPOSIÇÃO EM RAIZ QUADRADA E PROCESSAMENTO EM BATCHES

**Capítulo 6 da revista:** *Processamento em Batches com Decomposição em Raiz Quadrada* (Paulo Correia).

**Referências aprofundadas (atribuídas por tema):** Codeforces 438 (análise de Mikhail Tikhomirov); problema *Queries on the Tree* (CodeCraft IIIT Hyderabad); *Euler Tour Technique* (USACO Guide); editorial de Pavel Kholkin (Codeforces Round #199, Div. 2); *Delta Encoding* (Wikipedia).

## 1. A ideia central

Em vez de manter uma estrutura **sempre atualizada** (log por operação), acumulam-se as operações em um **batch** de tamanho $B$ e **reconstrói-se** tudo a cada $B$ operações:

$$\text{custo total}\approx \underbrace{\tfrac{Q}{B}\cdot R}_{\text{reconstruções}}+\underbrace{Q\cdot B}_{\text{consultas ao batch}},$$

com $R$ o custo de reconstruir (por exemplo $O(n)$). Escolhendo $B=\sqrt{n}$ obtém-se $O\bigl((n+Q)\sqrt n\bigr)$.

## 2. O padrão em três passos

1. **Estrutura estática** $S$, construída em $O(R)$ e que responde rápido a consultas sem as modificações recentes.
2. **Buffer** com até $B$ modificações pendentes.
3. **Consulta** = resposta de $S$ **corrigida** por varrer o buffer em $O(B)$.

Quando o buffer enche, aplica-se tudo em $S$ e esvazia-se. É uma versão manual de "reconstrução periódica", útil quando a estrutura estática é simples, mas dinamizá-la é difícil.

## 3. Aplicação a árvores: Euler Tour

Em *Queries on the Tree*, atualizações em subárvore e consultas de caminho viram intervalos num vetor após o **Euler tour**: atribui-se a cada vértice $v$ um intervalo $[tin_v,tout_v)$, e subárvore = intervalo contíguo. Daí aplicam-se as técnicas de array — incluindo raiz quadrada em blocos ou batches.

!!! example "Batches sobre uma árvore"
    A cada $B$ consultas, reconstroem-se somas de prefixo/profundidade sobre o Euler tour em $O(n)$. As $\le B$ atualizações pendentes são tratadas por teste de ancestralidade em $O(1)$: $u$ é ancestral de $v$ se $tin_u\le tin_v<tout_u$.

## 4. Blocos clássicos e *segment tree beats* (CF 438)

O CF 438 D (*The Child and Sequence*) pede soma em intervalo, **módulo em intervalo** e atribuição pontual. Dividindo em blocos com soma e **máximo** do bloco, o módulo é aplicado só em blocos onde $\max\ge x$ — e cada elemento pode ser reduzido pela metade no máximo $O(\log V)$ vezes ($a \bmod x < a/2$ quando $a\ge x$), dando um custo amortizado excelente.

## 5. Delta encoding

Guardar **diferenças** entre elementos consecutivos ($d_i=a_i-a_{i-1}$) transforma "somar $v$ num intervalo" em duas atualizações pontuais ($d_l\mathrel{+}=v$, $d_{r+1}\mathrel{-}=v$). Dentro de batches, é o jeito de acumular modificações de intervalo em $O(1)$ cada e aplicá-las todas com um único passe de soma de prefixos em $O(n)$.

## 6. Escolhendo $B$

- Teoria: $B=\sqrt n$ equilibra os dois termos.
- Prática: constantes diferentes de $R$ e do custo do buffer deslocam o ótimo; vale testar $B\in[\sqrt{n}/4,\,4\sqrt{n}]$.
- Comparação com estruturas log: $O(n\sqrt n)$ perde para $O(n\log n)$ assintoticamente, mas ganha em simplicidade, localidade de memória e quando a operação não é composável em segment tree.

## 7. Esqueleto de decomposição em blocos

```cpp
const int B = 320;                       // ~ sqrt(n)
int a[N], blk[N / B + 2], lazy[N / B + 2];
void range_add(int l, int r, int v) {    // [l, r]
    int bl = l / B, br = r / B;
    if (bl == br) { for (int i = l; i <= r; i++) a[i] += v, blk[bl] += v; return; }
    for (int i = l; i < (bl + 1) * B; i++) a[i] += v, blk[bl] += v;
    for (int b = bl + 1; b < br; b++) lazy[b] += v, blk[b] += v * B;
    for (int i = br * B; i <= r; i++) a[i] += v, blk[br] += v;
}
// consulta de soma segue o mesmo padrão: pontas elemento a elemento, blocos inteiros via blk[]
```

Cada operação toca $O(B)$ elementos soltos e $O(n/B)$ blocos.

## 8. Algoritmo de Mo: raiz quadrada em consultas offline

Ordene as consultas $[l,r]$ por $(\lfloor l/B\rfloor,\ r)$ (alternando a ordem de $r$ em blocos pares/ímpares) e mova dois ponteiros mantendo um estado com `add(x)`/`remove(x)`. Custo $O\bigl((n+Q)\sqrt n\bigr)$ movimentos. Com **Mo com atualizações**, escolhe-se $B=n^{2/3}$ e o custo vira $O(n^{5/3})$.

!!! example "Aplicação: elementos distintos em intervalo"
    Estado = `cnt[x]` e `distintos`. `add(x)`: `if(cnt[x]++==0) distintos++`. `remove(x)`: `if(--cnt[x]==0) distintos--`. Em CF 86D *Powerful array* o estado é $\sum \text{cnt}[x]^2\,x$.

## 9. Quando usar o quê

| Situação | Ferramenta |
|---|---|
| Operações online, composíveis | Segment tree / BIT |
| Consultas offline, estado fácil de adicionar/remover | Mo |
| Operação difícil de compor, atualização em blocos | Blocos de $\sqrt n$ |
| Muitas atualizações de intervalo, poucas consultas | Delta encoding + batches |
| Recalcular tudo é barato ($O(n)$) | Batches com reconstrução |

## 10. Problemas para praticar

CF 220B *Little Elephant and Array*, CF 86D *Powerful array*, CF 13E *Holes* (decomposição com saltos), CF 438D *The Child and Sequence*, CSES *Range Update Queries*.
