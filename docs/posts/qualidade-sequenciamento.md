---
title: "O que estraga uma leitura?"
description: "Os problemas mais comuns num dado de sequenciamento, de onde vêm e quais são normais em RNA-Seq: queda de qualidade, adaptadores, duplicatas, viés de GC e o viés dos hexâmeros, com números de uma amostra real."
serie: "Qualidade antes de tudo"
parte: 1
de: 4
tags:
  - Postagem
  - MW Explica
  - Qualidade
  - FASTQ
  - Controle de qualidade
---

# 🔍 O que estraga uma leitura? Qualidade, adaptadores, duplicatas e viés de GC

> **A nota Phred diz se cada base é confiável. Mas uma leitura pode ter notas ótimas e mesmo assim atrapalhar a análise: pode ser um pedaço de adaptador, uma cópia da PCR ou um fragmento favorecido pela química.**

!!! tip "Para quem tem pressa"
    O controle de qualidade procura cinco coisas. **Qualidade baixa**: a nota cai no fim da leitura por causa do *phasing*; corta-se a ponta. **Adaptador**: quando o fragmento é mais curto que a leitura, o aparelho entra na sequência artificial; corta-se o adaptador. **Duplicatas**: leituras idênticas podem ser cópias da PCR ou genes muito expressos; em RNA-Seq sem UMIs, **não se removem**. **Viés de GC**: a PCR favorece alguns fragmentos; observa-se e, se preciso, corrige-se na análise. **Começo torto**: as primeiras ~10 bases têm composição desigual por causa dos hexâmeros aleatórios; é **normal** em RNA-Seq e não se corta. Na amostra SRR1039508, a nota média caiu de Q40 para Q33,9 no fim da leitura, 0,21% das leituras R1 terminavam com 13 bases ou mais de adaptador, 50% seriam duplicatas, a curva de GC teve um pico só, em 50%, e o começo torto foi leve o bastante para o FastQC deixar passar.

Este é o **MW Explica**, que abre o ciclo **"Qualidade antes de tudo"**. No ciclo anterior aprendemos a [abrir um FASTQ real](fastq-real.md) e a [ler a nota Phred](qualidade-phred.md) de cada base. Agora vamos ver o que mais pode dar errado. Todos os números desta página saíram do **FastQC** e do **Trim Galore**, rodados no par completo da amostra **SRR1039508** (22,9 milhões de pares de leituras de 63 bases)[^1]. Os comandos estão no [MW na Prática](qc-trimming.md) deste ciclo.

<figure markdown>
![Capa do carrossel MW Explica #006, em azul-marinho com ciano e verde-limão, com a pergunta "O que estraga uma leitura?"](../assets/qualidade_seq/slide-capa.jpg){ width="380" }
<figcaption>A capa do carrossel no Instagram.</figcaption>
</figure>

---

## Onde o dado pode falhar

Cada leitura nasce de um **fragmento** de cDNA preso entre dois **adaptadores**, as sequências artificiais que permitem que o fragmento grude na lâmina e seja lido. Numa biblioteca pareada, o aparelho lê o fragmento pelas duas pontas: a leitura **R1** de um lado, a **R2** do outro.

```text
   adaptador ─┬──────────── fragmento de cDNA ────────────┬─ adaptador
              R1 ──────────▶                ◀────────── R2
```

Os problemas podem estar em três níveis:

| Nível | Problema | O que se vê no FastQC |
|---|---|---|
| Base | qualidade baixa | *Per base sequence quality* |
| Leitura | adaptador | *Adapter Content*, *Overrepresented sequences* |
| Biblioteca | duplicatas, viés de GC, viés de composição | *Sequence Duplication Levels*, *Per sequence GC content*, *Per base sequence content* |

---

## 1. A qualidade cai no fim

O sequenciamento Illumina lê uma base por ciclo. Cada ponto da lâmina é um **cluster** com milhares de cópias da mesma molécula, e o sinal só é limpo quando todas avançam juntas. A cada ciclo, uma fração pequena das cópias fica atrasada (*phasing*) ou adiantada (*prephasing*). O erro se acumula, o sinal de cada ciclo se mistura com o dos vizinhos e a nota Phred desce perto do fim da leitura[^2].

Na nossa amostra:

| | Nota média máxima | Nota média na última base (63) |
|---|---|---|
| R1 | Q40,1 | Q33,9 |
| R2 | Q39,9 | Q33,9 |

As duas leituras terminam acima de **Q30**, ou seja, menos de 1 erro a cada 1.000 bases: uma amostra de boa qualidade. A R2 tem ainda uma queda isolada na **posição 9**, que não é *phasing*: foi um ciclo com problema, em que 10,7% das bases saíram como `N`. Voltamos a ela no [MW Toolbox](fastqc-multiqc.md).

**O que fazer:** cortar as pontas com nota baixa (*quality trimming*). O Trim Galore, por padrão, corta do fim da leitura as bases com nota abaixo de Q20. Na nossa amostra, isso removeu 0,8% das bases da R1 e 1,2% da R2.

---

## 2. Quando a leitura passa do ponto: adaptadores

O aparelho lê um número fixo de bases (aqui, 63). Se o fragmento de cDNA é **mais curto** que isso, a leitura atravessa o fragmento e continua no adaptador do outro lado. O fim dessa leitura não pertence ao organismo: é a sequência artificial, que começa com **`AGATCGGAAGAGC`** nos kits TruSeq da Illumina.

```text
fragmento longo:   [==========================] AGATCGG…
leitura:            ─────────────────▶            (toda útil)

fragmento curto:   [=========] AGATCGGAAGAGC…
leitura:            ─────────────────▶            (o fim é adaptador)
```

Na nossa amostra, o Trim Galore achou adaptador em **33,2%** das leituras R1 e **33,2%** das R2. Parece muito, mas na R1 **92%** desses casos eram só o comecinho do adaptador, 1 ou 2 bases no fim da leitura, que podem até ser coincidência. Com 13 bases ou mais de adaptador, eram só **0,21%** das leituras. Mas o FastQC encontrou um caso extremo: **0,35%** das leituras R1 eram uma mesma sequência, marcada como *TruSeq Adapter, Index 2*. São **dímeros de adaptador**: dois adaptadores que se ligaram sem nenhum cDNA no meio.

```text
ACACGTCTGAACTCCAGTCACCGATGTATCTCGTATGCCGTCTTCTGCTT
                     ^^^^^^ índice da amostra (CGATGT)
```

**O que fazer:** cortar o adaptador. É o principal trabalho do Trim Galore, que usa o Cutadapt por baixo[^3]. Leituras que ficam curtas demais depois do corte são descartadas.

---

## 3. Duplicata nem sempre é erro

Duas leituras idênticas podem ter duas origens bem diferentes:

- **Artefato da PCR.** No preparo da biblioteca, a PCR copia os fragmentos. Uma mesma molécula pode ser copiada muitas vezes e lida mais de uma vez. Isso infla a contagem sem informação nova.
- **Biologia.** Um gene muito expresso produz milhares de moléculas de RNA. Mesmo fragmentadas ao acaso, muitas acabam começando no mesmo ponto. São moléculas diferentes que, por acaso, geram leituras iguais.

No DNA genômico, a segunda situação é rara, e duplicatas costumam ser removidas. No RNA-Seq ela é a regra: os genes mais expressos dominam a biblioteca. Na nossa amostra, o FastQC estima que **50,3%** das leituras R1 são duplicatas, e o módulo ficou com status **falhou (*FAIL*). Na R2, 47,9%, com status de atenção (*WARN*)**.

!!! warning "Não remova duplicatas em RNA-Seq comum"
    Sem uma forma de distinguir as cópias da PCR das moléculas originais, remover duplicatas apaga sinal biológico verdadeiro, principalmente dos genes mais expressos. Um estudo que comparou três protocolos mostrou que boa parte das duplicatas identificadas pelo computador **não eram cópias da PCR**, e que removê-las não melhorou a exatidão nem a precisão das contagens: em alguns casos, piorou o poder estatístico e a taxa de falsos positivos da expressão diferencial[^4]. A exceção são protocolos com **UMIs** (*unique molecular identifiers*): códigos aleatórios colados em cada molécula **antes** da PCR, que permitem contar as moléculas originais.

---

## 4. A curva de GC

O FastQC calcula a porcentagem de G + C de cada leitura e monta um histograma. Depois, compara com uma curva normal com a mesma média, que é o que se esperaria de uma amostra aleatória do genoma.

- **Um pico extra** costuma indicar contaminação: outro organismo, com GC diferente, ou uma sequência muito repetida, como dímeros de adaptador.
- **A curva deslocada ou deformada** pode indicar viés da PCR, que amplifica melhor fragmentos com GC intermediário.

O viés de GC também afeta a contagem por gene: genes com GC muito alto ou muito baixo podem ficar sub-representados, e isso varia entre amostras. Existem métodos de normalização que corrigem esse efeito[^5].

Na nossa amostra, a curva da R1 tem **um pico só**, com média de **50%** de GC, e o FastQC deu status **passou (*PASS*)**. Em RNA-Seq, um desvio leve da curva teórica é comum: o transcriptoma não é uma amostra aleatória do genoma, e alguns genes muito expressos pesam no histograma.

---

## 5. O começo torto: viés dos hexâmeros

Muitos protocolos de RNA-Seq transformam o RNA em cDNA usando **hexâmeros aleatórios**: pequenos *primers* de 6 bases que se ligam em qualquer ponto do RNA. Na teoria, todas as combinações se ligam igualmente. Na prática, algumas se ligam melhor que outras. O resultado é que **as primeiras ~10 bases das leituras têm uma composição desigual**[^6].

Nas primeiras posições da R1 da nossa amostra:

| Posição | A | C | G | T |
|---|---|---|---|---|
| 1 | 23,7% | 24,9% | 22,8% | 28,6% |
| 2 | 23,6% | 25,7% | 23,9% | 26,9% |
| 3 | 24,1% | 26,0% | 24,5% | 25,5% |
| 4 | 24,0% | 26,1% | 24,9% | 25,0% |
| 5 | 24,3% | 25,6% | 25,6% | 24,5% |
| 10 | 25,2% | 25,0% | 25,1% | 24,7% |

Na primeira base, o T chega a 28,6% e o G fica em 22,8%.

Da posição 10 em diante, as quatro bases ficam todas perto de 25%. O FastQC avalia isso no módulo *Per base sequence content*, que aqui ficou com status **passou (*PASS*): o desvio foi leve**. Em muitas amostras de RNA-Seq ele dá alerta ou falha.

**O que fazer:** nada. O viés é esperado e não indica leitura ruim. Cortar as primeiras bases não melhora a análise de expressão e só joga dados fora.

---

## Resumo: o que fazer com cada um

| Problema | Causa | O que fazer em RNA-Seq |
|---|---|---|
| Qualidade baixa no fim | *phasing* acumulado nos ciclos | cortar as pontas (Q < 20) |
| Adaptador | fragmento mais curto que a leitura | cortar o adaptador |
| Duplicatas | PCR **ou** genes muito expressos | manter (sem UMIs) |
| Viés de GC | PCR favorece certos fragmentos | observar; normalizar se preciso |
| Começo torto | hexâmeros aleatórios | nada: é esperado |

No próximo post, o **MW Toolbox** mostra a ferramenta que detecta tudo isso: [FastQC e MultiQC](fastqc-multiqc.md), gráfico por gráfico.

---

## Referências

[^1]: Himes BE, Jiang X, Wagner P, Hu R, Wang Q, Klanderman B, et al. RNA-Seq transcriptome profiling identifies CRISPLD2 as a glucocorticoid responsive gene that modulates cytokine function in airway smooth muscle cells. *PLOS ONE*. 2014;9(6):e99625. doi: [10.1371/journal.pone.0099625](https://doi.org/10.1371/journal.pone.0099625).

[^2]: Ledergerber C, Dessimoz C. Base-calling for next-generation sequencing platforms. *Briefings in Bioinformatics*. 2011;12(5):489–497. doi: [10.1093/bib/bbq077](https://doi.org/10.1093/bib/bbq077).

[^3]: Martin M. Cutadapt removes adapter sequences from high-throughput sequencing reads. *EMBnet.journal*. 2011;17(1):10–12. doi: [10.14806/ej.17.1.200](https://doi.org/10.14806/ej.17.1.200).

[^4]: Parekh S, Ziegenhain C, Vieth B, Enard W, Hellmann I. The impact of amplification on differential expression analyses by RNA-seq. *Scientific Reports*. 2016;6:25533. doi: [10.1038/srep25533](https://doi.org/10.1038/srep25533).

[^5]: Risso D, Schwartz K, Sherlock G, Dudoit S. GC-content normalization for RNA-Seq data. *BMC Bioinformatics*. 2011;12:480. doi: [10.1186/1471-2105-12-480](https://doi.org/10.1186/1471-2105-12-480).

[^6]: Hansen KD, Brenner SE, Dudoit S. Biases in Illumina transcriptome sequencing caused by random hexamer priming. *Nucleic Acids Research*. 2010;38(12):e131. doi: [10.1093/nar/gkq224](https://doi.org/10.1093/nar/gkq224).
