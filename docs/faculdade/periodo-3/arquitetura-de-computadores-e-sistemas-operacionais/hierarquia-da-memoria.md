# HIERARQUIA DA MEMÓRIA

## Motivação

Idealmente, gostaríamos de uma memória **ilimitada e extremamente rápida**, capaz de armazenar todos os dados e programas necessários e de fornecê-los à CPU na mesma velocidade com que ela os processa. Na prática, essa memória ideal não existe: memórias rápidas (como SRAM) são caras e pequenas, enquanto memórias grandes e baratas (como discos) são lentas. Essa diferença de desempenho entre a CPU e a memória principal só tende a aumentar, já que a velocidade dos processadores cresce mais rápido do que a velocidade de acesso à memória. A hierarquia típica, da mais rápida/cara/pequena para a mais lenta/barata/grande, é: registradores (dentro da CPU) → cache L1 → cache L2 → memória principal → memória secundária (disco magnético, fita, CD-ROM).

??? note "Diagrama da hierarquia de memória"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20119.webp)

A solução adotada é organizar a memória em uma **hierarquia**: níveis sucessivos de memória, cada um menor, mais rápido e mais caro por byte do que o nível abaixo dele, e maior, mais lento e mais barato do que o nível acima. O objetivo é apresentar ao usuário a maior quantidade de memória possível ao custo da tecnologia mais barata, operando na velocidade oferecida pela tecnologia mais rápida. Um bloco é copiado entre níveis adjacentes em um determinado instante de tempo (dos dados são transferidos de um nível maior/mais lento para um nível menor/mais rápido mais próximo do processador).

??? note "Diagrama: transferência de blocos entre níveis adjacentes"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20120.webp)

## Princípio da localidade

Essa hierarquia só funciona bem na prática por causa do **princípio da localidade**: programas, na maioria do tempo, acessam uma porção relativamente pequena do seu espaço de endereçamento. Existem dois tipos de localidade:

- **Localidade temporal** — se um item de dado é referenciado, é provável que ele seja referenciado novamente em breve (por exemplo, dados usados em um loop).
- **Localidade espacial** — se um item de dado é referenciado, é provável que itens cujos endereços estejam próximos a ele também sejam referenciados em breve (por exemplo, elementos sucessivos de um array).

Graças a esse princípio, é possível manter os dados mais usados recentemente (e os dados vizinhos a eles) nos níveis mais rápidos e menores da hierarquia, mantendo o restante nos níveis mais lentos e maiores — sem perder desempenho na maior parte do tempo.

??? note "Diagrama: mapeamento de blocos da memória na cache"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20121.webp)

## Cache

**Cache** é o termo genérico usado para o primeiro nível da hierarquia de memória visto pela CPU, aproveitando o princípio da localidade.

### Acessando a cache

Quando ocorre um acesso à memória, a cache é consultada primeiro:

- **Hit (acerto)** — o dado solicitado está presente na cache.
- **Miss (falta)** — o dado solicitado não está na cache, e precisa ser buscado em um nível inferior da hierarquia (memória principal, por exemplo), o que causa um atraso (*stall*) no pipeline enquanto o dado é buscado.

!!! example "Exercício — quantidade total de bits em uma cache"
    Quantos bits totais são necessários para uma cache de mapeamento direto com 16KB de dados e blocos de 4 words, assumindo um endereço de 32 bits?

    1. Número total de blocos da cache: `16KB = 4Kwords`; `numBlocos = 4Kwords/4Words = 1024 blocos`.
    2. Quantidade de bits para identificar cada bloco (índice), $n$: $2^n = 1024 \Rightarrow n = 10$ bits.
    3. Número de bits a serem desconsiderados (referência a byte dentro do bloco): cada bloco = 4 words = 4×4 bytes = 16 bytes; $16 = 2^d \Rightarrow d = 4$ bits.
    4. Número de bits por bloco: $128 \text{(dados)} + (32 - 10\text{(índice)} - 4\text{(bits desconsiderados)}) + 1\text{(bit validade)} = 147$ bits.
    5. Nº total de bits = $1024 \times 147 = 147$ Kbits $\Rightarrow$ **18,4 KB**.
    6. Relação tamanho total/tamanhoDadosCache = $18{,}4\text{KB}/16\text{KB} = 1{,}15$.

    ??? note "Fotos do slide (enunciado e resolução)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20122.webp)
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20123.webp)
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20124.webp)

A forma mais simples de organizar uma cache é o **mapeamento direto**, em que cada endereço de memória é mapeado para exatamente uma posição (linha) da cache, calculada como `(endereço do bloco) mod (número de linhas da cache)`.

Como vários endereços de memória podem ser mapeados para a mesma linha da cache, é preciso de alguma forma identificar **qual** bloco de memória está armazenado em cada linha. Isso é feito por meio de uma **tag** (etiqueta), que registra a porção do endereço que não é usada para indexar a linha, junto de um bit de **válido** (*valid bit*), que indica se aquela linha contém ou não um dado válido (inicialmente todas as linhas são inválidas).

!!! example "Exercício — índice do bloco de um endereço"
    Considerando uma cache com 64 blocos, e tamanho do bloco de 16 bytes. Qual o número do bloco (índice) que o endereço de byte 1200 é mapeado?

    Fórmula geral: $\text{índice} = (\text{Endereço de bloco}) \bmod (\text{número de blocos da cache})$, onde o endereço do bloco é $\lfloor \text{Endereço de byte} / \text{bytes por bloco} \rfloor$ (função piso). Esse endereço de bloco contém todos os endereços entre $\lfloor \text{EndByte}/\text{BytePorBloco} \rfloor \times \text{BytePorBloco}$ e esse mesmo valor $+ (\text{BytePorBloco} - 1)$.

    1. Cálculo do endereço de bloco: $\text{End de bloco} = \lfloor 1200/16 \rfloor = 75$.
    2. Cálculo do índice: $\text{índice} = 75 \bmod 64 = 11$.
    3. Esse bloco mapeia todos os endereços entre 1200 e 1215.

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20125.webp)

### Tratando misses de cache

Quando ocorre um miss, o controle da CPU precisa:

1. Detectar o miss.
2. Buscar o bloco correspondente na memória principal (ou no próximo nível da hierarquia).
3. Armazenar o bloco na cache, atualizando os bits de tag e válido.
4. Reiniciar a instrução que causou o miss, que agora irá encontrar o dado como um hit.

### Tratando escritas (write)

Quando a CPU precisa escrever um dado, existem duas políticas principais:

- **Write-through** — a escrita é feita simultaneamente na cache e na memória principal. É mais simples de implementar e mantém a consistência entre cache e memória, mas é mais lenta, pois toda escrita exige acesso à memória principal.
- **Write-back** — a escrita é feita apenas na cache, e o dado só é propagado para a memória principal quando o bloco correspondente é substituído (removido da cache). É mais rápida, mas exige um bit extra, chamado **dirty bit** (bit de sujeira), que indica se o bloco foi modificado desde que foi carregado — apenas blocos "sujos" precisam ser escritos de volta na memória ao serem substituídos. Fórmula geral para calcular o índice do bloco de um endereço (reaproveitada do exercício anterior): $\text{índice} = (\text{Endereço de bloco}) \bmod (\text{número de blocos da cache})$.

??? note "Foto do slide (fórmula geral do índice, reforço)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20126.webp)

## Desempenho da cache

O desempenho da cache é medido, principalmente, pelo **tempo médio de acesso à memória**, conhecido como **AMAT** (*Average Memory Access Time*):

$$AMAT = \text{Tempo de acerto} + \text{Taxa de falta} \times \text{Penalidade de falta}$$

Continuando o exercício do índice do bloco de endereço 1200 (cache de 64 blocos, bloco de 16 bytes): cálculo do endereço de bloco = $\lfloor 1200/16 \rfloor = 75$; cálculo do índice = $75 \bmod 64 = 11$; esse bloco mapeia todos os endereços entre 1200 e 1215.

??? note "Foto do slide (resolução do exercício do índice)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20127.webp)

!!! example "Exercício — cálculo de AMAT"
    Encontre o AMAT considerando: um processador com 1ns de tempo de ciclo de clock; miss penalty de 20 ciclos; miss rate de 0,05 misses/instrução; tempo de acesso de cache (incluindo a detecção de hit) de 1 ciclo de clock.

    $$AMAT = \text{Time for a hit} + \text{Miss rate} \times \text{Miss penalty} = 1 + 0{,}05 \times 20 = 2 \text{ clock cycles (ou 2 ns)}$$

    ??? note "Foto do slide (enunciado e resolução)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20128.webp)

Para reduzir o AMAT, pode-se reduzir o tempo de acerto, reduzir a taxa de falta ou reduzir a penalidade de falta. Um dos fatores que afeta diretamente a taxa de falta é o **tamanho do bloco** da cache: blocos maiores aproveitam melhor a localidade espacial e reduzem a taxa de falta, até certo ponto — blocos excessivamente grandes aumentam a penalidade de falta (já que mais dados precisam ser transferidos da memória) e podem até aumentar a taxa de falta, por reduzirem o número total de blocos que cabem na cache.

??? note "Foto do slide (imagem de referência)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20129.webp)

## Mapeamento associativo

Além do mapeamento direto, existem outras formas de organizar uma cache, que reduzem a taxa de falta ao custo de maior complexidade de hardware:

- **Totalmente associativa** — qualquer bloco de memória pode ser armazenado em qualquer linha da cache. Reduz bastante a taxa de falta, mas exige comparar a tag de todas as linhas simultaneamente, o que é caro em hardware (geralmente inviável para caches grandes).
- **Associativa por conjuntos (*set-associative*)** — um meio-termo entre o mapeamento direto e o totalmente associativo: a cache é dividida em conjuntos, e cada bloco de memória pode ser armazenado em qualquer linha dentro de um conjunto específico (determinado por `(endereço do bloco) mod (número de conjuntos)`). Uma cache com `n` linhas por conjunto é chamada de **n-way set-associative**.

O bloco 12 pode ser localizado de formas diferentes dependendo da organização: em mapeamento direto, `12 mod(8) = 4` (vai para o bloco 4); em associativa por conjunto, `12 mod(2) = 0` (vai para o conjunto 0, podendo ocupar qualquer linha dele); em totalmente associativa, pode ir para qualquer bloco da cache — por isso a busca (*search*) precisa comparar a tag em mais posições à medida que a associatividade aumenta.

??? note "Diagrama comparando os 3 esquemas de mapeamento (bloco 12)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20130.webp)

| Associatividade | Taxa de falta | Complexidade de hardware | Tempo de acerto |
|---|---|---|---|
| Mapeamento direto (1-way) | Maior | Menor | Menor |
| *n*-way set-associative | Intermediária | Intermediária | Intermediária |
| Totalmente associativa | Menor | Maior | Maior |

!!! example "Exercício — bits de tag por tipo de mapeamento"
    Considerando uma cache com 8 blocos, cada um com tamanho de 4 palavras e um endereço de 32 bits. Determine o nº total de conjuntos e o nº total de bits de tag para caches:

    - Diretamente Mapeada
    - Associativa por conjunto (2-ways)
    - Associativa por conjunto (4-ways)
    - Totalmente associativa.

    **Mapeamento Direto:** Bits Offset = 4 bits (16 bytes por bloco); Bit índice = 3 (oito blocos no total); Bits Tag = 32-7 = 25 bits; BitsTotalTag = 25 × 8 = **200 bits**.

    **Associativo por conj. (2-way):** Bits Offset = 4 bits; Bit índice = 2 (8/2 = 4 conjuntos); Bits Tag = 32-6 = 26 bits (por bloco); BitsTotalTag = 26 × 4 × 2 (2 blocos p/ conj.) = **208 bits**.

    **Associativo por conj. (4-way):** Bits Offset = 4 bits; Bit índice = 1 (8/4 = 2 conjuntos); Bits Tag = 32-5 = 27 bits (por bloco); BitsTotalTag = 27 × 2 × 4 (4 blocos p/ conj.) = **216 bits**.

    **Totalmente Associativo:** Bits Offset = 4 bits; Bit índice = 0 (só haverá um conjunto); Bits Tag = 32-4 = 28 bits (por bloco); BitsTotalTag = 28 × 8 = **224 bits**.

    Em resumo, a quantidade de bits de tag cresce com a associatividade: 200 → 208 → 216 → 224.

    ??? note "Fotos do slide (enunciado e resolução completa)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20131.webp)

### Políticas de substituição

Quando uma cache associativa (seja por conjuntos ou totalmente associativa) precisa substituir um bloco e todas as linhas disponíveis já estão ocupadas, uma política de substituição decide qual bloco será removido. A mais comum é a **LRU** (*Least Recently Used*), que remove o bloco que não foi acessado há mais tempo, aproveitando a localidade temporal.

## Caches multinível

Como qualquer melhora em desempenho tem um custo associado, é comum utilizar uma hierarquia de **múltiplos níveis de cache** (L1, L2, L3), em vez de apenas um — buscando um equilíbrio entre velocidade (caches L1 pequenas e rápidas, muito próximas da CPU) e capacidade (caches L2/L3 maiores, um pouco mais lentas, que reduzem a penalidade de ir direto à memória principal em caso de miss na L1). Os números de bits de tag calculados no exercício anterior (200, 208, 216, 224 bits) ilustram essa relação diretamente.

??? note "Foto do slide (imagem de referência)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20132.webp)

!!! example "Exercício — localidade espacial e misses em produto escalar"
    Dado o seguinte programa que realiza o produto escalar de dois vetores de tamanho 8. Supondo que cada valor ocupa 4 bytes em memória e que o vetor `x` é carregado em endereços contíguos iniciando no endereço 0 e que `y` é armazenado logo em seguida. Considere um cache com 32 bytes, com blocos de tamanho 16 bytes. Além disso, considere que a variável `soma` é armazenada em um registrador da CPU, não gerando referência a memória.

    ```c
    float dotprod(float x[8], float y[8])
    {
        float sum = 0.0;
        int i;

        for (i = 0; i < 8; i++)
            sum += x[i] * y[i];
        return sum;
    }
    ```

    a) O código apresenta boa localidade espacial?
    b) Qual o nº de misses no acesso aos elementos do vetor?
    c) Que alteração no programa poderia ser realizada para reduzir o nº de misses?
    d) Mantendo a cache do mesmo tamanho, o que poderia alterar na configuração para melhorar o desempenho?

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20133.webp)

## Memória virtual

**Memória virtual** é uma técnica que permite a múltiplos programas compartilharem a memória principal de forma segura, dando a cada processo a ilusão de possuir seu próprio espaço de endereçamento contíguo e privado — mesmo que, na prática, a memória física seja compartilhada e fragmentada entre vários processos. Além disso, permite que programas usem mais memória do que a quantidade de RAM efetivamente disponível, utilizando o disco como extensão.

??? note "Foto do slide (imagem de referência)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20134.webp)

### Paginação

A técnica mais comum de implementar memória virtual é a **paginação**: o espaço de endereçamento virtual de cada processo é dividido em blocos de tamanho fixo chamados **páginas**, e a memória física é dividida em blocos do mesmo tamanho chamados **frames** (ou molduras). Uma **tabela de páginas** mantém o mapeamento de cada página virtual para seu frame físico correspondente (ou indica que a página não está presente na memória física, apenas no disco).

!!! example "Exercício — conjuntos e bits de tag (cache 256KB)"
    Faça: considerando um cache de tamanho 256KB com blocos de tamanho de 16 palavras e um endereço de 64 bits. Determine o nº de conjuntos e o nº total de bits de tag utilizados na implementação de cada uma das caches seguintes:

    - Mapeamento Direto
    - Mapeamento Associativo (4-way)
    - Mapeamento Associativo (16-way)
    - Totalmente Associativo

    ??? note "Foto do slide (enunciado)"
        ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20135.webp)

Quando um processo tenta acessar uma página que não está na memória física, ocorre uma **falta de página** (*page fault*), e o sistema operacional precisa buscar essa página no disco, possivelmente removendo outra página da memória física para abrir espaço (usando políticas de substituição semelhantes às de cache, como LRU).

??? note "Foto do slide (imagem de referência)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20136.webp)

### TLB (Translation Lookaside Buffer)

Como a tradução de endereços virtuais para físicos, via tabela de páginas, ocorre a cada acesso à memória, ela se tornaria um gargalo de desempenho caso precisasse consultar a tabela de páginas (que fica na própria memória) a cada acesso. Para evitar isso, utiliza-se a **TLB**, uma cache especializada que armazena as traduções de endereço mais usadas recentemente, acelerando bastante o processo de tradução na maioria dos acessos.

A comunicação entre CPU, cache e memória ocorre por meio de sinais de `Read/Write`, `Valid` (indica se existe uma operação na cache ou não), `Address`, `Write Data`, `Read Data` e `Ready` (indica que a operação na cache está finalizada) — os barramentos entre cache e memória são mais largos (128 bits) do que entre CPU e cache (32 bits), pois trafegam blocos inteiros.

??? note "Diagrama de sinais CPU–Cache–Memória"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20137.webp)

O controlador de cache pode ser modelado como uma máquina de estados finitos: **Idle** (aguardando requisição válida da CPU) → **Compare Tag** (compara a tag; se válida e houver hit, atualiza o bit válido/tag e, em caso de escrita, marca o bloco como *dirty*) → em caso de **miss com bloco limpo**, vai para **Allocate** (lê o novo bloco da memória); em caso de **miss com bloco sujo (*dirty*)**, vai primeiro para **Write-Back** (escreve o bloco antigo na memória) e depois para Allocate — retornando a Idle quando a memória estiver pronta (*Memory Ready*).

??? note "Diagrama de estados do controlador de cache"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20138.webp)

## Resumo da hierarquia de memória

A hierarquia de memória completa, do nível mais rápido/menor ao mais lento/maior, costuma ser: registradores → cache L1 → cache L2/L3 → memória principal (RAM) → memória virtual/disco. Cada nível funciona como uma "cache" do nível seguinte, aproveitando o princípio da localidade para manter o desempenho percebido próximo ao do nível mais rápido, com o custo e a capacidade do nível mais barato.

??? note "Foto do slide (imagem de referência)"
    ![image.png](../../../assets/faculdade/periodo3/arquitetura-de-computadores-e-sistemas-operacionais/image%20139.webp)
