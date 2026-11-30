# OFFLOAD COGNITIVO, IA E PROGRAMAÇÃO COMPETITIVA

**Capítulo 2 da revista:** *Aprendizagem na Era do Offload Cognitivo e o Papel da Programação Competitiva* (Gabriel P. Falcão, Mariana G. Ramires).

**Referências aprofundadas:** Sparrow, Liu & Wegner (2011); Gerlich (2025); Wing (2006); Jiang et al. (2026), Hou et al. (2024), Wang et al. (2024) — surveys de LLMs em engenharia de software; Stack Overflow Developer Survey 2025; Semenkin et al. (2024); Valovy & Buchalcevova (2023); Pereira Filho et al. (SBIE 2023); Fialho et al. (2025); Bortolini et al. (2025); Watanabe & França (2025); Silva (2006) e Satur & Silva (2020) sobre informação. As quatro últimas são de IA fora da computação (educação, saúde, judiciário); aparecem como contexto de uso da IA na sociedade.

## 1. O conceito: offload cognitivo

**Offload cognitivo** é delegar a um recurso externo (anotação, buscador, IA) uma tarefa que o cérebro faria. Não é ruim em si; o risco é **perder a prática** da habilidade delegada.

## 2. Evidências

### O efeito Google (Sparrow et al., *Science*, 2011)

Quando as pessoas esperam ter acesso futuro a uma informação, **lembram menos da informação em si** e mais de **onde encontrá-la**. É a "memória transativa" estendida à internet: o buscador vira parte do sistema de memória.

### IA e pensamento crítico (Gerlich, *Societies*, 2025)

Estudo com amostra mista (questionários + entrevistas) associa **maior uso de ferramentas de IA a menor pensamento crítico**, com o offload cognitivo como mediador, e efeito mais forte nos mais jovens. É **correlacional**: não prova causalidade (pessoas com menos hábito crítico podem usar mais IA).

### Pensamento computacional (Wing, CACM, 2006)

Defende que pensar computacionalmente (abstração, decomposição, algoritmos) é uma habilidade fundamental, "como ler, escrever e aritmética". É o argumento de fundo para a programação competitiva como treino: **resolver o problema** é o exercício.

## 3. LLMs na engenharia de software

| Fonte | Contribuição |
|---|---|
| Hou et al. (2024), revisão sistemática | Mapeia o uso de LLMs em tarefas de engenharia de software |
| Jiang et al. (2026) | Panorama de LLMs para geração de código |
| Wang et al. (2024) | LLMs para teste de software |
| Semenkin et al. (2024), JetBrains | Autocomplete de linha inteira rodando local no IDE |
| Valovy & Buchalcevova (2023) | Efeitos psicológicos da programação assistida por IA em estudantes e profissionais |
| Stack Overflow Survey 2025 | Adoção e confiança em IA entre desenvolvedores |
| Pereira Filho et al. (SBIE 2023) | Qualidade das respostas do ChatGPT a conteúdo de programação para iniciantes |

## 4. A tese para a programação competitiva

A maratona é um espaço onde a IA **não está disponível** na prova (e problemas são desenhados para exigir ideia, não só código). Isso a torna um ambiente de **treino deliberado**: o esforço de achar a solução sozinho é o que consolida o conhecimento. A pergunta que o capítulo levanta é **o que treinar** quando a IA resolve o mecânico: a modelagem, a análise de complexidade e a verificação de correção.

!!! warning "Cuidado ao ler os estudos"
    Quase todos os dados sobre IA e cognição são **recentes e correlacionais**, com autorrelato. Leia como hipótese forte, não como fato estabelecido.

## 5. Uma regra prática de estudo

1. Tente o problema sem ajuda por um tempo fixo.
2. Só depois peça pista (não a solução) à IA ou ao editorial.
3. Reimplemente do zero, sem copiar.
4. Anote o **padrão** (ex.: "mediana → busca binária + $\pm1$") num caderno de técnicas.

## 6. Aprofundando o efeito Google

Sparrow et al. (2011) usaram quatro experimentos. Em resumo (conforme o artigo): (1) pensar em questões difíceis ativa conceitos ligados a buscadores; (2) quem acreditava que a informação ficaria salva lembrava menos dela; (3) as pessoas lembravam melhor **onde** a informação estava salva do que o **conteúdo**; (4) lembravam melhor o caminho (pasta) do que o conteúdo. A leitura de **memória transativa** — saber quem/onde sabe — se estende ao buscador.

Limites: amostras de estudantes universitários, tarefas curtas de laboratório; replicações posteriores do efeito de "priming" por palavras tiveram resultado misto, então convém tratar o resultado como evidência sugestiva e não como lei.

## 7. Offload bom vs offload ruim

Distinção útil da psicologia da aprendizagem (conhecimento geral, não das referências):

- **Dificuldades desejáveis** (Bjork): recuperar a informação com esforço, espaçar o estudo e intercalar tipos de problema produzem retenção mais durável do que reler ou receber a resposta pronta.
- **Efeito de reversão da expertise:** apoios que ajudam iniciantes (exemplos resolvidos) atrapalham ou são desnecessários para quem já domina o tema.
- **Offload de rotina vs offload de raciocínio:** delegar sintaxe, boilerplate e formatação libera atenção; delegar a **modelagem do problema** elimina justamente a parte que se quer treinar.

## 8. Mapeando para programação competitiva

| Etapa do problema | Delegar à IA? |
|---|---|
| Lembrar sintaxe da STL | Sim, baixo risco |
| Gerar casos de teste e brute force | Com cuidado: você deve entender o brute |
| Achar a observação-chave | Evitar enquanto treina |
| Provar complexidade | Evitar; treina rigor |
| Depurar WA | Pedir pista, não correção |

## 9. Como ler os surveys de LLM em engenharia de software

Os três surveys (Hou, Jiang, Wang) são **mapeamentos da literatura**, não experimentos: mostram o que foi feito (código, teste, reparo), com viés para benchmarks como HumanEval. Já Semenkin et al. descrevem um sistema (autocomplete local de linha inteira) com métricas do produto. Esses tipos de evidência respondem perguntas diferentes: capacidade técnica da IA, e **não** efeito na aprendizagem humana, que é o assunto de Gerlich e de Valovy & Buchalcevova.

## 10. Perguntas abertas para estudar

1. O treino em maratona transfere para o trabalho real quando a IA faz parte do ambiente?
2. Que parte do esforço de resolução é "necessária" para aprender (ver *dificuldades desejáveis*)?
3. Como medir pensamento crítico de modo que não seja só autorrelato?
