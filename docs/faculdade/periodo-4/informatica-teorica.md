# INFORMÁTICA TEÓRICA

!!! info "Referência"
    Material baseado no curso de Informática Teórica (Teoria da Computação) do CIn/UFPE — [cin.ufpe.br/~if689/1-2025](https://www.cin.ufpe.br/~if689/1-2025/), seguindo de perto o livro *Introduction to the Theory of Computation* de Michael Sipser (pág. 305 a 323 para a parte de complexidade).

Este material percorre a teoria da computação clássica: o que é um algoritmo e o que significa um problema ser "resolvível"; os modelos de computação cada vez mais poderosos (autômatos finitos, autômatos com pilha, máquinas de Turing); e as duas grandes perguntas que a área procura responder — **o que pode ser computado** (computabilidade/decidibilidade) e **o que pode ser computado de forma eficiente** (complexidade).

## Conteúdo

- [Linguagens regulares](informatica-teorica/linguagens-regulares.md) — autômatos finitos, não-determinismo, expressões regulares e lema do bombeamento.
- [Linguagens livres do contexto](informatica-teorica/linguagens-livres-do-contexto.md) — gramáticas, forma normal de Chomsky e autômatos com pilha.
- [A tese de Church-Turing](informatica-teorica/tese-de-church-turing.md) — máquinas de Turing, variantes e a definição formal de algoritmo.
- [Decidibilidade](informatica-teorica/decidibilidade.md) — linguagens decidíveis e problemas indecidíveis.
- [Redutibilidade](informatica-teorica/redutibilidade.md) — reduções, histórias de computação, PCP e redução por mapeamento.
- [Complexidade de tempo](informatica-teorica/complexidade-de-tempo.md) — notações assintóticas, P, NP e NP-completude.

## Conceitos Iniciais

Antes de entrar nos modelos formais, vale fixar o vocabulário que vai aparecer o tempo todo no resto da disciplina.

Um **método** é um conjunto organizado de passos ou estratégias usado para resolver um problema ou alcançar um objetivo. Um **algoritmo** é a versão precisa dessa ideia: uma sequência finita, precisa e ordenada de instruções que leva à solução de um problema específico. Formalmente, é um método eficaz expresso como uma lista finita de instruções bem definidas para o cálculo de uma função — a partir de um estado inicial e de uma entrada, as instruções descrevem uma computação que avança por um número finito de estados sucessivos bem definidos até produzir uma saída e parar em um estado final.

!!! tip "Algoritmo como máquina de estados"
    Essa definição já antecipa o fio condutor de toda a disciplina: um algoritmo pode ser visto como uma **máquina de estados**. Os modelos que vamos estudar (autômatos finitos, autômatos com pilha, máquinas de Turing) são justamente formalizações cada vez mais poderosas dessa ideia.

### Solubilidade de problemas

Um problema é **solúvel** quando existe um método ou algoritmo que chega a uma conclusão para ele, e é **insolúvel** quando não existe nenhum método ou algoritmo capaz de produzir uma resposta. Resolver um problema matemático, nesse sentido, é aplicar um método/algoritmo para encontrar uma solução, caso ela exista.

Um caso particularmente importante é o dos **problemas de decisão**: problemas cuja resposta é simplesmente sim ou não. Foi justamente a definição de Alan Turing para as máquinas de Turing que permitiu uma definição *exata* de decidibilidade — e, com ela, a possibilidade de demonstrar que certos problemas são, de fato, indecidíveis. Isso ajudou a formalizar matematicamente o próprio conceito de algoritmo.

| Tipo de problema de decisão | Definição |
| --- | --- |
| **Decidível** | É um problema de decisão e é solúvel: existe um algoritmo que sempre termina com a resposta correta (sim/não). |
| **Indecidível** | É um problema de decisão e é insolúvel: não existe nenhum algoritmo que resolva o problema para todas as entradas. |

!!! example "Dois problemas históricos indecidíveis"
    - **Entscheidungsproblem**: existe um algoritmo que, dado qualquer enunciado matemático formal em lógica de primeira ordem, determina se ele é verdadeiro ou falso?
    - **10º problema de Hilbert**: existe um algoritmo que decide se uma equação diofantina tem solução (raízes inteiras)?

    Ambos acabaram se revelando indecidíveis — e a própria tentativa de resolvê-los é o que motivou Church e Turing a formalizar o conceito de algoritmo.
