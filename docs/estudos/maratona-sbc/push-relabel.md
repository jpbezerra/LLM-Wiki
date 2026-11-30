# FLUXO MÁXIMO: PUSH-RELABEL

**Capítulo 7 da revista:** *Push-Relabel* (Bernardo Amorim, Kaio Vieira).

**Referências do capítulo (5):** Goldberg & Tarjan (1988); Cheriyan & Maheshwari (1989); Edmonds & Karp (1972); Dinitz (1970); implementação KACTL de Simon Lindholm (2015).

!!! note "Fonte"
    Escrita após ler o PDF. O capítulo prova corretude e a complexidade $O(n^2m)$ do algoritmo genérico (Lemas 1–6, Teorema 1) e cita que escolher sempre o vértice ativo de **maior altura** melhora para $O(n^2\sqrt m)$ (Cheriyan–Maheshwari), com a KACTL como implementação enxuta. Notação do artigo: $n=|V|$, $m=|E|$. O restante é aprofundamento meu.

## 1. Contexto histórico: três gerações de fluxo máximo

| Algoritmo | Ideia | Complexidade |
|---|---|---|
| Edmonds–Karp (1972) | Ford–Fulkerson com caminho aumentante mais curto (BFS) | $O(VE^2)$ |
| Dinitz (1970) | Grafo de níveis + fluxo bloqueante | $O(V^2E)$ |
| Goldberg–Tarjan (1988) | **Preflow**: empurra fluxo localmente, sem caminhos s–t completos | $O(V^2E)$ genérico (Teorema 1 do capítulo), $O(V^3)$ com FIFO, $O(V^2\sqrt E)$ com maior rótulo |

A mudança de paradigma: os dois primeiros mantêm um **fluxo válido** e o aumentam; o push-relabel mantém um **preflow** (permite *excesso* nos vértices) e vai corrigindo até o excesso sumir.

## 2. Definições

- **Preflow:** respeita capacidades, e para todo $v\neq s$ vale $e(v)=\sum_{u} f(u,v)-\sum_{w} f(v,w)\ge 0$ (excesso).
- **Vértice ativo:** $v\ne s,t$ com $e(v)>0$.
- **Altura** $h(v)$ (rótulo de distância): $h(s)=|V|$, $h(t)=0$ e para toda aresta residual $(u,v)$: $h(u)\le h(v)+1$.
- **Aresta admissível:** residual e com $h(u)=h(v)+1$.

## 3. As duas operações

1. **Push**$(u,v)$: se $u$ ativo e $(u,v)$ admissível, envia $\delta=\min(e(u),c_f(u,v))$.
2. **Relabel**$(u)$: se $u$ ativo e nenhuma aresta residual sai para um vizinho mais baixo, faz $h(u)\leftarrow 1+\min\{h(v):(u,v)\text{ residual}\}$.

Inicialização: $h(s)=|V|$, satura todas as arestas que saem de $s$. Repete push/relabel até não haver vértice ativo. Ao final o preflow é um fluxo e é máximo.

!!! note "Por que termina e está certo"
    Como $h(s)=|V|$ e as alturas respeitam $h(u)\le h(v)+1$ nas arestas residuais, **não existe caminho aumentante** de $s$ a $t$ (um caminho simples teria no máximo $|V|-1$ arestas e $h$ cairia no máximo 1 por aresta, mas $h(s)-h(t)=|V|$). Alturas só crescem e são limitadas por $2|V|-1$, o que limita relabels a $O(V^2)$ e pushes saturantes a $O(VE)$.

## 4. Heurísticas que fazem a diferença na prática

- **Relabel global:** recalcular alturas por BFS reversa a partir de $t$ de tempos em tempos.
- **Gap heuristic:** se nenhuma altura $k$ está ocupada, todo vértice com $h>k$ não alcança $t$ e pode ir para $|V|+1$.
- **Maior rótulo primeiro** (*highest-label*): dá $O(V^2\sqrt E)$ (Cheriyan–Maheshwari).
- **Duas fases:** primeiro acha o *corte mínimo*; só depois converte o preflow em fluxo (devolvendo excesso a $s$) se o fluxo em si for necessário.

## 5. Esqueleto de implementação (FIFO)

```cpp
// h[], ex[], fila de ativos; arestas com cap e reverso
void push(int u, Edge &e) {
    ll d = min(ex[u], e.cap - e.flow);
    e.flow += d; rev(e).flow -= d;
    ex[u] -= d; ex[e.to] += d;
}
void discharge(int u) {
    while (ex[u] > 0) {
        if (cur[u] == adj[u].size()) { relabel(u); cur[u] = 0; }
        else {
            auto &e = adj[u][cur[u]];
            if (e.cap > e.flow && h[u] == h[e.to] + 1) push(u, e);
            else cur[u]++;
        }
    }
}
```

A implementação do KACTL é um exemplo compacto com relabel global e gap, boa para *teams notebooks*.

## 6. Quando usar em competição

- Redes densas ou grandes onde Dinic degenera.
- Corte mínimo (segmentação de imagem, projeto de seleção/*project selection*), emparelhamento máximo e fluxos em grafos bipartidos grandes.
- Dinic costuma ser suficiente e mais simples; push-relabel com heurísticas é o plano B quando o TLE aparece.

## 7. Prova do limite de relabels (esboço)

**Lema 1.** Em qualquer momento, se $v$ é ativo, existe caminho residual de $v$ até $s$ (o excesso veio de $s$ e pode ser devolvido).

**Lema 2.** Daí $h(v)\le h(s)+(|V|-1)=2|V|-1$, e como a altura só aumenta, cada vértice sofre $\le 2|V|-1$ relabels: total $O(V^2)$.

**Pushes saturantes** ($\delta=c_f$): entre dois saturantes na mesma aresta $(u,v)$, ambas as alturas precisam subir (primeiro $v$ acima de $u$ para devolver, depois $u$ acima de $v$): $O(V)$ por aresta, total $O(VE)$.

**Pushes não saturantes:** argumento de potencial $\Phi=\sum_{v\ \text{ativo}}h(v)$; cada um reduz $\Phi$ (o vértice deixa de ser ativo) e as demais operações aumentam $\Phi$ em $O(V^2E)$ no total. Daí o $O(V^2E)$ do genérico; com a regra FIFO sai $O(V^3)$.

## 8. Exemplo pequeno

Rede: $s\to a$ (cap 3), $s\to b$ (cap 2), $a\to t$ (cap 2), $a\to b$ (cap 1), $b\to t$ (cap 3).

1. Inicializa: $h(s)=4$, resto 0; satura $s\to a$ e $s\to b$: $e(a)=3$, $e(b)=2$.
2. $a$ ativo, mas $h(a)=0$ não é maior que $h(t)=0$: relabel $h(a)=1$. Push $a\to t$ de 2 ($e(a)=1$), push $a\to b$ de 1 (agora $h(b)$ precisa ser 0 para ser admissível; está) → $e(b)=3$.
3. $b$: relabel $h(b)=1$, push $b\to t$ de 3. Fim: fluxo $=5$, igual ao corte $\{a\to t, b\to t\}=2+3$.

## 9. Aplicações clássicas com corte mínimo

- **Seleção de projetos** (lucro com dependências): fonte→projeto com capacidade = lucro, ferramenta→sumidouro com custo, dependência com capacidade $\infty$. Lucro máximo = soma dos lucros $-$ corte mínimo.
- **Emparelhamento bipartido máximo** (ver Hopcroft–Karp, mais simples para unitários).
- **Corte mínimo de vértices:** divide cada vértice em $v_{in}\to v_{out}$ com capacidade 1.

## 10. Comparação prática

| | Dinic | Push-Relabel |
|---|---|---|
| Pior caso | $O(V^2E)$ | $O(V^2\sqrt E)$ (maior rótulo) |
| Grafos unitários | $O(E\sqrt V)$ | Sem ganho especial |
| Esparso comum | Muito rápido | Similar |
| Denso/grande | Pode degenerar | Costuma ganhar |
| Código | Curto | Médio, mas há versões prontas |

## 11. Problemas para praticar

CSES: *Download Speed*, *Police Chase* (corte mínimo), *School Dance* (emparelhamento), *Distinct Routes* (caminhos disjuntos nas arestas). Em geral, tente Dinic primeiro e use push-relabel só se o tempo apertar.
