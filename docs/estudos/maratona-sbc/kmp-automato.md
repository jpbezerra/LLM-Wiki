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
