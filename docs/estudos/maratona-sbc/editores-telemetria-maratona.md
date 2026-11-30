# EDITORES DE TEXTO NA MARATONA: TELEMETRIA DE DOIS CICLOS

**Capítulo 3 da revista:** *Da Subregional ao Pódio: Perfis de Editores em Dois Ciclos da Maratona SBC* (Bruno Ribas, UnB). "Editores" aqui são **editores de código/IDEs**, não autores de problemas.

**Referências do capítulo (11):** Santos & Ribas (2025, *Maratona Linux*, arXiv 2510.15263); de Campos & Ferreira (2004, BOCA); Geany; GNU Emacs; JetBrains (IntelliJ, CLion, PyCharm); Visual Studio Code; Morais & Ribas (2019, *Maratona-Linux*); Semenkin et al. (2024, *Full Line Code Completion*, arXiv 2405.08704); Code::Blocks; gedit; Vim; e os placares públicos do ScoreLATAM.

!!! note "Fonte"
    Escrita depois de ler o PDF. Os números abaixo são do artigo, que é descritivo e **não busca relação causal** entre ferramenta e desempenho.

## Dados e método

- O sistema de julgamento **BOCA** e o ambiente **Maratona Linux** (Ubuntu com os editores pré-instalados) coletam em cada máquina das sedes o tempo agregado em que cada editor ficou aberto, mais um instantâneo de CPU/RAM.
- Dois ciclos (2024–25 e 2025–26), três fases cada: **Primeira Fase** (regional brasileira), **Final Latam** e **PDA** (Programadores de América). Times: 855/495/40 no ciclo 24–25 e 1.047/578/52 no 25–26; mais de 3.000 registros.
- Critério: um editor conta como usado se ficou aberto **≥ 60 min** de 300. Um time pode usar mais de um editor.
- As fases formam um **funil** (não são amostras independentes); a unidade que se repete é o ciclo. A Primeira Fase é essencialmente brasileira; Final e PDA cobrem a América Latina.

## Achados

1. **VS Code domina:** 73% a 83% dos times em todas as fases e ciclos.
2. **Vim sobe no PDA:** 5%–7% na Regional/Final, mas 27,5% (2025) e 19,2% (2026) no PDA, ou 3–5×.
3. **"Vale dos IDEs":** entre os 30 melhores, IntelliJ IDEA e PyCharm **não aparecem em nenhum dos seis eventos**; CLion e Code::Blocks aparecem com no máximo 10%, tipicamente abaixo de 4%. IDEs robustos (IntelliJ/Code::Blocks) somam 35%–37% nas fases abertas, mas só 5,8%–12,5% no PDA. O Vim ocupa o espaço no Top-30, com **23% a 37%** em todas as seis competições.
4. **Perfis por país (Final Latam 2025):** Brasil tem a maior adoção de Vim (21,2%), 0% de Code::Blocks e o menor PyCharm (1,5%). Cuba e Bolívia usam muito Code::Blocks (54,5% e 42,1%). Colômbia é a mais "IntelliJ" (29,3% CLion + 31,7% PyCharm). Argentina tem nicho de Geany (22,8%). México e Chile concentram-se em VS Code (82% e 84%). No PDA 2026, 50% das equipes brasileiras (12) usaram Vim.
5. **Estagnação e ausências:** Code::Blocks ficou 5 anos sem versão estável (20.03 em 2020 → 25.03 em 2025) e, como a imagem é Ubuntu 24.04, as máquinas têm a 20.03; ainda assim aparece em 11%–21% dos times brasileiros — hábito de disciplinas introdutórias. Geany segue ativo (2.0 em 2023, 2.1 em 2025). O Emacs, apesar de ativo, nunca passou de 5%: falta o setup mínimo, o debugger gráfico e as extensões prontas do VS Code.
6. **CLion subiu** (8,8%→12,5% na Regional; 12,1%→16,4% na Final), na contramão do vale, coincidindo com o *Full Line Code Completion* da JetBrains (completamento de código por IA local). Pergunta em aberto: ajuda ou atrapalha numa prova cronometrada?

## Aprofundamento

### Como ler esses números

- **Associação não é causa:** o caminho plausível é inverso — quem treina muito prefere editores ágeis. É o mesmo cuidado do artigo.
- **gedit é medida de disponibilidade:** cai de 37,5% (2025) para 5,8% (2026) conforme o default da imagem do PDA.
- **Seleção por funil:** os melhores do PDA já são os melhores das fases anteriores, então comparar fases mistura efeito de ferramenta com efeito de seleção.

### Dica prática de treino (leitura do autor)

O modal de quem chega ao topo é o VS Code; vale incluir um editor leve (Vim, gedit ou Geany) no repertório, porque a prova roda numa imagem padronizada em que o ambiente de casa não existe.

### Projetos de infraestrutura citados

| Projeto | Papel |
|---|---|
| **BOCA** (2004) | Sistema web de apoio a competições: submissão, julgamento, placar |
| **Maratona-Linux** (2019) | Ambiente Linux padronizado com compiladores e editores |
| Migração 20.04→22.04 (2025) | Relato dos desafios de atualizar a imagem |
