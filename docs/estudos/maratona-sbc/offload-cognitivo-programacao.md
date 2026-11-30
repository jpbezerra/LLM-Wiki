# OFFLOAD COGNITIVO, IA E PROGRAMAÇÃO COMPETITIVA

**Capítulo 2 da revista:** *Aprendizagem na Era do Offload Cognitivo e o Papel da Programação Competitiva* (Gabriel P. Falcão e Mariana G. Ramires, UFMS).

**Referências do capítulo (15):** Fialho et al. (2025, IA na educação básica); Watanabe & França (2025, IA no judiciário); Bortolini et al. (2025, ética da IA na saúde); Jiang et al. (2026, LLMs para geração de código); Wang et al. (2024, LLMs para teste); Gerlich (2025); Stack Overflow Developer Survey 2025; Hou et al. (2024); Sparrow, Liu & Wegner (2011); Pereira Filho et al. (SBIE 2023); Valovy & Buchalcevova (2023); Malheiro da Silva (2006); Satur & Malheiro da Silva (2020); Nogueira & Pozzer (2023); Wing (2006).

!!! note "Fonte"
    Escrita após ler o PDF. As seções "O que o capítulo diz" seguem o artigo; "Aprofundamento" é conhecimento geral meu e está marcado como tal.

## O que o capítulo diz

### Tese

IA, em especial LLMs, está presente em educação básica, judiciário, medicina e, de forma ainda mais disruptiva, na computação. O **offload cognitivo** é o fenômeno em que o esforço analítico e o raciocínio são integralmente terceirizados à IA, reduzindo estímulos cognitivos essenciais (Gerlich, 2025). A **programação competitiva** é proposta como prática pedagógica de contraposição, em especial a Maratona SBC, que anualmente reúne milhares de estudantes de centenas de instituições.

### Dados e estudos citados

| Fonte | O que o capítulo reporta |
|---|---|
| Stack Overflow Survey 2025 | **84%** dos respondentes usam ou planejam usar IA no fluxo de desenvolvimento |
| Hou et al. (2024); Jiang et al. (2026); Wang et al. (2024) | LLMs aplicados a geração/compreensão de código, documentação, testes, depuração e manutenção |
| Sparrow, Liu & Wegner (2011) | **Efeito Google**: tende-se a memorizar menos o que se acredita poder recuperar depois por meios digitais |
| Pereira Filho, Souza & Paula (SBIE 2023) | ChatGPT acertou **mais de 80%** de questões de programação introdutória, mas deu soluções excessivamente complexas ou sem explicação |
| Valovy & Buchalcevova (2023) | Estudo com **38 estudantes** de engenharia de software e **5 profissionais** (GenAI como ChatGPT e Copilot); percepção geral positiva, mas **80% (4 de 5)** dos estudantes entrevistados disseram que aprenderiam melhor os fundamentos sem a interferência inicial da IA |
| Malheiro da Silva (2006) | Informação só ganha sentido quando interpretada e apropriada pelo sujeito |
| Satur & Malheiro da Silva (2020) | A sociedade exige competências para localizar, compreender, avaliar criticamente e usar informação |
| Nogueira & Pozzer (2023) | Em um projeto preparatório para a Maratona, participantes relataram evolução no desempenho e na percepção do próprio aprendizado |
| Wing (2006) | Pensamento computacional como habilidade fundamental |

### Argumentos

1. A IA virou parte do cotidiano ("vibe coding": foco em formular o problema e avaliar soluções), então a pergunta deixa de ser *se* usar e passa a ser **como incorporá-la sem comprometer competências fundamentais**.
2. A aprendizagem em computação ocorre durante a resolução de problemas: formular hipóteses, achar erros, comparar abordagens, refinar.
3. O **raciocínio computacional** (abstração, decomposição, reconhecimento de padrões, algoritmos) fica *mais* relevante: quanto menor o esforço para produzir código, maior a importância de entender o problema que o código resolve.
4. A programação competitiva dá problemas **inéditos**, erros como parte natural do processo, análise de complexidade e decisão sob restrições.
5. **Exemplo do artigo:** um LLM sugere rapidamente um Dijkstra correto, mas modelar o problema como grafo, ver que as restrições permitem o algoritmo, avaliar a complexidade e verificar a correção continuam sendo do estudante.
6. A IA pode atuar como **tutor** no treino (explicar conceitos, sugerir testes, analisar implementações), mas nas competições oficiais consultas externas são proibidas.

## Aprofundamento (conhecimento geral meu)

### Limites das evidências

- O estudo de Valovy & Buchalcevova tem amostra pequena e os 80% referem-se a **4 de 5** estudantes entrevistados: serve como sinal qualitativo, não como estatística.
- O número de 84% do Stack Overflow mede **adoção**, não efeito sobre a aprendizagem.
- O efeito Google (2011) é um estudo de laboratório com estudantes; replicações de efeitos de priming tiveram resultados mistos, então convém tratá-lo como evidência sugestiva.

### Offload bom vs. ruim

- **Dificuldades desejáveis** (Bjork): recuperar com esforço, espaçar e intercalar tipos de problema produzem retenção mais durável do que receber a resposta pronta.
- **Efeito de reversão da expertise:** o apoio que ajuda iniciantes pode ser desnecessário a quem já domina o tema.
- **Rotina vs. raciocínio:** delegar sintaxe e boilerplate libera atenção; delegar a modelagem elimina o que se quer treinar.

| Etapa de um problema | Delegar à IA durante o treino? |
|---|---|
| Lembrar sintaxe/STL | Sim, baixo risco |
| Gerar casos de teste e brute force | Com cuidado, entendendo o brute |
| Achar a observação-chave | Evitar |
| Provar complexidade | Evitar |
| Depurar WA | Pedir pista, não correção |

### Perguntas em aberto

1. O treino de maratona transfere para o trabalho real quando a IA faz parte do ambiente?
2. Como medir pensamento crítico sem depender de autorrelato (Gerlich usa questionários)?
