# KMP COMO AUTÔMATO

**Capítulo 1 da revista:** *A Interpretação de Autômatos para o Algoritmo KMP* (Arthur Botelho e Leonardo Riether, UnB).

**Referências do capítulo (5):** Botelho, *The automaton interpretation for the KMP algorithm* (Codeforces blog 146191); Riether, *KMP: the automaton interpretation* (post) e *KMP simulator*; *Caderno de problemas* e *Editorial* da Fase Zero da Maratona SBC 2025.

!!! note "Fonte"
    Esta página foi escrita depois de ler o PDF do capítulo. A parte "O que o capítulo diz" segue o artigo; "Aprofundamento" é material meu, a partir de conhecimento geral de algoritmos.

## O que o capítulo diz

**Problema:** casamento de cadeias — dados texto $S$ e padrão $P$, achar todas as subcadeias de $S$ iguais a $P$.

### 1. Um NFA simples

Constrói-se um autômato não-determinístico com $|P|+1$ estados em sequência ($0\ldots|P|$). O estado $i<|P|$ tem uma aresta para $i+1$ consumindo $P_i$; o estado 0 tem um **laço que consome qualquer caractere** ($\Sigma$); o estado $|P|$ aceita. A leitura é vista como **threads**: o laço do estado 0 cria uma nova thread a cada caractere (sempre pode começar um casamento), threads sem aresta compatível "morrem", e uma thread que chega a $|P|$ é um casamento (inclusive sobrepostos).

!!! example "Exemplo do artigo: $P=S=\texttt{abaa}$"
    Threads ativas após cada letra lida: `a` → $\{0,1\}$; `b` → $\{0,2\}$; `a` → $\{0,1,3\}$; `a` → $\{0,1,4\}$ (casamento no estado 4, a thread do estado 1 morre).

Simulação ingênua custa $O(|S|\cdot|P|)$.

### 2. Líder e vizinho

- Só há $|P|+1$ configurações alcançáveis. A **thread líder** (a mais avançada, no estado $i$) determina todas as outras: as threads à esquerda são consequência de que os últimos $i$ caracteres lidos casam com o prefixo de tamanho $i$ de $P$.
- Quando o líder falha, o novo líder é o **vizinho**: a thread ativa mais avançada depois do líder. Se o vizinho também falha, tenta-se o vizinho do vizinho, até casar ou voltar ao estado 0.
- Pré-calcula-se `vizinho[i]` (o estado da thread vizinha quando o líder está em $i$). Isso é exatamente a **função de prefixo** $\pi$: `vizinho[i]` $=\pi[i]$, o maior prefixo-sufixo.

### 3. Complexidade (argumento amortizado do artigo)

A cada caractere lido o líder avança no máximo 1. Cada falha troca o líder pelo vizinho, que é um estado **menor** ($\text{vizinho}[l]<l$). Como a posição não pode ficar negativa, o total de decrementos não passa do total de incrementos: no máximo $2|S|$ transições na busca e $2|P|$ no pré-cálculo, logo $O(|S|+|P|)$.

### 4. O DFA explícito e por que ele importa

O argumento amortizado **quebra quando o processamento ramifica**: (1) **DP sobre cadeias**, ao testar vários caracteres no fim de uma cadeia; (2) **busca em grafos** que mantém uma cadeia, ramificando por aresta. Nesses casos pré-calcula-se, para todo estado e todo caractere do alfabeto, o próximo líder: o **DFA do KMP**, com transições em $O(1)$.

!!! tip "Caso real citado"
    Problema B (*Busca Periódica*) da Fase Zero da Maratona SBC 2025: achar a periodicidade mínima de cadeias formadas por caminhos a partir da raiz de uma árvore. Com o vetor `vizinho` amortizado, a DFS na árvore estoura o tempo; a solução oficial constrói o DFA e roda em $O(26\cdot N)$.

## Aprofundamento

### Função de prefixo e ligação com o DFA

$$\pi[i]=\text{tamanho do maior prefixo próprio de } P[0..i] \text{ que também é sufixo de } P[0..i].$$

$$\delta(j,c)=\begin{cases} j+1 & \text{se } j<m \text{ e } P[j]=c\\ \delta(\pi[j-1],c) & \text{se } j>0 \text{ e } P[j]\neq c\\ 0 & \text{se } j=0 \text{ e } P[0]\neq c\end{cases}$$

A linha de falha **reaproveita** a linha de $\pi[j-1]$, já calculada, o que dá construção em $O(m\,|\Sigma|)$.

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

!!! example "Padrão `abab`"
    $\pi=[0,0,1,2]$. No estado 3 (casou `aba`), lendo `b` vai para 4. Lendo `a` há mismatch e usa-se a linha do estado $\pi[2]=1$, onde $P[1]=\texttt{b}\neq\texttt{a}$, depois a linha de $\pi[0]=0$, onde `a` leva a 1. Logo $\delta(3,a)=1$.

### Propriedades úteis de $\pi$

1. **Período:** se $p=i+1-\pi[i]$ divide $i+1$, então $P[0..i]$ é repetição de um bloco de tamanho $p$.
2. **Todos os *borders*:** $\pi[i],\ \pi[\pi[i]-1],\dots$ (cadeia de falha).
3. **Equivalência com a função Z** em $O(n)$.

### DP sobre o autômato

Para contar strings de comprimento $L$ que **não contêm** $P$:

$$f[\ell+1][\delta(j,c)] \mathrel{+}= f[\ell][j]\quad\text{para todo } j<m,\ c\in\Sigma\ \text{com}\ \delta(j,c)<m.$$

Custo $O(L\,m\,\sigma)$; para $L$ gigante, exponenciação de matriz $m\times m$ em $O(m^3\log L)$. Exemplo: evitar `aa` em strings binárias dá a matriz $\begin{pmatrix}1&1\\1&0\end{pmatrix}$, ou seja, Fibonacci.

### Generalizações

| Estrutura | Para quê |
|---|---|
| Aho–Corasick | Vários padrões (trie + links de falha) |
| Função Z | Prefixos comuns por posição |
| Suffix automaton | Todas as substrings |

### Para praticar

CSES *String Matching*, *Finding Borders*, *Finding Periods*; CF 126B *Password*; e o problema *Busca Periódica* da Fase Zero 2025 (caderno e editorial citados acima).
