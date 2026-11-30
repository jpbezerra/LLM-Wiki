# KMP COMO AUTÔMATO

**Capítulo 1 da revista:** *A Interpretação de Autômatos para o Algoritmo KMP* (Arthur Botelho, Leonardo Riether).

**Referências aprofundadas aqui:** Botelho, *The automaton interpretation for the KMP algorithm*; Riether, *KMP: the automaton interpretation* e o *KMP simulator* (leoriether.github.io).

## 1. O problema e a ideia

Dado um padrão $P$ de tamanho $m$ e um texto $T$ de tamanho $n$, encontrar todas as ocorrências de $P$ em $T$. O KMP resolve em $O(n+m)$ usando a **função de falha** (ou *prefix function*) $\pi$:

$$\pi[i] = \text{tamanho do maior prefixo próprio de } P[0..i] \text{ que também é sufixo de } P[0..i].$$

A visão tradicional é "se der mismatch, volte para $\pi[j-1]$". A **interpretação de autômato** reformula isso: o KMP simula um **DFA** cujos estados são $0,1,\dots,m$ (quantos caracteres do padrão já casaram) e cuja transição $\delta(j, c)$ diz para qual estado ir ao ler o caractere $c$.

## 2. Construindo o DFA a partir de $\pi$

$$\delta(j,c)=\begin{cases} j+1 & \text{se } j<m \text{ e } P[j]=c\\ \delta(\pi[j-1],c) & \text{se } j>0 \text{ e } P[j]\neq c\\ 0 & \text{se } j=0 \text{ e } P[0]\neq c\end{cases}$$

Ou seja: a transição de falha **reaproveita** a linha do estado $\pi[j-1]$, que já foi calculada. Isso dá uma construção em $O(m\cdot|\Sigma|)$, com $|\Sigma|$ o tamanho do alfabeto, e uma varredura do texto em exatamente $n$ passos (sem laço de retrocesso).

!!! example "Padrão `abab`"
    $\pi=[0,0,1,2]$, estados 0–4. No estado 3 (já casou `aba`), lendo `b` vai para 4 (ocorrência completa). Lendo `a` há mismatch: usa-se a linha do estado $\pi[2]=1$, onde $P[1]=\texttt{b}\neq\texttt{a}$, e de novo a linha de $\pi[0]=0$, onde `a` leva ao estado 1. Logo $\delta(3,a)=1$. Conferir a tabela completa no simulador de Riether é um bom exercício.

## 3. Por que essa visão importa

- **Complexidade clara:** cada caractere do texto causa *uma* transição; a amortização do KMP clássico (potencial = $j$) fica óbvia.
- **Generaliza:** o mesmo DFA vira o **autômato de Aho-Corasick** (vários padrões, árvore de prefixos + links de falha) e permite **DP sobre autômato** (contar strings de tamanho $L$ que contêm/evitam um padrão: estado da DP = estado do DFA).
- **Problemas de competição:** contar strings que evitam um padrão, achar menor string que contém vários padrões, e períodos de prefixos ($i-\pi[i]$ é o menor período).

## 4. Aprofundamento: propriedades úteis de $\pi$

1. **Período:** se $p=i+1-\pi[i]$ divide $i+1$, então $P[0..i]$ é $(i+1)/p$ repetições de um bloco de tamanho $p$.
2. **Todos os *borders*:** os prefixos que também são sufixos de $P[0..i]$ são $\pi[i], \pi[\pi[i]-1], \dots$ (a *cadeia de falha*).
3. **Equivalência com a função Z:** $\pi$ e $Z$ são conversíveis em $O(n)$.

!!! tip "Para estudar"
    Rodar o *KMP simulator* de Riether com `aabaab` e `abababc` e desenhar o DFA no papel antes de olhar a resposta.

## 5. Código completo e prova de complexidade

```cpp
vector<int> prefix_function(const string &p) {
    int m = p.size(); vector<int> pi(m, 0);
    for (int i = 1; i < m; i++) {
        int j = pi[i-1];
        while (j > 0 && p[i] != p[j]) j = pi[j-1];
        if (p[i] == p[j]) j++;
        pi[i] = j;
    }
    return pi;
}
// ocorrências de p em t: calcule pi de p + '#' + t e procure pi[i] == |p|
```

**Por que é $O(m)$:** $\pi[i]\le\pi[i-1]+1$, então $j$ cresce no máximo 1 por iteração do `for`, e cada passo do `while` o reduz em pelo menos 1. Como $j\ge 0$, o total de passos do `while` é limitado pelo total de incrementos, ou seja, $O(m)$.

### Construindo o DFA explicitamente

```cpp
// aut[j][c]: próximo estado a partir do estado j lendo c (alfabeto de 26 letras)
vector<array<int,26>> build_dfa(const string &p) {
    int m = p.size(); auto pi = prefix_function(p);
    vector<array<int,26>> aut(m + 1);
    for (int j = 0; j <= m; j++)
        for (int c = 0; c < 26; c++) {
            if (j < m && p[j] - 'a' == c) aut[j][c] = j + 1;
            else aut[j][c] = j == 0 ? 0 : aut[pi[j-1]][c];
        }
    return aut;
}
```

O estado $m$ (padrão completo) também tem transições (usa $\pi[m-1]$), o que permite achar ocorrências sobrepostas.

## 6. DP sobre o autômato: o uso mais poderoso

Contar strings de comprimento $L$ sobre um alfabeto de tamanho $\sigma$ que **não contêm** o padrão $P$:

$$f[\ell+1][\delta(j,c)] \mathrel{+}= f[\ell][j]\quad\text{para todo estado } j<m,\ c\in\Sigma\ \text{com}\ \delta(j,c)<m.$$

Resposta: $\sum_{j<m} f[L][j]$. Custo $O(L\,m\,\sigma)$. Como a transição é linear, para $L$ enorme usa-se **exponenciação de matriz** $m\times m$: $O(m^3\log L)$.

!!! example "Evitar `aa` em strings binárias"
    $P=\texttt{aa}$, estados $\{0,1\}$: de 0, `a`→1, `b`→0; de 1, `a`→morto, `b`→0. A matriz é $\begin{pmatrix}1&1\\1&0\end{pmatrix}$ e o número de strings de tamanho $L$ é um Fibonacci. Exatamente a contagem clássica de binários sem dois 1s seguidos.

## 7. Generalizações

| Estrutura | Para quê | Relação com KMP |
|---|---|---|
| Aho–Corasick | Vários padrões ao mesmo tempo | Trie + links de falha (falha = $\pi$ generalizado) |
| Função Z | Prefixos comuns em cada posição | Equivalente a $\pi$ em informação |
| Suffix automaton | Todas as substrings | Autômato mínimo de sufixos |
| Hashing | Comparação probabilística | Alternativa, sem prova determinística |

## 8. Problemas para praticar

- CSES: *String Matching*, *Finding Borders*, *Finding Periods*, *Pattern Positions*.
- Codeforces 126B *Password* (border que também aparece no meio).
- DP com autômato: contar strings que evitam/contêm um padrão (módulo $10^9+7$).
