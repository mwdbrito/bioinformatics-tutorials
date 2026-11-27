---
title: "QC e trimming em 3 comandos"
description: "Tutorial com uma amostra pareada real de RNA-Seq: FastQC no dado bruto, Trim Galore para cortar adaptadores e pontas ruins e MultiQC para comparar antes e depois, com todos os números do relatório."
serie: "Qualidade antes de tudo"
parte: 3
de: 4
tags:
  - Postagem
  - MW na Prática
  - Qualidade
  - FastQC
  - Trim Galore
  - MultiQC
---

# 🧪 QC e trimming em 3 comandos: FastQC, Trim Galore e MultiQC

> **A mesma amostra real do ciclo anterior, agora com as duas leituras do par: relatório do dado bruto, limpeza de adaptadores e pontas ruins, e a comparação de antes e depois.**

!!! tip "Para quem tem pressa"
    Três comandos: `fastqc` no dado bruto, `trim_galore --paired --fastqc` para cortar e já gerar o relatório do dado limpo, e `multiqc` para juntar tudo. Na amostra SRR1039508 (22,9 milhões de pares), o trimming foi leve: removeu 0,8% das bases da R1 e 1,2% da R2 por qualidade, tirou o adaptador do fim das leituras (de 0,21% para zero) e descartou só 0,91% dos pares.

Este é o **MW na Prática** do ciclo "Qualidade antes de tudo". No [MW Explica](qualidade-sequenciamento.md) vimos o que pode estragar uma leitura; no [MW Toolbox](fastqc-multiqc.md), como ler cada gráfico do FastQC. Aqui juntamos tudo num fluxo de trabalho de verdade. Como no [post do FASTQ real](fastq-real.md), **todo número desta página saiu de um comando rodado na amostra inteira**.

<figure markdown>
![Capa do carrossel MW na Prática #003, em estilo de quadro-negro, com o título "QC e trimming em 3 comandos" e os três comandos escritos a giz](../assets/qc_trimming/slide-capa.jpg){ width="380" }
<figcaption>A capa do carrossel no Instagram.</figcaption>
</figure>

---

## Antes de começar

### As ferramentas

| Ferramenta | Versão usada | O que faz |
|---|---|---|
| FastQC | v0.12.1 | relatório de qualidade de cada FASTQ |
| Trim Galore[^4] | 0.6.10 | corta adaptadores e pontas de baixa qualidade |
| Cutadapt | 4.4 | o motor de corte usado pelo Trim Galore[^2] |
| MultiQC | 1.18 | junta os relatórios num só[^3] |

Todas estão no Bioconda:

```bash
conda install -c bioconda fastqc trim-galore multiqc
```

O `trim-galore` do Bioconda já instala o Cutadapt junto.

### Os dados

A corrida **SRR1039508**, do estudo de Himes e colaboradores (2014)[^1]: RNA-Seq de músculo liso de via aérea humana, Illumina HiSeq 2000, **pareada**. No [post do FASTQ real](fastq-real.md) usamos só a R1; agora precisamos das duas:

```bash
mkdir -p ~/qc && cd ~/qc
wget https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR103/008/SRR1039508/SRR1039508_1.fastq.gz
wget https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR103/008/SRR1039508/SRR1039508_2.fastq.gz
```

São 1,2 GB por arquivo, com 22.935.521 leituras cada.

??? note "Download lento? Use a cópia da NCBI"
    O ENA às vezes fica lento. A NCBI guarda a mesma corrida no formato `.sra`, num servidor da Amazon, que costuma ser mais rápido. O `fasterq-dump`, do pacote `sra-tools`, converte o arquivo em FASTQ:

    ```bash
    curl -o SRR1039508.sra https://sra-pub-run-odp.s3.amazonaws.com/sra/SRR1039508/SRR1039508
    fasterq-dump --split-files -e 4 SRR1039508.sra
    gzip SRR1039508_1.fastq SRR1039508_2.fastq
    ```

    As leituras são as mesmas; só o cabeçalho de cada leitura muda um pouco. Foi assim que baixamos para este post.

---

## Comando 1: FastQC no dado bruto

```bash
mkdir qc_bruto
fastqc -t 2 -o qc_bruto SRR1039508_1.fastq.gz SRR1039508_2.fastq.gz
```

Levou **94 segundos** num computador com 6 núcleos e 16 GB de RAM. O semáforo:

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

### O que o relatório disse

- **Qualidade por base: ótima.** A média chega a Q40 e termina em Q33,9 na última base, nas duas leituras. Tudo no fundo verde.
- **Adaptador: pouco.** A curva do FastQC fica abaixo de 0,21% até o fim da leitura. Mas 0,35% das leituras R1 são uma sequência só, de **dímero de adaptador**, que aparece em *Overrepresented sequences*.
- **Duplicação: falhou na R1** (50,3%). Em RNA-Seq é esperado, e não se mexe.
- **N por base: atenção na R2.** Na posição 9, 10,7% das bases saíram como `N`, um ciclo ruim. Fica no meio da leitura, então o trimming não corta.

**Conclusão:** amostra boa. O trimming vai ser leve, só para tirar o adaptador e as pontas de qualidade mais baixa.

---

## Comando 2: Trim Galore

```bash
trim_galore --paired --cores 4 --fastqc -o dados_limpos \
    SRR1039508_1.fastq.gz SRR1039508_2.fastq.gz
```

| Opção | O que faz |
|---|---|
| `--paired` | trata R1 e R2 como par: se uma leitura fica curta demais e é descartada, a outra do par também sai, e os dois arquivos continuam com as leituras na mesma ordem |
| `--cores 4` | usa 4 núcleos no Cutadapt |
| `--fastqc` | roda o FastQC nas leituras limpas, ao final |
| `-o dados_limpos` | pasta de saída (essa o Trim Galore cria) |

Levou **8,5 minutos** (já contando o FastQC das leituras limpas). Sem nenhuma outra opção, o Trim Galore faz três coisas:

1. **Corta as pontas ruins**: remove do fim da leitura as bases com nota abaixo de **Q20**.
2. **Acha e corta o adaptador**: olha o primeiro milhão de leituras, procura os adaptadores mais comuns e escolhe o que aparece mais. Na nossa amostra, no primeiro milhão de leituras ele achou 1.736 com o adaptador Illumina (`AGATCGGAAGAGC`), 6 com o Nextera e 1 com o de small RNA, e escolheu o Illumina.
3. **Descarta leituras curtas**: se, depois do corte, uma das leituras do par ficar com menos de **20 bases**, o par todo sai.

A saída:

```text
dados_limpos/
├── SRR1039508_1_val_1.fq.gz              ← R1 limpa
├── SRR1039508_2_val_2.fq.gz              ← R2 limpa
├── SRR1039508_1.fastq.gz_trimming_report.txt
├── SRR1039508_2.fastq.gz_trimming_report.txt
├── SRR1039508_1_val_1_fastqc.html        ← FastQC do limpo
└── SRR1039508_2_val_2_fastqc.html
```

O sufixo `_val` vem de *validated*: são as leituras que passaram na validação do par.

### O que foi cortado

O relatório de cada leitura fica em `_trimming_report.txt`. O trecho principal da R1:

```text
Total reads processed:              22,935,521
Reads with adapters:                 7,615,940 (33.2%)
Reads written (passing filters):    22,935,521 (100.0%)

Total basepairs processed: 1,444,937,823 bp
Quality-trimmed:              11,823,536 bp (0.8%)
Total written (filtered):  1,420,577,904 bp (98.3%)
```

Lado a lado:

| | R1 | R2 |
|---|---|---|
| Leituras com algum adaptador | 7.615.940 (33,2%) | 7.604.448 (33,2%) |
| Bases cortadas por qualidade | 0,8% | 1,2% |
| Bases que sobraram | 98,3% | 97,9% |

Os 33,2% assustam, mas o Cutadapt conta qualquer pedaço do adaptador, até 1 base. Na R1, **6.977.518** dessas leituras (92%) tinham só 1 ou 2 bases cortadas: um `A` ou um `AG` no fim, que pode ser adaptador ou coincidência. Com 13 bases ou mais de adaptador, eram **47.686** leituras, ou 0,21%.

Depois do corte, **208.135 pares** (0,91%) ficaram com uma das leituras abaixo de 20 bases e saíram. Entre eles estão os dímeros de adaptador, que depois do corte ficam praticamente sem nada. Sobraram **22.727.386 pares**.

---

## Comando 3: MultiQC

```bash
multiqc qc_bruto dados_limpos -o multiqc
```

O MultiQC encontra os 4 relatórios do FastQC (bruto e limpo, R1 e R2) e os 2 do Cutadapt, e junta tudo em `multiqc/multiqc_report.html`.

### Antes e depois

| R1 | Bruto | Limpo |
|---|---|---|
| Leituras | 22.935.521 | 22.727.386 |
| Tamanho | 63 | 20 a 63 (média 62,1) |
| Adaptador na última posição avaliada | 0,21% | 0% |
| Nota média na base 63 | Q33,9 | Q35,2 |
| Duplicação | 50,3% | 50,3% |
| Módulos com falha | 1 de 10 | 2 de 10 |

O adaptador sumiu e a nota média no fim da leitura subiu de Q33,9 para Q35,2, porque as pontas ruins foram cortadas. A duplicação não mudou: o trimming não mexe nela, e nem deveria. E o número de falhas **subiu**: o FastQC do dado limpo falhou em *composição por base*, porque as leituras que continuam com 63 bases nunca terminam em A (o Trim Galore corta um A solto no fim, que pode ser o começo do adaptador), e deu alerta em *tamanho das leituras*, porque agora elas variam. Os dois são efeitos esperados do corte. Na R2 o resultado é o mesmo: Q35,3 na última base e adaptador zerado.

<figure markdown>
![Slide do carrossel com a curva de adaptador por posição da leitura R1, antes e depois do trimming](../assets/qc_trimming/slide-antes-depois.jpg){ width="380" }
<figcaption>Adaptador acumulado por posição da leitura R1, no dado bruto e no limpo.</figcaption>
</figure>

---

## E se a sua amostra perder muito?

Nesta amostra o trimming mexeu pouco: é uma biblioteca boa, com fragmentos longos para leituras de 63 bases. Se o seu dado perder **muitas** leituras no trimming, desconfie da biblioteca, não do programa:

- **Muitas leituras com adaptador** e muitas descartadas indicam fragmentos curtos, comuns em RNA degradado ou em fragmentação exagerada.
- **Dímeros de adaptador** em grande quantidade indicam pouco material de partida ou falha na seleção de tamanho.
- **Qualidade ruim no meio da leitura** (não só no fim) indica problema na corrida. Confira com o núcleo de sequenciamento.

O trimming melhora um dado bom. Ele não salva um dado ruim.

---

## Cola para salvar

| Para... | Use |
|---|---|
| relatório do bruto | `fastqc -t 2 -o qc_bruto R1.fastq.gz R2.fastq.gz` |
| cortar, mantendo os pares | `trim_galore --paired R1.fastq.gz R2.fastq.gz` |
| ... e já fazer o QC do limpo | `trim_galore --paired --fastqc -o dados_limpos R1 R2` |
| mais núcleos no corte | `--cores 4` |
| juntar tudo | `multiqc qc_bruto dados_limpos -o multiqc` |
| as leituras limpas | `dados_limpos/*_val_1.fq.gz` e `*_val_2.fq.gz` |

No próximo post, o **MW Curiosidade** fecha o ciclo com um personagem que aparece em quase toda corrida Illumina: [o genoma de um vírus, o PhiX](phix.md).

---

## Referências

[^1]: Himes BE, Jiang X, Wagner P, Hu R, Wang Q, Klanderman B, et al. RNA-Seq transcriptome profiling identifies CRISPLD2 as a glucocorticoid responsive gene that modulates cytokine function in airway smooth muscle cells. *PLOS ONE*. 2014;9(6):e99625. doi: [10.1371/journal.pone.0099625](https://doi.org/10.1371/journal.pone.0099625).

[^2]: Martin M. Cutadapt removes adapter sequences from high-throughput sequencing reads. *EMBnet.journal*. 2011;17(1):10–12. doi: [10.14806/ej.17.1.200](https://doi.org/10.14806/ej.17.1.200).

[^3]: Ewels P, Magnusson M, Lundin S, Käller M. MultiQC: summarize analysis results for multiple tools and samples in a single report. *Bioinformatics*. 2016;32(19):3047–3048. doi: [10.1093/bioinformatics/btw354](https://doi.org/10.1093/bioinformatics/btw354).

[^4]: Krueger F. Trim Galore. Babraham Bioinformatics. Disponível em: [github.com/FelixKrueger/TrimGalore](https://github.com/FelixKrueger/TrimGalore).
