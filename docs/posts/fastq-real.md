---
title: "Abrindo um FASTQ real"
description: "Tutorial com dados públicos de RNA-Seq: baixar um FASTQ do ENA, conferir o arquivo, contar as leituras, medir o tamanho e ler a qualidade base a base, só com o terminal."
serie: "O que sai do sequenciador"
parte: 3
de: 4
tags:
  - Postagem
  - MW na Prática
  - FASTQ
  - Terminal
  - Qualidade
---

# 🧪 Abrindo um FASTQ real: contar leituras e ler a qualidade

> **Os mesmos comandos do post anterior, agora num arquivo de verdade: uma amostra pública de RNA-Seq com 22,9 milhões de leituras, baixada direto do arquivo europeu de sequências.**

!!! tip "Para quem tem pressa"
    Baixamos o arquivo `SRR1039508_1.fastq.gz` (1,2 GB) do **ENA** e conferimos o download com `md5sum`. Com `zcat | head -n 4` vimos a primeira leitura; com `zcat | wc -l`, contamos **91.742.084 linhas**, ou seja, **22.935.521 leituras**. Com `awk`, medimos o tamanho: todas têm **63 bases**. Por fim, contamos os símbolos de qualidade com `fold | sort | uniq -c`: nas primeiras 100 mil leituras, **97,3% das bases têm Q30 ou mais**. No fim da página há um analisador onde você pode colar as suas leituras.

Este é o **MW na Prática**, a série em que a gente coloca a mão na massa. Ele fecha a parte prática do ciclo "O que sai do sequenciador": em [Os arquivos do RNA-Seq](arquivos-rna-seq.md) vimos o que o FASTQ guarda, e em [Terminal Linux para biólogos](terminal-linux.md), os comandos para abri-lo. Lá os exemplos eram ilustrativos. Aqui, **todo número que aparece saiu de um comando rodado no arquivo real**.

<figure markdown>
![Capa do carrossel MW na Prática #002, em estilo de quadro-negro, com a primeira leitura do arquivo SRR1039508](../assets/fastq_real/slide-capa.jpg){ width="380" }
<figcaption>A capa do carrossel no Instagram, com a primeira leitura do arquivo.</figcaption>
</figure>

---

## A amostra

Usamos a corrida **SRR1039508**, do estudo de Himes e colaboradores (2014), que mediu como células do **músculo liso das vias aéreas** humanas respondem a medicamentos usados na asma[^1]. É uma das amostras **sem tratamento** do estudo. Esse conjunto de dados é muito usado em aulas de RNA-Seq: ele também está no pacote `airway`, do Bioconductor.

| Campo | Valor |
|---|---|
| Corrida (*run*) | SRR1039508 |
| Estudo | PRJNA229998 (SRP033351) |
| Amostra | N61311, sem tratamento |
| Estratégia | RNA-Seq, transcriptômica |
| Equipamento | Illumina HiSeq 2000 |
| Leituras | pareadas (*paired-end*): arquivos `_1` (R1) e `_2` (R2) |
| Leituras por arquivo | 22.935.521 |
| Tamanho do `_1` | 1.243.786.980 bytes (1,2 GB) |

Os dados de sequenciamento publicados em artigos ficam guardados em três arquivos públicos que trocam dados entre si: o **SRA** (Estados Unidos), o **ENA** (Europa) e o **DDBJ** (Japão). Por isso uma corrida com código `SRR` também pode ser baixada do ENA, que já entrega o FASTQ comprimido, pronto para usar[^2].

??? info "Como achar outras amostras"
    Na página do ENA (<https://www.ebi.ac.uk/ena/browser/>), busque um código de corrida (`SRR`, `ERR`, `DRR`), de estudo (`PRJNA`, `PRJEB`) ou um termo livre. Na aba **Read Files** aparecem os links dos FASTQ e o **md5** de cada um. Para pegar os mesmos dados em formato de tabela, sem abrir o navegador:

    ```console
    $ curl -s "https://www.ebi.ac.uk/ena/portal/api/filereport?accession=SRR1039508&result=read_run&fields=read_count,fastq_bytes,fastq_md5,fastq_ftp"
    ```

---

## Passo 1 · `wget`: baixe o arquivo

```console
$ mkdir fastq-real && cd fastq-real
$ wget https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR103/008/SRR1039508/SRR1039508_1.fastq.gz
$ ls -lh
-rw-r--r-- 1 mw lab 1.2G Nov  9 12:20 SRR1039508_1.fastq.gz
```

O `wget` baixa o arquivo do endereço indicado e o grava na pasta atual. Se ele não estiver instalado, `curl -O` com o mesmo endereço faz o mesmo (o `-O` grava com o nome original do arquivo). Se a conexão cair no meio, os dois sabem continuar de onde pararam: `wget -c` ou `curl -C - -O`.

!!! warning "Confira o download com `md5sum`"
    Um download interrompido pode deixar um arquivo **cortado**, que ainda abre, mas está incompleto. O ENA publica o **md5** de cada arquivo: uma "impressão digital" de 32 caracteres que muda se um único byte for diferente.

    ```console
    $ md5sum SRR1039508_1.fastq.gz
    d57df747bc142e9850074d512ab9d6db  SRR1039508_1.fastq.gz
    ```

    É o mesmo valor que o ENA informa para esse arquivo, então o download está íntegro. Durante este tutorial a conexão caiu algumas vezes, e foi a conferência do md5 que mostrou que a retomada funcionou.

!!! tip "Quer só espiar, sem baixar 1,2 GB?"
    O `curl` também lê em fluxo. Ligado ao `zcat` e ao `head`, ele baixa só o comecinho do arquivo e para:

    ```console
    $ curl -s https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR103/008/SRR1039508/SRR1039508_1.fastq.gz | zcat | head -n 4
    ```

---

## Passo 2 · `zcat | head`: anatomia de uma leitura

```console
$ zcat SRR1039508_1.fastq.gz | head -n 4
@SRR1039508.1 HWI-ST177:290:C0TECACXX:1:1101:1225:2130/1
CATTGCTGATACCAANNNNNNNNGCATTCCTCAAGGTCTTCCTCCTTCCCTTACGGAATTACA
+
HJJJJJJJJJJJJJJ########00?GHIJJJJJJJIJJJJJJJJJJJJJJJJJHHHFFFFFD
```

Essa é a **leitura número 1** do arquivo, exatamente como saiu. Ela tem as quatro linhas de sempre: cabeçalho, sequência, `+` e qualidade. O cabeçalho deste arquivo junta o nome dado pelo SRA com o nome original da Illumina:

| Pedaço | Significado |
|---|---|
| `SRR1039508.1` | corrida no SRA e número da leitura (1ª) |
| `HWI-ST177` | o equipamento que sequenciou |
| `290` | número da corrida nesse equipamento |
| `C0TECACXX` | a *flow cell*, a lâmina de vidro onde a reação aconteceu |
| `1` | a *lane*, uma das canaletas da lâmina |
| `1101` | o *tile*, a região da canaleta fotografada |
| `1225:2130` | coordenadas x:y do *cluster* na imagem |
| `/1` | é a leitura R1 do par |

Repare no meio da sequência: oito `N` seguidos, e, embaixo deles, oito `#` na qualidade. O `N` quer dizer que o equipamento **não conseguiu decidir** qual base estava ali, e o `#` (Q2) é a nota mínima que acompanha essa indecisão. Nas primeiras 100 mil leituras, só 409 (0,4%) têm algum `N`; a primeira leitura do arquivo deu o azar de estar entre elas.

---

## Passo 3 · `wc -l`: quantas leituras?

```console
$ zcat SRR1039508_1.fastq.gz | wc -l
91742084
```

Cada leitura ocupa 4 linhas, então: **91.742.084 ÷ 4 = 22.935.521 leituras**, o mesmo número que o ENA informa. No computador usado neste tutorial, essa conta levou cerca de **24 segundos**: o `zcat` descompactou 1,2 GB em fluxo, sem gravar nada no disco. O terminal também faz a divisão:

```console
$ echo $(( $(zcat SRR1039508_1.fastq.gz | wc -l) / 4 ))
22935521
```

Num experimento *paired-end*, o arquivo `_2` tem **o mesmo número** de leituras, na mesma ordem: a leitura *n* do R1 é o par da leitura *n* do R2. Se os números forem diferentes, algum dos dois arquivos está corrompido.

---

## Passo 4 · `awk`: qual o tamanho das leituras?

```console
$ zcat SRR1039508_1.fastq.gz | head -n 400000 \
  | awk 'NR % 4 == 2 {print length($0)}' \
  | sort | uniq -c
 100000 63
```

O `awk` é uma pequena linguagem para processar texto linha a linha. Este comando tem três partes:

| Parte | O que faz |
|---|---|
| `head -n 400000` | pega as primeiras 400 mil linhas, ou seja, as **primeiras 100 mil leituras** (para a resposta sair em segundos) |
| `NR % 4 == 2` | `NR` é o número da linha; o resto da divisão por 4 igual a 2 seleciona a **2ª linha de cada bloco**, a sequência |
| `{print length($0)}` | imprime o tamanho da linha (`$0` é a linha inteira) |
| `sort \| uniq -c` | junta os valores iguais e conta quantas vezes cada um aparece |

Resultado: as 100 mil leituras têm **63 bases**. Isso é típico de um FASTQ cru: o sequenciador faz o mesmo número de ciclos para todos os *clusters*. Depois do *trimming*, quando adaptadores e pontas de baixa qualidade são cortados, o tamanho passa a variar, e o mesmo comando mostra essa distribuição.

??? tip "Trocando o 2 por 4: o tamanho da linha de qualidade"
    Com `NR % 4 == 0` você pega a 4ª linha de cada bloco, a qualidade. Num FASTQ íntegro, ela tem sempre o mesmo tamanho da sequência. Se não tiver, o arquivo está com problema.

---

## Passo 5 · Lendo a linha de qualidade

Cada símbolo da 4ª linha é a nota de uma base da 2ª linha, na mesma posição. A nota é o **escore Phred** (Q): quanto maior, menor a chance de a base estar errada[^3]. Esta tabela mostra os símbolos que aparecem na leitura 1:

| Símbolo | Q | Chance de erro | Leitura |
|:---:|:---:|---|---|
| `J` | 41 | ~1 em 12.600 | excelente |
| `H` | 39 | ~1 em 8.000 | muito boa |
| `?` | 30 | 1 em 1.000 | o corte clássico de "base boa" |
| `0` | 15 | ~1 em 30 | duvidosa |
| `#` | 2 | ~63% | base perdida, vem junto com o `N` |

<figure markdown>
![Slide do carrossel mostrando as primeiras 26 bases da leitura 1 alinhadas com seus símbolos de qualidade](../assets/fastq_real/slide-qualidade.jpg){ width="380" }
<figcaption>Sequência e qualidade lado a lado: os oito <code>N</code> recebem a nota mínima, <code>#</code>.</figcaption>
</figure>

Para converter um símbolo em número, a regra é **Q = código ASCII − 33**. O `J`, por exemplo, tem código 74, e 74 − 33 = 41. O post [Os arquivos do RNA-Seq](arquivos-rna-seq.md#como-ler-a-linha-de-qualidade) tem um decodificador interativo, e o próximo post da série explica **por que** a qualidade é escrita assim.

!!! note "Por que aqui o máximo é `J`, e não `I`?"
    No post sobre os formatos, o exemplo chegava no máximo a `I` (Q40). Este arquivo, do HiSeq 2000, vai até `J` (Q41). O escore máximo depende do equipamento e da versão do software que fez a leitura das bases, e alguns modelos mais novos usam só poucos valores fixos. O que vale para todos é a regra Phred+33[^4].

---

## Passo 6 · `fold | sort | uniq -c`: como está a qualidade?

Uma leitura não diz muito. Para ter uma ideia da amostra, contamos **todos os símbolos de qualidade** das primeiras 100 mil leituras:

```console
$ zcat SRR1039508_1.fastq.gz | head -n 400000 \
  | awk 'NR % 4 == 0' | fold -w1 \
  | sort | uniq -c | sort -k1nr | head -n 5
3138696 J
 750542 I
 579974 H
 577802 D
 301661 F
```

| Parte | O que faz |
|---|---|
| `awk 'NR % 4 == 0'` | fica só com a 4ª linha de cada leitura, a qualidade |
| `fold -w1` | quebra cada linha em pedaços de **1 caractere**: um símbolo por linha |
| `sort \| uniq -c` | conta quantas vezes cada símbolo aparece |
| `sort -k1nr` | ordena pela 1ª coluna (`-k1`), como número (`n`), do maior para o menor (`r`) |

São 6,3 milhões de bases (100 mil leituras × 63). Quase metade delas recebeu `J`, a nota máxima. Agrupando por faixa de qualidade:

| Faixa | Bases | % |
|---|---:|---:|
| Q30 ou mais | 6.128.077 | **97,3%** |
| Q20 a Q29 | 102.003 | 1,6% |
| abaixo de Q20 | 69.920 | 1,1% |

??? example "O comando que calcula as faixas e a média"
    Para somar as notas, o `awk` precisa converter cada símbolo em número. A primeira parte (`BEGIN`) monta uma tabela com todos os símbolos imprimíveis; o resto percorre a linha de qualidade caractere por caractere:

    ```bash
    zcat SRR1039508_1.fastq.gz | head -n 400000 | awk '
      BEGIN { for (i = 33; i < 127; i++) Q[sprintf("%c", i)] = i - 33 }
      NR % 4 == 0 {
        for (i = 1; i <= length($0); i++) {
          q = Q[substr($0, i, 1)]; soma += q; n++
          if (q >= 30) bom++
        }
      }
      END { printf "bases: %d  Q média: %.1f  Q30+: %.1f%%\n", n, soma/n, 100*bom/n }'
    ```

    ```text
    bases: 6300000  Q média: 38.6  Q30+: 97.3%
    ```

    É um bom exercício de `awk`. No dia a dia, porém, quem faz esse trabalho é o **FastQC**, que gera um relatório com gráficos para cada amostra. Ele é o assunto do próximo ciclo.

Fazendo a média **por posição** (a 1ª base de todas as leituras, a 2ª, e assim por diante), aparece o padrão clássico do Illumina: a qualidade começa em torno de Q40 e cai devagar até **Q34,5 na última base**. Ao longo dos ciclos, a química vai perdendo precisão, e por isso as pontas finais das leituras são as primeiras a serem cortadas no *trimming*.

---

## Analise as suas leituras

Cole abaixo algumas leituras de um FASTQ (por exemplo, a saída de `zcat arquivo.fastq.gz | head -n 400`) e clique em **Analisar**. O exemplo já carregado são as 40 primeiras leituras do SRR1039508. Tudo é calculado no seu navegador: nada é enviado para lugar nenhum.

<div class="mw-widget" id="fqa">
<style>
#fqa { border: 1px solid var(--md-default-fg-color--lightest); border-radius: 10px; padding: 18px; margin: 1.5rem 0; }
#fqa textarea { width: 100%; height: 170px; box-sizing: border-box; resize: vertical; padding: 10px 12px; border-radius: 8px; border: 1px solid var(--md-default-fg-color--lightest); background: var(--md-code-bg-color); color: var(--md-code-fg-color); font: .7rem/1.45 var(--md-code-font-family); white-space: pre; font-variant-ligatures: none; }
#fqa .fqa-btns { display: flex; flex-wrap: wrap; gap: 8px; margin: 10px 0 4px; }
#fqa button { font: 600 .75rem var(--md-text-font-family); padding: 6px 14px; border-radius: 6px; border: 1px solid var(--md-primary-fg-color); background: var(--md-primary-fg-color); color: var(--md-primary-bg-color); cursor: pointer; }
#fqa button.sec { background: transparent; color: var(--md-primary-fg-color); }
#fqa .fqa-err { color: #d0463b; font-size: .8rem; min-height: 1.2em; }
#fqa .fqa-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 10px; margin-top: 8px; }
#fqa .fqa-box { border: 1px solid var(--md-default-fg-color--lightest); border-radius: 8px; padding: 8px 12px; }
#fqa .fqa-box small { display: block; color: var(--md-default-fg-color--light); font-size: .68rem; text-transform: uppercase; letter-spacing: .05em; }
#fqa .fqa-box b { font: 700 1.15rem var(--md-code-font-family); white-space: nowrap; }
#fqa .fqa-chart { margin-top: 16px; }
#fqa .fqa-chart p { margin: 0 0 6px; font-size: .78rem; color: var(--md-default-fg-color--light); }
#fqa svg { width: 100%; height: auto; display: block; }
#fqa svg text { fill: var(--md-default-fg-color--light); font: 10px var(--md-code-font-family); }
#fqa .fqa-leg { display: flex; gap: 14px; flex-wrap: wrap; font-size: .72rem; color: var(--md-default-fg-color--light); margin-top: 4px; }
#fqa .fqa-leg i { display: inline-block; width: 10px; height: 10px; border-radius: 2px; margin-right: 4px; vertical-align: -1px; }
</style>
<textarea id="fqa-in" spellcheck="false" aria-label="Leituras em formato FASTQ"></textarea>
<div class="fqa-btns">
  <button type="button" id="fqa-go">Analisar</button>
  <button type="button" class="sec" id="fqa-ex">Recarregar exemplo</button>
  <button type="button" class="sec" id="fqa-clr">Limpar</button>
</div>
<div class="fqa-err" id="fqa-err" aria-live="polite"></div>
<div class="fqa-stats" id="fqa-stats"></div>
<div class="fqa-chart" id="fqa-chart"></div>
<script>
(function(){
  var EXEMPLO = `@SRR1039508.1 HWI-ST177:290:C0TECACXX:1:1101:1225:2130/1
CATTGCTGATACCAANNNNNNNNGCATTCCTCAAGGTCTTCCTCCTTCCCTTACGGAATTACA
+
HJJJJJJJJJJJJJJ########00?GHIJJJJJJJIJJJJJJJJJJJJJJJJJHHHFFFFFD
@SRR1039508.2 HWI-ST177:290:C0TECACXX:1:1101:1311:2131/1
CCCTGGACTGCTTCTTGAAAAGTGCCATCCAAACTCTATCTTTGGGGAGAGTATGATAGAGAT
+
HJJJJJJJJJJJJJJJJJIIJIGHIJJJJJJJJJJJJJJJJJJJJJJGHHIDHIJJHHHHHHF
@SRR1039508.3 HWI-ST177:290:C0TECACXX:1:1101:1414:2163/1
TCGATCCATCGATTGGAAGGCACTGATCTGGACTGTCAGGTTGGTGGTCTTATTTGCAAGTCC
+
HJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJGJJIGHIJJBGIJCGIAHIJHHHHHHHFFFFF
@SRR1039508.4 HWI-ST177:290:C0TECACXX:1:1101:1720:2114/1
GAAGAGTTAGCAGCGACCGTGACAGACCATCAAATGCTCCCAACTCCAGGGTGCCAATCCGAT
+
HIJJJJIIJJJJJJJJJJJIJJJJJJJJJJJJJJIIHHHHHHFFFFEEEEDC@DDDDDDDDDD
@SRR1039508.5 HWI-ST177:290:C0TECACXX:1:1101:1611:2215/1
CGTGCAGGAGATCATGATCCCCGCGGGCAAGGCCGGCCTGGTCATTGGCAAGGGCGGGGAGAC
+
HIGGIIIIIIIGHIIIGIHIIIIJGIFACB?BDDD@@DDBDDCCDECCDDDB?BBBBBD@B;<
@SRR1039508.6 HWI-ST177:290:C0TECACXX:1:1101:1573:2248/1
TCACGTGCACTGCACACCCACGTACACAGCCAGGCACACATCCCTACTGACACGGTCTCCCTG
+
HJJJJHHIJJIJIIHGIJJGIJGIJIIJIGGJIIJIJJJIGEHIHHHHHGFFFFDBDDDCDDD
@SRR1039508.7 HWI-ST177:290:C0TECACXX:1:1101:1952:2109/1
TCTCAAATTTTTCAATGGTTCTTTTGTCGATGCCACCGCATTTATAGATCAGATGGCCAGTAG
+
HJJJJJJJJJJJJJJJJJIJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJHHHHHF
@SRR1039508.8 HWI-ST177:290:C0TECACXX:1:1101:1774:2121/1
GAAAGACAGACAAAAATTGGTCAGCAGCCAGGAGCAAGACAGAGAACAGTTAATTCAGAAGCT
+
HJJJJJJJJJJJJJJJJJJJIJJJJJJJJJJJJJJJJJJJJJJJJJJJJIJJJJHHHHHHFFF
@SRR1039508.9 HWI-ST177:290:C0TECACXX:1:1101:1915:2185/1
TTTCTGAGCGTTCCTACTTTAAAGCATGGAACATGCAGGTGATTTGGGAAGTGTAGAAAGACC
+
HJJJJJJJJJHIIJJJJJJJJJJJJJJJIJJJJIJJJJI?FHIJJJJJIIJEHHJIIHHHHGF
@SRR1039508.10 HWI-ST177:290:C0TECACXX:1:1101:2225:2087/1
AACAAGAAGAGTTCTCTGAAAGGCAATGAGAAAGAGAAGGAGAAACAACAGCGGGAGAAGGAT
+
HJJJJJJJJJJFIIIJJJJJJJJIJJJJHJJJJJJJJJJJJJJJIJJJJIJJHHFDDDDDDDD
@SRR1039508.11 HWI-ST177:290:C0TECACXX:1:1101:2199:2231/1
AAATGATAACTAGACTGTATGTTTCATGTGTGTGATTTTTCAGAATTCCCAGAGTTTACTCAT
+
HJJJJJJJJJJJJJJJJIJJJJJJJJJJIIGHHIJJJJJJJJJJJJJJJJJJIJHIJIJJJJI
@SRR1039508.12 HWI-ST177:290:C0TECACXX:1:1101:2460:2093/1
TGAGGGGGGCTTTGATGCAGTACTCCAGGCAGCCGTCTGCAAGGAGAAGATTGGCTGGCGAAA
+
HJIJJJJJDDDDDDDDDDDDCDDEDDDDDDDDDDDBDDDDDDDDDDDDDDDDDDDDDDDD@BB
@SRR1039508.13 HWI-ST177:290:C0TECACXX:1:1101:2434:2207/1
GGCACAGGGGTGCAGCGGAGCTGGAACTTCATCTGGCAGGAGTTGACCACAATGCTGTCGTTG
+
HJJJIIJHHH=BDEEDDDBDDDDDADDDDDDEEDDDDDDDDDCCDDDDDDDDDDDDDACDBDD
@SRR1039508.14 HWI-ST177:290:C0TECACXX:1:1101:2709:2077/1
GCAGCCCTCGTGACATTNGGAAGCATTTTTGGATATAAGCGGAGAGGTGGTGTTCCGTCTTTG
+
HJIJJJJJJJIJIJJJJ#1?FHIIGJJJJJJIIJIJIIGIJIHHHHFFFFCCCDDDD@ABDDD
@SRR1039508.15 HWI-ST177:290:C0TECACXX:1:1101:2720:2126/1
TCTGACAAAGCACTGTCACCAAACCAAGCAGAAGTTGGTGACAAGGGGCTTCCATCATGAGCA
+
HJJJJJJJJJJJJJJJIJJJJJJJJJJJJJIJJJHIJJHIJJIIJJJJIJJJHHHHHHFFFFF
@SRR1039508.16 HWI-ST177:290:C0TECACXX:1:1101:2741:2146/1
TTTGCTTCATCGTCTCATGTACTCTCCCATGCTGGACACACTGTTCCTCCAATTCTTCATTTC
+
HJJJJJJJJJJJJJIJJJJIJJJJJIJJGIJJJJJIJJJJJJJIIJJJJJIIIJJJJJGIJJI
@SRR1039508.17 HWI-ST177:290:C0TECACXX:1:1101:2538:2154/1
TCATGAAGTCCTTGATTACACGATGGAATTTGCTGTTTTTGTAGCCAAATCCTTTCTCTCCTG
+
HJJJJJJJHJJJJJJJJJJJJJJJJIJJJJJJJJJHJJJJJJJJJJJIJJJJJHHHHHHFFFF
@SRR1039508.18 HWI-ST177:290:C0TECACXX:1:1101:2761:2113/1
TTTGTGGCTCCCACTCTAGCTGCCTATTTTTGCTCATCAGCTGGTGAGTCAGTTTGGGCCAGC
+
HJJJIJJJJJJJGIIIIIIIIGGIGFHJJJJEGHG>GHEIJIIICGFHCHGHDHIGGHEGDEF
@SRR1039508.19 HWI-ST177:290:C0TECACXX:1:1101:2800:2153/1
CTCCTTCTTGCCAACCAACCATGAGCTCCCAGATTCGTCAGAATTATTCCACCGACGTGGAGG
+
HEIFIIGGHCHGHEHIIG=GIIII><BDEEGI)9?BFD7B@D@GECFGCGG=DGA>B815(;?
@SRR1039508.20 HWI-ST177:290:C0TECACXX:1:1101:2781:2167/1
TCGTCCACATCAGTGCATCTGCCACGGTGCAGGTGGTGGCCAGAAGGACAGGTCCTGCACTGG
+
HJJIIJJJJJJJJJJJJJJJJJJJJIJHGGIJIFFH@FHGGIJIIBIIFHHFCDEFFECEECD
@SRR1039508.21 HWI-ST177:290:C0TECACXX:1:1101:2865:2183/1
TCAATGGACTGAACCAGATGATTGTCATAGAACTGGGCACCAATCCGCTGAAGAGCTCAGGAA
+
HJJIJJJJIJJJJJJJJGGIIJGGIIIJJIHHIJJHIIJIGJIJIJEHIIGHIJJIGHGHGHD
@SRR1039508.22 HWI-ST177:290:C0TECACXX:1:1101:2754:2195/1
TGGAAGTACCAGGCAGTGACAGCCACCCTGGAGGAGAAGAGGAAAGAGAAAGCCAAGATCCAC
+
HJJHJJGHIJJJJJJJGIJJJJJJJJJJIJJHIJGIDHJJJJJJHHHHHFFFFEEEDEDDDDD
@SRR1039508.23 HWI-ST177:290:C0TECACXX:1:1101:2944:2242/1
CAACACAGTTTTCCATAATAGAAAATCGATGAACTGGAAAACAGTACAATCTTAGCTCATTTG
+
HJJJIJJJHIJJJJJJJJJJJJJJJIJJIJJJJJJJJJJJJJJJHIJJJJJJJJJJIJIJJJE
@SRR1039508.24 HWI-ST177:290:C0TECACXX:1:1101:3059:2073/1
CACTGCCCTCCTTCTCCNNTNTCCAGGCTCCCAAGGTGCAAGCCAGACTCAACCGCAGCCTCG
+
HJJJJJJJJJJJJJJJJ##0#07BFGIJJJJJGIIJ=CHHHHHFFFDFEEEDDDDD@BDDDDD
@SRR1039508.25 HWI-ST177:290:C0TECACXX:1:1101:3119:2081/1
GAAAGTTCACGTTTTGANGCCTAGGTAGAAATTCTCTCTGTACCACCATGGTTTCACTGAATG
+
HJJJJIJJJJJGIJJJJ#1?FGHIJDFHGIJJJJJJJJJJJJJJJJJJJJJFHIJJJJHHHHH
@SRR1039508.26 HWI-ST177:290:C0TECACXX:1:1101:3080:2104/1
GCAGCAGGAACCACCATCCGCTTTTTCTTGTCGTAGGGCGGTGGGATGCCGTCAAACACCTTG
+
HJJJJJJJJJIJIJJJJJJJJJJJJJJJJJIJJJIIJJJJDBDDDDDDDDDDDDDDDDDDDDD
@SRR1039508.27 HWI-ST177:290:C0TECACXX:1:1101:3063:2193/1
TGTACCATCTTTGAAAACTGCAAGAGCTGCCGAAATGGCTCATGGGGGGGTACCTTGGATGAC
+
HJIJJJJJJJJJJJJJJJJJJJJJJJJJJJJGGJJIJJJIJIJIIIJHDD5<CDDDDDDDDDD
@SRR1039508.28 HWI-ST177:290:C0TECACXX:1:1101:3003:2203/1
AAACTGTAGGGAATTTTATTTCTCTTCTGCCTCTTGAGCCATTCATTCACGGAGTGCAGGAAG
+
HJJJJJIIJJJJJJJJJJJJJJJJJJJJJJJIJJJIJJJJJJJJJJJJJJJJJJHIIJJJJJH
@SRR1039508.29 HWI-ST177:290:C0TECACXX:1:1101:3458:2155/1
TCTATCAGATAAACTCATCTTTAGTATAAATAAGCATTATTTGCAGGTTGCCACAGGTGGACT
+
HJJJJJJJJJJJJJJJIJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJHIIJJJIJJJFHIJJI
@SRR1039508.30 HWI-ST177:290:C0TECACXX:1:1101:3428:2172/1
GGGTTTATCGTGTGAGCACACCATATATTTACAGTAGGAATAGACGTAGACACACGAGCATAT
+
HIIAGHGGEHFHEECHGEGDGICDFGGFHIDFGDBFFIHIEECFGGBFCFHGGGHBEBBEDEC
@SRR1039508.31 HWI-ST177:290:C0TECACXX:1:1101:3260:2194/1
TGCCCTTGATGTAGCCGTGCCGCTCAGCGAAATCCACGGCGCGCAGGCGCGCAGCGCCTTTAC
+
HJJJJGIGGIJHFIJIGIEHIIIGIIGHDGHIGIJJECBHFDDD?=;BDDDBBDDDCDDDDDD
@SRR1039508.32 HWI-ST177:290:C0TECACXX:1:1101:3479:2227/1
CGCCTCCTCTCCAGGGTTCCCTCTGGCCGGTAGTAGCCCCCATTGGGAACCCCGCAGGGCTCC
+
HJJJJJJJJIJJJHGHJGIIIIJIIIHIGJAHHHIJFIIJJFHHEEFFEDDDDDDB=BDDDDD
@SRR1039508.33 HWI-ST177:290:C0TECACXX:1:1101:3606:2077/1
CCATTCATTTTTTCAATNGCTCTTTCAGCTGCTTCCTGCGTCTCAAAGTGTACAAATCCATAG
+
HJJJJJJJJJJJJJJJJ#4@FHIJJJJJJJJJJJJJJJJJIJJJJJIJGHIIJIJJHHHHHHF
@SRR1039508.34 HWI-ST177:290:C0TECACXX:1:1101:3568:2146/1
TGAACACTGTGTGGCAGAATAGGGGGCAGGTCGCTATCTCATTACTAACTGTGAGGTGAGATT
+
HJIJIJJJJHIHJJIJJHJGIJJJJJJJJJCEHIGIGHHHHHFFFFFFFEEEEEED-=ABDDC
@SRR1039508.35 HWI-ST177:290:C0TECACXX:1:1101:3959:2103/1
TTGTTACCCTAAATTGTAATTAACTACCCACACATTTAATCATAATCAACTTTTTCAAAGATA
+
HJJJJJJJJJJJJJJJIJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJEIIJJI
@SRR1039508.36 HWI-ST177:290:C0TECACXX:1:1101:3925:2107/1
TCAGGGTCGGCCGCTTTCCCTCTGGACCACCTCCCGCTGCGTTTCCTACTCAGAGAAACAGCA
+
HJJJJJGIIJJJIJJJJJJJIIGIJJJJJJJJJHHHFFDDDBDDDDDDDDDDDDDDDDDDDDD
@SRR1039508.37 HWI-ST177:290:C0TECACXX:1:1101:3869:2172/1
GGTTCCATCTCTCTCCCAATGTTTACTGACCAGGGATCCTTCCTTTCTGCCTTTGTCCTTCCC
+
HJIJJJJJJJJJJJJJJJIJJJJJJJJJJJJIJJJIJJJJJJIIJJJJJJJJJJJJJJJJJJI
@SRR1039508.38 HWI-ST177:290:C0TECACXX:1:1101:3850:2203/1
CACCGGGGGCCACATCTGCTCCTACCGCTGCATCAACATCCCTGGAAGCTTCCAGTGCAGCTG
+
HJJJJJJJJJIIFIJJHHHGHHBDDFDDDDDBDDDDDDCDDDDDD@CCBCCDDCCCCCCCDDD
@SRR1039508.39 HWI-ST177:290:C0TECACXX:1:1101:3816:2205/1
AAGGAGATTCTACGAGCAGATGAACGGGCCTGTGGCAGGTGCCTCCCGCCAGGAGAACGGCGC
+
HJJJGHIGIIJJIGIJIIIJFIIJEFGI8EDHCHFHHFF.;6;;@BD89?/;?9?8?309550
@SRR1039508.40 HWI-ST177:290:C0TECACXX:1:1101:4121:2078/1
GGCTGGGAGGACCTCCTNGGCCTTGGCTGCTTCCTGTGAGTGGTCTACATTTTGCCGAGCTGC
+
HJJJJJJIJJHIJJJJJ#0?DHHIIJIIIIHIHJIJIIIJHHHCHEHHGHHHFFFFDCBDBDD`;
  var inp = document.getElementById("fqa-in"), err = document.getElementById("fqa-err"),
      stats = document.getElementById("fqa-stats"), chart = document.getElementById("fqa-chart");
  function fmt(n, d){ return n.toLocaleString("pt-BR", { minimumFractionDigits: d || 0, maximumFractionDigits: d || 0 }); }
  function cor(q){ return q >= 30 ? "#2e9d5b" : (q >= 20 ? "#d9a514" : "#d0463b"); }
  function box(t, v){ return '<div class="fqa-box"><small>' + t + '</small><b>' + v + '</b></div>'; }
  function analisar(){
    err.textContent = ""; stats.innerHTML = ""; chart.innerHTML = "";
    var L = inp.value.replace(/\r/g, "").split("\n");
    while (L.length && !L[L.length - 1].trim()) L.pop();
    if (!L.length) { err.textContent = "Cole algumas leituras no quadro acima."; return; }
    if (L.length % 4) err.textContent = "Aviso: o número de linhas não é múltiplo de 4. A última leitura incompleta foi ignorada.";
    var n = Math.floor(L.length / 4), bases = 0, soma = 0, q30 = 0, comN = 0, minL = Infinity, maxL = 0, pos = [], cnt = [];
    for (var r = 0; r < n; r++) {
      var h = L[4*r], s = L[4*r + 1].trim(), p = L[4*r + 2], q = L[4*r + 3].trim();
      if (h[0] !== "@" || p[0] !== "+") { err.textContent = "A leitura " + (r + 1) + " não está no formato FASTQ: a 1ª linha deve começar com @ e a 3ª com +."; stats.innerHTML = ""; return; }
      if (s.length !== q.length) { err.textContent = "Na leitura " + (r + 1) + ", a sequência (" + s.length + ") e a qualidade (" + q.length + ") têm tamanhos diferentes."; return; }
      if (/N/i.test(s)) comN++;
      minL = Math.min(minL, s.length); maxL = Math.max(maxL, s.length);
      for (var i = 0; i < q.length; i++) {
        var v = q.charCodeAt(i) - 33;
        if (v < 0 || v > 93) { err.textContent = "Símbolo de qualidade fora do padrão Phred+33 na leitura " + (r + 1) + "."; return; }
        bases++; soma += v; if (v >= 30) q30++;
        pos[i] = (pos[i] || 0) + v; cnt[i] = (cnt[i] || 0) + 1;
      }
    }
    stats.innerHTML = box("Leituras", fmt(n)) + box("Bases", fmt(bases)) +
      box("Tamanho", minL === maxL ? minL : minL + "–" + maxL) + box("Q média", fmt(soma / bases, 1)) +
      box("Bases ≥ Q30", fmt(100 * q30 / bases, 1) + "%") + box("Leituras com N", fmt(comN) + ' <span style="font-size:.7em;font-weight:500">' + fmt(100 * comN / n, 1) + "%</span>");
    var W = 640, H = 200, ml = 30, mb = 22, mt = 8, w = (W - ml - 6) / pos.length, y = function(v){ return mt + (H - mt - mb) * (1 - v / 42); };
    var g = '<svg viewBox="0 0 ' + W + ' ' + H + '" role="img" aria-label="Qualidade média por posição da leitura">';
    [0, 10, 20, 30, 40].forEach(function(t){ g += '<line x1="' + ml + '" x2="' + (W - 4) + '" y1="' + y(t) + '" y2="' + y(t) + '" stroke="currentColor" stroke-opacity=".12"/><text x="' + (ml - 6) + '" y="' + (y(t) + 3) + '" text-anchor="end">' + t + '</text>'; });
    pos.forEach(function(sv, i){
      var m = sv / cnt[i];
      g += '<rect x="' + (ml + i * w + w * .12) + '" y="' + y(m) + '" width="' + (w * .76) + '" height="' + (y(0) - y(m)) + '" fill="' + cor(m) + '"><title>posição ' + (i + 1) + ': Q' + fmt(m, 1) + '</title></rect>';
      if (i === 0 || (i + 1) % 10 === 0 || i === pos.length - 1) g += '<text x="' + (ml + i * w + w / 2) + '" y="' + (H - 6) + '" text-anchor="middle">' + (i + 1) + '</text>';
    });
    g += '</svg>';
    chart.innerHTML = '<p>Qualidade média em cada posição da leitura (passe o mouse sobre as barras)</p>' + g +
      '<div class="fqa-leg"><span><i style="background:#2e9d5b"></i>Q30 ou mais</span><span><i style="background:#d9a514"></i>Q20 a Q29</span><span><i style="background:#d0463b"></i>abaixo de Q20</span></div>';
  }
  document.getElementById("fqa-go").addEventListener("click", analisar);
  document.getElementById("fqa-ex").addEventListener("click", function(){ inp.value = EXEMPLO; analisar(); });
  document.getElementById("fqa-clr").addEventListener("click", function(){ inp.value = ""; err.textContent = ""; stats.innerHTML = ""; chart.innerHTML = ""; inp.focus(); });
  inp.value = EXEMPLO; analisar();
})();
</script>
</div>

Algumas coisas para observar:

- No exemplo, a primeira posição tem média menor que as seguintes. Nas 100 mil leituras acontece o mesmo (Q38,7 na 1ª base contra Q40,3 na 2ª).
- As posições 16 a 23 também caem no exemplo, puxadas pelos `#` da leitura 1. Com 40 leituras, uma leitura ruim pesa muito; com 100 mil, ela some na média. Por isso as conclusões sobre a qualidade usam muitas leituras.
- Cole a saída de `zcat SEU_ARQUIVO.fastq.gz | head -n 4000` (mil leituras) para ver o padrão da sua amostra.

---

## Cola para salvar

| Para... | Use |
|---|---|
| baixar um FASTQ | `wget URL` ou `curl -O URL` |
| conferir o download | `md5sum arq.fastq.gz` |
| espiar sem baixar | <code>curl -s URL &#124; zcat &#124; head -n 4</code> |
| ver a primeira leitura | <code>zcat arq.fastq.gz &#124; head -n 4</code> |
| contar as leituras | <code>echo $(( $(zcat arq.fastq.gz &#124; wc -l) / 4 ))</code> |
| só as sequências | `awk 'NR % 4 == 2'` |
| só as qualidades | `awk 'NR % 4 == 0'` |
| tamanho das leituras | <code>awk 'NR % 4 == 2 {print length($0)}' &#124; sort &#124; uniq -c</code> |
| contar cada símbolo | <code>fold -w1 &#124; sort &#124; uniq -c</code> |

No próximo post, o **MW Curiosidade** fecha o ciclo com uma pergunta que já apareceu aqui várias vezes: [por que a qualidade é escrita com `J`, `?` e `#`](qualidade-phred.md), e não com números?

---

## Referências

[^1]: Himes BE, Jiang X, Wagner P, Hu R, Wang Q, Klanderman B, et al. RNA-Seq transcriptome profiling identifies CRISPLD2 as a glucocorticoid responsive gene that modulates cytokine function in airway smooth muscle cells. *PLOS ONE*. 2014;9(6):e99625. doi: [10.1371/journal.pone.0099625](https://doi.org/10.1371/journal.pone.0099625).

[^2]: Leinonen R, Akhtar R, Birney E, Bower L, Cerdeno-Tárraga A, Cheng Y, et al. The European Nucleotide Archive. *Nucleic Acids Research*. 2011;39(suppl 1):D28–D31. doi: [10.1093/nar/gkq967](https://doi.org/10.1093/nar/gkq967).

[^3]: Ewing B, Green P. Base-calling of automated sequencer traces using phred. II. Error probabilities. *Genome Research*. 1998;8(3):186–194. doi: [10.1101/gr.8.3.186](https://doi.org/10.1101/gr.8.3.186).

[^4]: Cock PJA, Fields CJ, Goto N, Heuer ML, Rice PM. The Sanger FASTQ file format for sequences with quality scores, and the Solexa/Illumina FASTQ variants. *Nucleic Acids Research*. 2010;38(6):1767–1771. doi: [10.1093/nar/gkp1137](https://doi.org/10.1093/nar/gkp1137).
