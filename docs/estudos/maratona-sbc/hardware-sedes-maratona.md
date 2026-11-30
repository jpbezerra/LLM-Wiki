# HARDWARE E AMBIENTE DAS SEDES DA MARATONA

**Capítulo 8 da revista:** *Hardware das Sedes da Maratona SBC: Política, Realidade Brasileira e Panorama Latino-Americano* (Bruno Ribas).

**Referências aprofundadas (atribuídas por tema):** Morais & Ribas (2019), *Maratona-Linux*; Santos & Ribas (2025), *Maratona Linux: a tale of upgrading from Ubuntu 20.04 to 22.04* (arXiv 2510.15263); de Campos & Ferreira (2004), *BOCA*; notas de versão do Ubuntu 26.04 LTS; requisitos do VS Code, IntelliJ/JetBrains; Geany, GNU Emacs, Vim, Code::Blocks, gedit; Linux PSI (*Pressure Stall Information*); TrendForce (preço de memória em 2026); ICPC Foundation.

## 1. O ambiente de prova

Nas finais, todos os times usam **a mesma imagem de máquina**. Dois projetos sustentam isso:

- **BOCA** (de Campos & Ferreira, 2004): sistema web de apoio a competições — submissão, correção automática por *judge*, placar, balões. É o juiz usado historicamente nas maratonas brasileiras.
- **Maratona-Linux** (Morais & Ribas, 2019): distribuição/ambiente baseado em Ubuntu que padroniza compiladores, IDEs e restrições de rede. Santos & Ribas (2025) contam os desafios da migração do Ubuntu 20.04 para o 22.04 (pacotes, compatibilidade, tempo de preparo).

## 2. Editores e IDEs: o que a sede precisa suportar

| Categoria | Exemplos citados | Consideração de hardware |
|---|---|---|
| Editores leves | Vim, GNU Emacs, gedit, Geany | Rodam em máquinas fracas |
| IDEs de peso médio | Code::Blocks, VS Code | Requisitos moderados de RAM |
| IDEs pesadas | IntelliJ IDEA, CLion, PyCharm | Muita RAM e CPU; indexação inicial lenta |

A política é: **liberar a ferramenta apenas se a máquina da sede aguentar**; caso contrário, a lista de editores é reduzida.

## 3. Medindo se a máquina aguenta: PSI

O **Pressure Stall Information** do kernel Linux (`/proc/pressure/{cpu,memory,io}`) mede o **tempo em que tarefas ficaram paradas esperando** recursos, em vez de só o uso. Valores como `some avg10=...` mostram a porcentagem de tempo com pelo menos uma tarefa bloqueada. É um indicador melhor de "a máquina está sofrendo" do que a utilização de CPU ou RAM sozinha, bom para dimensionar laboratórios.

## 4. Economia: o mercado de memória

A reportagem da TrendForce sobre a demanda de servidores de IA elevando os preços de memória em 2026 explica por que **RAM e SSD ficaram mais caros** — um custo real para sedes que precisam renovar laboratórios com orçamento fixo.

## 5. O panorama

O capítulo compara a realidade brasileira (laboratórios universitários heterogêneos, política de padronização) com a América Latina, no contexto do ICPC Latin America. A conclusão prática: **a imagem de software deve ser pensada para o pior hardware aceitável**, e não para o melhor.

!!! tip "Para um estudante-organizador"
    Defina uma máquina de referência mínima, teste a imagem nela com carga real (compilação + IDE + navegador de documentação), e acompanhe PSI de memória durante o teste.
