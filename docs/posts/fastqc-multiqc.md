---
title: "FastQC e MultiQC: como ler cada gráfico"
description: "Como rodar o FastQC e o MultiQC, o que cada um dos 11 módulos do relatório mostra e quais alertas são normais em RNA-Seq, com o relatório real de uma amostra pareada."
serie: "Qualidade antes de tudo"
parte: 2
de: 4
tags:
  - Postagem
  - MW Toolbox
  - Qualidade
  - FastQC
  - MultiQC
---

# 🧰 FastQC e MultiQC: como ler cada gráfico

> **Um comando gera onze verificações do seu FASTQ, cada uma com um semáforo. O difícil não é rodar: é saber quais luzes vermelhas importam, porque em RNA-Seq algumas acendem sempre.**

!!! tip "Para quem tem pressa"
    `fastqc -o pasta arquivo.fastq.gz` gera um relatório `.html` com 11 módulos, cada um marcado como **passou**, **atenção** ou **falhou**. Os limites do semáforo foram pensados para DNA genômico, então em RNA-Seq é **normal** ver alerta em *composição por base*, *duplicação*, *sequências super-representadas* e, às vezes, *GC por leitura*. O que realmente importa: **qualidade por base**, **adaptadores** e picos estranhos. Com várias amostras, o `multiqc pasta` junta todos os relatórios num só. Na amostra SRR1039508, o semáforo acendeu vermelho só na duplicação da R1 e amarelo em sequências super-representadas (nas duas leituras) e em N por base e duplicação (na R2). A qualidade por base e os adaptadores passaram nas duas.

Este é o **MW Toolbox**, a série das ferramentas. No [post anterior](qualidade-sequenciamento.md) vimos o que pode estragar uma leitura. Aqui vamos ver a ferramenta que detecta esses problemas, rodando no par completo da amostra **SRR1039508** (22,9 milhões de pares de leituras)[^1], a mesma do ciclo anterior.

<figure markdown>
![Capa do carrossel MW Toolbox #002, em verde-petróleo e turquesa, com o título "FastQC e MultiQC: cada gráfico" e um terminal rodando o fastqc](../assets/fastqc_multiqc/slide-capa.jpg){ width="380" }
<figcaption>A capa do carrossel no Instagram.</figcaption>
</figure>

---

## As duas ferramentas

| | FastQC | MultiQC |
|---|---|---|
| O que faz | analisa **um** FASTQ e gera um relatório | **junta** relatórios de várias amostras e ferramentas |
| Entrada | arquivos `.fastq` ou `.fastq.gz` (e BAM/SAM) | uma ou mais pastas com relatórios |
| Saída | `_fastqc.html` + `_fastqc.zip` por arquivo | `multiqc_report.html` + pasta `multiqc_data/` |
| Linguagem | Java | Python |
| Referência | Babraham Bioinformatics[^2] | Ewels et al., 2016[^3] |

As duas estão no Bioconda:

```bash
conda install -c bioconda fastqc multiqc
```

Usamos FastQC v0.12.1 e MultiQC 1.18.

---

## Passo 1: rodar o FastQC

```bash
mkdir qc_bruto
fastqc -t 2 -o qc_bruto SRR1039508_1.fastq.gz SRR1039508_2.fastq.gz
```

| Opção | O que faz |
|---|---|
| `-o qc_bruto` | pasta de saída. **Ela precisa existir**: o FastQC não cria. |
| `-t 2` | analisa 2 arquivos ao mesmo tempo, um por núcleo. Não acelera um arquivo sozinho. |

O FastQC lê o arquivo inteiro, sem descompactar no disco. Para os dois arquivos (22,9 milhões de leituras cada), levou **94 segundos** num computador com 6 núcleos e 16 GB de RAM. Para cada arquivo, ele gera:

```text
qc_bruto/
├── SRR1039508_1_fastqc.html   ← o relatório, para abrir no navegador
├── SRR1039508_1_fastqc.zip    ← os mesmos dados em texto (fastqc_data.txt, summary.txt)
├── SRR1039508_2_fastqc.html
└── SRR1039508_2_fastqc.zip
```

---

## Passo 2: leia o semáforo

Cada módulo recebe um status: ✅ **PASS** (passou), ⚠️ **WARN** (atenção) ou ❌ **FAIL** (falhou). O resumo também fica em texto, dentro do `.zip`:

```bash
unzip -p qc_bruto/SRR1039508_1_fastqc.zip SRR1039508_1_fastqc/summary.txt
```

O resultado da nossa amostra:

| Módulo | R1 | R2 |
|---|:---:|:---:|
| Estatísticas básicas (*Basic Statistics*) | ✅ | ✅ |
| Qualidade por base (*Per base sequence quality*) | ✅ | ✅ |
| Qualidade por *tile* (*Per tile sequence quality*) | – | – |
| Qualidade por leitura (*Per sequence quality scores*) | ✅ | ✅ |
| Composição por base (*Per base sequence content*) | ✅ | ✅ |
| GC por leitura (*Per sequence GC content*) | ✅ | ✅ |
| N por base (*Per base N content*) | ✅ | ⚠️ |
| Tamanho das leituras (*Sequence Length Distribution*) | ✅ | ✅ |
| Duplicação (*Sequence Duplication Levels*) | ❌ | ⚠️ |
| Sequências super-representadas (*Overrepresented sequences*) | ⚠️ | ⚠️ |
| Adaptadores (*Adapter Content*) | ✅ | ✅ |

✅ passou · ⚠️ atenção · ❌ falhou · – o módulo não rodou (veja [qualidade por *tile*](fastqc-multiqc.md#qualidade-por-tile-per-tile-sequence-quality))

!!! warning "O semáforo não conhece o seu experimento"
    Os limites de cada módulo foram definidos pensando em **DNA genômico aleatório**. Um RNA-Seq perfeitamente bom pode ter falhas, e um dado ruim pode passar em quase tudo. O próprio manual do FastQC avisa que os status são só um guia de onde olhar primeiro[^2].

---

## Passo 3: os módulos, um por um

### Estatísticas básicas (*Basic Statistics*)

Uma tabela, sem semáforo de verdade: nome do arquivo, codificação da qualidade, número de leituras, tamanho e GC médio. É o primeiro lugar para conferir se o arquivo é o que você pensa.

| Campo | R1 |
|---|---|
| Filename | `SRR1039508_1.fastq.gz` |
| Encoding | Sanger / Illumina 1.9 |
| Total Sequences | 22.935.521 |
| Sequences flagged as poor quality | 0 |
| Sequence length | 63 |
| %GC | 50 |

A linha *Encoding* confirma o que vimos no [MW Curiosidade](qualidade-phred.md): *Sanger / Illumina 1.9* é o **Phred+33**.

### Qualidade por base (*Per base sequence quality*)

**O gráfico mais importante.** Para cada posição da leitura, um *boxplot* das notas Phred de todas as leituras:

- a **caixa amarela** vai do 1º ao 3º quartil (metade das leituras está nessa faixa);
- a **linha vermelha** dentro da caixa é a mediana;
- os **bigodes** vão do 10º ao 90º percentil;
- a **linha azul** é a média.

O fundo é colorido: **verde** (Q28 ou mais), **laranja** (Q20 a Q28) e **vermelho** (abaixo de Q20). Uma queda suave no fim é normal. Caixas que entram no vermelho no meio da leitura são problema.

<figure markdown>
![Slide do carrossel com o boxplot da qualidade por posição da leitura R1 da amostra SRR1039508, todo no fundo verde](../assets/fastqc_multiqc/slide-qualidade.jpg){ width="380" }
<figcaption>Qualidade por posição da leitura R1: as caixas ficam no fundo verde do começo ao fim, e a média cai de Q40,1 para Q33,9 na última base.</figcaption>
</figure>

### Qualidade por *tile* (*Per tile sequence quality*)

A lâmina Illumina é dividida em pequenas áreas, os *tiles*. Este mapa de calor mostra se alguma área teve qualidade pior que a média, como uma bolha de ar ou sujeira na lâmina. Azul é bom; manchas quentes indicam uma área ruim. Status nesta amostra: não aparece. Para rodar, o FastQC precisa da posição de cada leitura na lâmina, que vem no cabeçalho. A cópia que usamos, convertida do arquivo `.sra` da NCBI, ganhou cabeçalhos simplificados (`@SRR1039508.1/1`) e perdeu essa informação, então o módulo foi pulado. No primeiro milhão de leituras baixado do ENA, que mantém o cabeçalho original, o módulo **passou**.

### Qualidade por leitura (*Per sequence quality scores*)

Um histograma da nota **média** de cada leitura. O esperado é um pico só, lá no alto. Um segundo pico mais baixo indica um grupo de leituras ruins.

### Composição por base (*Per base sequence content*)

A porcentagem de A, C, G e T em cada posição. Numa biblioteca aleatória, as quatro linhas seriam retas e paralelas. Em RNA-Seq, as **primeiras ~10 posições** são tortas por causa dos **hexâmeros aleatórios** usados para fazer o cDNA[^4]. O FastQC dá alerta se A e T (ou G e C) diferem mais de 10% em alguma posição, e falha acima de 20%. Status nesta amostra: **passou** nas duas leituras do dado bruto. Depois do trimming, **falhou**: o Trim Galore corta um A solto no fim da leitura, porque ele pode ser o começo do adaptador (`AGATCGG…`), então as leituras que continuam com 63 bases nunca terminam em A. É um artefato do corte, não da amostra. Alerta aqui, em RNA-Seq, é **esperado**.

### GC por leitura (*Per sequence GC content*)

O histograma do GC de cada leitura, comparado com uma curva normal teórica. Um pico extra sugere contaminação; uma curva deformada, viés. Em RNA-Seq a curva costuma desviar um pouco da teórica, porque o transcriptoma não é uma amostra aleatória do genoma. Status nesta amostra: **passou** nas duas leituras, com um pico só em 50%.

### N por base (*Per base N content*)

A porcentagem de bases `N` (não lidas) em cada posição. Deve ficar perto de zero. Picos isolados acontecem quando um ciclo teve problema. É o caso da R2 desta amostra: na posição 9, **10,7%** das bases saíram como `N`, e o módulo ficou com **atenção**. Como é uma posição só, no meio da leitura, o trimming não corta: o alinhador conta o `N` como uma diferença.

### Tamanho das leituras (*Sequence Length Distribution*)

No dado bruto, todas as leituras costumam ter o mesmo tamanho (aqui, 63). **Depois do trimming**, o módulo dá alerta porque os tamanhos passam a variar. Isso é esperado.

### Duplicação (*Sequence Duplication Levels*)

Estima quantas leituras aparecem repetidas, olhando as primeiras 100 mil sequências distintas. Em RNA-Seq, genes muito expressos geram muitas leituras idênticas, e este módulo **quase sempre** dá alerta ou falha, sem que isso seja um problema. Status nesta amostra: **falhou** na R1 (50,3% de duplicatas) e ficou com **atenção** na R2 (47,9%).

### Sequências super-representadas (*Overrepresented sequences*)

Lista as sequências que sozinhas somam mais de 0,1% das leituras e tenta adivinhar a origem. Em RNA-Seq, aparecem transcritos muito abundantes (mitocondriais, ribossomais) e, às vezes, **adaptador**. Status nesta amostra: **atenção** nas duas leituras. Na R1, uma única sequência soma 0,35% das leituras e foi identificada como *TruSeq Adapter, Index 2*: são dímeros de adaptador, dois adaptadores ligados sem cDNA no meio. Na R2, a mais frequente (0,15%) bate com o *Illumina Single End PCR Primer 1*, que também é sequência de adaptador.

### Adaptadores (*Adapter Content*)

A porcentagem acumulada de leituras que contêm um adaptador conhecido até cada posição. A curva sobe da esquerda para a direita, porque quanto mais longe na leitura, mais chance de ela ter atravessado o fragmento. Uma curva alta indica que é preciso cortar. Status nesta amostra: **passou** nas duas leituras. Na última posição avaliada, só 0,21% das leituras tinham adaptador.

---

## Passo 4: alertas normais em RNA-Seq

| Módulo | Por que acende em RNA-Seq | Preocupar? |
|---|---|---|
| Composição por base | viés dos hexâmeros nas primeiras bases | não |
| Duplicação | genes muito expressos | não |
| Super-representadas | transcritos abundantes | só se for adaptador ou contaminante |
| GC por leitura | o transcriptoma não tem o GC do genoma | só se houver pico extra |
| Tamanho das leituras | depois do trimming, os tamanhos variam | não |

E os que **merecem atenção**: qualidade por base caindo no vermelho, qualidade por *tile* com manchas, adaptadores altos, N alto e picos estranhos de GC.

---

## Passo 5: MultiQC para juntar tudo

Com duas leituras, abrir dois relatórios é fácil. Com 30 amostras pareadas, são 60. O MultiQC procura relatórios conhecidos dentro das pastas e monta **um único relatório**, com todas as amostras no mesmo gráfico:

```bash
multiqc qc_bruto -o multiqc
```

A tabela *General Statistics* do relatório da nossa amostra:

| Amostra | % duplicatas | % GC | Tamanho médio | Leituras (milhões) | % módulos com falha |
|---|---|---|---|---|---|
| SRR1039508_1 | 50,3% | 50% | 63 | 22,9 | 10% |
| SRR1039508_2 | 47,9% | 50% | 63 | 22,9 | 0% |

É nessa tabela, e nos gráficos sobrepostos, que uma **amostra estranha** aparece: a única com 60% de duplicação, a única com GC deslocado, a única com metade das leituras. O MultiQC também lê os relatórios do Trim Galore, do STAR, do Salmon e de muitas outras ferramentas, então o mesmo relatório acompanha o pipeline inteiro.

---

## Cola para salvar

| Para... | Use |
|---|---|
| instalar | `conda install -c bioconda fastqc multiqc` |
| relatório de um arquivo | `fastqc -o pasta arquivo.fastq.gz` |
| vários arquivos, 4 de cada vez | `fastqc -t 4 -o pasta *.fastq.gz` |
| ver o semáforo no terminal | `unzip -p pasta/X_fastqc.zip X_fastqc/summary.txt` |
| juntar todos os relatórios | `multiqc pasta -o saida` |

No próximo post, o **MW na Prática** coloca isso para rodar junto com a limpeza: [QC e trimming em 3 comandos](qc-trimming.md).

---

## Referências

[^1]: Himes BE, Jiang X, Wagner P, Hu R, Wang Q, Klanderman B, et al. RNA-Seq transcriptome profiling identifies CRISPLD2 as a glucocorticoid responsive gene that modulates cytokine function in airway smooth muscle cells. *PLOS ONE*. 2014;9(6):e99625. doi: [10.1371/journal.pone.0099625](https://doi.org/10.1371/journal.pone.0099625).

[^2]: Andrews S. FastQC: a quality control tool for high throughput sequence data. Babraham Bioinformatics; 2010. Disponível em: [bioinformatics.babraham.ac.uk/projects/fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

[^3]: Ewels P, Magnusson M, Lundin S, Käller M. MultiQC: summarize analysis results for multiple tools and samples in a single report. *Bioinformatics*. 2016;32(19):3047–3048. doi: [10.1093/bioinformatics/btw354](https://doi.org/10.1093/bioinformatics/btw354).

[^4]: Hansen KD, Brenner SE, Dudoit S. Biases in Illumina transcriptome sequencing caused by random hexamer priming. *Nucleic Acids Research*. 2010;38(12):e131. doi: [10.1093/nar/gkq224](https://doi.org/10.1093/nar/gkq224).
