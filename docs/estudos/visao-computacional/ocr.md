# OCR: LER TEXTO EM IMAGENS

OCR (*optical character recognition*) transforma a foto de um texto em texto de verdade, que se pode buscar, somar e copiar. Parece problema resolvido. Em página limpa, é. Em foto de cupom amassado, não.

## Duas tarefas: achar e ler

O caminho clássico separa o trabalho:

```mermaid
flowchart LR
  A[Imagem] --> B[Arrumar: girar, limpar] --> C[Achar as linhas] --> D[Ler cada linha] --> E[Pôr em ordem]
```

**Achar** é um problema de [segmentação](segmentacao.md). O **DBNet** (2019), muito usado, marca quais pixels são texto e agrupa os vizinhos. Para duas linhas próximas não virarem uma só, ele aprende a marcar um miolo mais estreito que o texto e depois o alarga de volta.

**Ler** é o mais interessante, porque o texto não tem tamanho fixo.

## Ler sem saber onde cada letra está: CTC

O **CRNN** (2015) fatia a linha em colunas estreitas e, para cada uma, pergunta "que letra é esta?". Uma letra larga ocupa várias colunas, e entre letras há espaço. Então a saída crua é assim:

```
--hh-e-l-ll-oo--
```

O traço é um símbolo especial, o **branco**, que quer dizer "nada aqui". Para chegar à palavra:

1. juntam-se as repetidas vizinhas;
2. apagam-se os brancos.

O resultado é `hello`. O branco no meio é o que permite escrever duas letras iguais seguidas: `l-ll` vira `ll`, enquanto `lll` viraria só `l`.

No treino, só se sabe a palavra, e não a posição de cada letra. O **CTC** contorna isso somando a probabilidade de **todos** os caminhos que dão a palavra certa:

$$
p(\text{palavra}) = \sum_{\text{caminhos que viram a palavra}} \ \prod_t p_t(\text{símbolo})
$$

!!! example "Por que somar os caminhos importa"
    Duas colunas. Em cada uma, a rede dá 40% para "a" e 60% para o branco.

    | Caminho | Probabilidade | Vira |
    |---|---|---|
    | branco, branco | $0{,}6 \cdot 0{,}6 = 0{,}36$ | (vazio) |
    | a, branco | $0{,}4 \cdot 0{,}6 = 0{,}24$ | a |
    | branco, a | $0{,}6 \cdot 0{,}4 = 0{,}24$ | a |
    | a, a | $0{,}4 \cdot 0{,}4 = 0{,}16$ | a |

    O caminho mais provável é o vazio, com 36%. Mas a **palavra** mais provável é "a": $0{,}24 + 0{,}24 + 0{,}16 = 64\%$.

O CTC tem uma qualidade que voltou a ser valorizada: cada letra da saída está presa a um pedaço da imagem.

## Ler como quem escreve

O **TrOCR** (Microsoft, 2021) trocou o CTC por um Transformer que olha a linha e **escreve** o texto, um pedaço por vez, como um modelo de linguagem. Ele usa o contexto: se a letra está borrada, a palavra em volta ajuda. Foi muito bem em letra cursiva.

O **Donut** (2021) foi além e dispensou as etapas. Recebe a página inteira e devolve já os campos, em JSON:

```json
{"itens": [{"nome": "Café torrado 500 g", "preco": "21,90"}], "total": "63,46"}
```

É a mesma ideia dos [modelos que conversam sobre imagens](imagem-e-texto.md#da-comparacao-para-a-conversa), especializada em documentos.

## Hoje: modelos pequenos que leem a página inteira

Em 2025 e 2026, o que era OCR virou *document parsing*: devolver a página em Markdown, com tabelas, fórmulas e ordem de leitura. O curioso é que os melhores são **pequenos**. O PaddleOCR-VL-1.8 (dezembro de 2026) tem 0,9 bilhão de parâmetros e, no teste dos próprios autores, faz 97,4 no OmniDocBench, à frente de modelos gerais muito maiores.

Ele trabalha em duas etapas: um modelo acha os blocos e a ordem, e outro lê cada bloco. O pipeline clássico não morreu, só ficou mais esperto.

!!! warning "97% não quer dizer resolvido"
    O OmniDocBench já está quase no teto, e usa páginas limpas. O PureDocBench (maio de 2026) refez o teste com 40 modelos, incluindo páginas fotografadas de verdade. A melhor média foi **74 em 100**, e na trilha das fotos ninguém passou de 72. Modelos especializados perderam uns 14 pontos entre a página limpa e a foto.

## O erro perigoso: inventar com boa letra

Um OCR clássico que não entende a palavra cospe lixo: `Pio francêo`. Você vê que está errado. Um modelo de linguagem tende a escrever algo que **faz sentido**, mesmo que não esteja na página.

Um estudo de julho de 2026 mediu isso com imagens de palavras embaralhadas de propósito. Contou em quantos casos o modelo "consertava" a palavra, em vez de copiar o que via:

| Modelo | "Corrigiu" por conta própria |
|---|---|
| Tesseract e docTR (clássicos) | 0% |
| Gemini 3 Flash | 0% |
| PaddleOCR-VL-1.5 | 8% |
| DeepSeek-OCR 2 | 14% |
| GPT-5.4 mini | 24% |
| olmOCR 2 | 59% |

A variação é enorme, inclusive entre os especializados em OCR. Pedir "não corrija erros" reduziu o problema, mas não acabou com ele. Em nome próprio, código, remédio ou valor, isso é grave, porque o erro não chama atenção.

## Testando: o que a foto faz com a leitura

Fiz um cupom, estraguei de três jeitos e li com o **Tesseract**, um OCR clássico e gratuito. Depois corrigi a imagem antes de ler:

![Quatro versões do mesmo cupom, limpa, pequena, torta e com sombra, com a taxa de erro antes e depois da correção](imagens/ocr-defeitos.webp)

*A porcentagem é a taxa de erro por caractere.*

| Defeito | Erro | Correção | Erro depois |
|---|---|---|---|
| Nenhum | 0% | — | 0% |
| Pequena e com ruído | 6,5% | ampliar 3,3 vezes | 0,4% |
| Torta em 9° | 8,0% | achar o ângulo e girar | 0,7% |
| Sombra forte | 23,6% | dividir pelo fundo estimado | 5,5% |

O modelo não mudou. Quem melhorou foi a imagem.

O RapidOCR, um leitor por rede neural, teve o perfil oposto na mesma imagem: com a sombra, errou só 0,4% sem nenhuma correção (sem contar os acentos). Com a imagem torta, leu bem as palavras, mas os preços foram parar na linha errada quando juntei os pedaços. E o modelo que testei é de chinês e inglês, então perdia o til e outros acentos. **Confira sempre se o modelo foi treinado em português.**

!!! example "Um erro de 1 caractere que muda tudo"
    Na versão pequena, o Tesseract leu o café como **21,80** em vez de 21,90. Nada indica que está errado.

    Mas o cupom traz a própria conferência. O total diz 63,46, e a soma dos itens lidos não bate. **Regra de negócio pega o que o OCR não pega**: some os itens, valide o dígito do CPF, confira se a data existe.

## Como se mede

$$
\text{CER} = \frac{\text{trocas} + \text{inserções} + \text{remoções}}{\text{caracteres do texto certo}}
$$

O **WER** é a mesma conta por palavra.

A média engana. Ler "R\$ 1.250,00" como "R\$ 1.260,00" é um CER de 9%, e a única informação que importava está errada. Para documentos, meça **campo por campo**: em quantos cupons o total saiu exatamente certo?

## Qual usar

| Situação | Ponto de partida |
|---|---|
| PDF que já tem texto selecionável | nenhum OCR: extraia o texto direto |
| Página limpa, muito volume, só CPU | Tesseract ou PP-OCR |
| Foto de celular, placa, embalagem | PP-OCR ou outro por rede neural |
| Tabelas, fórmulas, várias colunas | modelo de documento, como o PaddleOCR-VL |
| Extrair campos de layouts variados | OCR e depois um LLM sobre o texto |
| Cópia fiel, com valor legal ou médico | OCR clássico, com conferência humana |

Na penúltima linha, o mesmo estudo da invenção de texto testou as duas opções na extração de códigos de produto. Ler com OCR e passar o **texto** ao LLM deu F1 mediano de 93,5%. Mandar a **imagem** direto deu 68,6%.

## Fontes

- Shi et al., [CRNN](https://arxiv.org/abs/1507.05717) (2015), com a explicação do CTC; Liao et al., [DBNet](https://arxiv.org/abs/1911.08947) (2019).
- Li et al., [TrOCR](https://arxiv.org/abs/2109.10282) (2021); Kim et al., [Donut](https://arxiv.org/abs/2111.15664) (2021).
- [PaddleOCR-VL-1.8](https://arxiv.org/abs/2612.04209) (2026), com os números medidos pelos autores.
- [PureDocBench](https://arxiv.org/abs/2605.07492) (2026).
- [*Do VLMs Read or Rewrite?*](https://arxiv.org/abs/2607.21617) (2026).
- O cupom e os testes foram feitos para esta página, com uma imagem por defeito.
