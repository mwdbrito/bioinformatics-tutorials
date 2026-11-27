---
title: "Por que tem um vírus na sua corrida?"
description: "O PhiX (φX174), o genoma de controle que entra em quase toda corrida Illumina: o que ele é, para que serve, por que bibliotecas pouco diversas precisam dele e quanto dele sobra num FASTQ real."
serie: "Qualidade antes de tudo"
parte: 4
de: 4
tags:
  - Postagem
  - MW Curiosidade
  - Illumina
  - Qualidade
  - Contaminação
---

# 🦠 Por que tem um vírus na sua corrida? O PhiX da Illumina

> **Quase toda corrida Illumina recebe uma pitada de DNA de um vírus que infecta bactérias. Ele está lá de propósito, e às vezes deixa rastro no seu FASTQ.**

!!! tip "Para quem tem pressa"
    O **PhiX** (φX174) é um bacteriófago com um genoma pequeno, de **5.386 bases**, e muito bem conhecido: foi o **primeiro genoma de DNA sequenciado por completo**, por Sanger e colegas, em 1977. A Illumina usa uma biblioteca feita dele como **controle**: como a resposta certa é conhecida, o aparelho mede a taxa de erro da corrida. Ele também **equilibra as quatro bases** quando a biblioteca é pouco diversa. O PhiX não tem índice de amostra e vai quase todo para o arquivo *Undetermined*, mas sobra um pouco: na amostra SRR1039508 achamos 5.380 leituras de PhiX em 22,9 milhões (0,023%).

Este é o **MW Curiosidade** que fecha o ciclo "Qualidade antes de tudo". Nos posts anteriores olhamos a [qualidade das leituras](qualidade-sequenciamento.md), lemos o [relatório do FastQC](fastqc-multiqc.md) e [limpamos uma amostra inteira](qc-trimming.md). Agora, um personagem que quase ninguém vê, mas que está em quase toda corrida.

<figure markdown>
![Capa do carrossel MW Curiosidade #002, em roxo e âmbar, com a pergunta "Por que tem um vírus na sua corrida?" e o número 215, de leituras de PhiX em 1 milhão](../assets/phix/slide-capa.jpg){ width="380" }
<figcaption>A capa do carrossel no Instagram.</figcaption>
</figure>

---

## Quem é o PhiX

O **φX174** (lê-se "fi-xis cento e setenta e quatro") é um **bacteriófago**: um vírus que infecta a bactéria *Escherichia coli*. Ele não infecta células humanas. A sequência de referência está no NCBI com o código **NC_001422.1**, e é dela que tiramos os números abaixo:

| Característica | Valor |
|---|---|
| Tamanho do genoma | 5.386 bases |
| Tipo | DNA circular, fita simples |
| Genes | 11 (A, A\*, B, C, D, E, F, G, H, J, K), vários sobrepostos |
| Conteúdo de GC | 44,8% |
| Composição | A 24,0% · C 21,5% · G 23,3% · T 31,3% |

O genoma humano tem cerca de 3 bilhões de bases: mais de 500 mil vezes o tamanho do PhiX.

### Um veterano da genômica

Em 1977, Frederick Sanger e colegas publicaram na *Nature* a sequência completa do φX174[^1]. Foi o **primeiro genoma de DNA lido do começo ao fim**. O trabalho também mostrou algo inesperado: genes **sobrepostos**, em que o mesmo trecho de DNA codifica partes de duas proteínas, lido em fases diferentes. Em 1980, Sanger recebeu seu segundo Nobel de Química, pelos métodos de sequenciamento de DNA.

Pequeno, barato de produzir e com a sequência conhecida letra por letra, o φX174 virou uma ferramenta de laboratório. Hoje a Illumina vende uma biblioteca pronta dele, o *PhiX Control*, para adicionar às corridas.

---

## Para que serve

### Um gabarito dentro da corrida

Como a sequência do PhiX é conhecida, o software do sequenciador alinha as leituras de PhiX contra a referência e calcula, durante a corrida:

- a **taxa de erro** por ciclo: quantas bases saíram diferentes da referência;
- a **porcentagem alinhada**: quantas leituras de PhiX batem com o genoma;
- o **phasing e o prephasing**: quanto as moléculas de cada cluster perdem a sincronia com os ciclos, a causa da queda de qualidade no fim da leitura que vimos no [MW Explica](qualidade-sequenciamento.md).

Se a sua biblioteca tem problemas, o PhiX ajuda a separar "a corrida foi ruim" de "a minha amostra é ruim".

### Socorro para bibliotecas monótonas

O sequenciamento Illumina lê uma base por ciclo, identificando cada uma pela **cor** do sinal. Nos primeiros ciclos, o aparelho também localiza os clusters e calibra as cores. Isso funciona bem quando, em cada ciclo, as quatro bases aparecem em proporções parecidas.

Em bibliotecas de **baixa diversidade**, como amplicons em que todos os fragmentos começam com o mesmo primer, quase todos os clusters mostram a **mesma base no mesmo ciclo**. A lâmina inteira acende na mesma cor, e o aparelho tem dificuldade para separar os pontos e calibrar. Misturar PhiX, que tem as quatro bases bem distribuídas, devolve a diversidade.

<figure markdown>
![Slide do carrossel comparando as bases lidas num mesmo ciclo: um amplicon com 96% de A e o genoma do PhiX com A, C, G e T entre 21% e 31%](../assets/phix/slide-diversidade.jpg){ width="380" }
<figcaption>No amplicon (ilustrativo), um ciclo é quase todo A. No PhiX, as quatro bases se equilibram.</figcaption>
</figure>

Numa corrida comum, o PhiX costuma entrar em uma fração pequena, perto de 1%. Em bibliotecas pouco diversas, a proporção recomendada é bem maior. O valor exato depende do equipamento e está nos guias da Illumina.

---

## E como ele some do seu FASTQ?

A biblioteca de PhiX **não tem índice**, o código de barras que identifica cada amostra numa corrida compartilhada. Na hora de separar as leituras por índice (o *demultiplexing*), as leituras de PhiX não batem com nenhuma amostra e vão para o arquivo **Undetermined**. Mas uma fração mínima escapa e acaba no FASTQ de alguma amostra.

### O teste

Testamos isso na amostra **SRR1039508**, a mesma dos posts anteriores: RNA-Seq de músculo liso de via aérea humana, sequenciado num Illumina HiSeq 2000. Baixamos a referência do PhiX do NCBI e alinhamos as leituras R1 com o **BWA**:

```bash
# referência do PhiX (NCBI)
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_001422.1&rettype=fasta" > phix.fa
bwa index phix.fa

# leituras que alinharam (sem contar secundárias, suplementares e não alinhadas)
bwa mem -t 6 phix.fa SRR1039508_1.fastq.gz | samtools view -c -F 0x904 -
```

No primeiro milhão de leituras, **219** alinharam. Para ter certeza de que eram PhiX mesmo, filtramos as que alinharam **inteiras** (63 de 63 bases), com qualidade de mapeamento alta (MAPQ ≥ 30) e **no máximo 2 diferenças**: sobraram **215**, ou 0,02%. Leituras humanas não alinham inteiras e quase sem erros num genoma de vírus de bactéria.

### Resposta do desafio

No carrossel perguntamos: na amostra **inteira**, quantas leituras eram de PhiX? Rodamos o mesmo filtro nas 22.935.521 leituras R1:

**5.380** leituras passaram no filtro estrito, ou **0,023%** do total: cerca de 1 em cada 4.300. Sem o filtro, 5.554 alinharam. A proporção ficou igual à do primeiro milhão.

Pouco, e sem efeito prático numa análise de expressão humana: essas leituras simplesmente não alinham no genoma humano. Mas não é zero.

---

## Quando o convidado fica

O problema aparece quando o PhiX não é filtrado e o objetivo é **montar um genoma**. Em 2015, pesquisadores do Joint Genome Institute (JGI) analisaram mais de **18 mil genomas** de micróbios num banco público e encontraram **mais de mil** com pedaços de PhiX montados dentro deles. Cerca de 10% desses genomas já tinham sido publicados, e 129 vinham do Projeto Microbioma Humano[^2].

Num genoma montado, um trecho de PhiX pode passar por parte do organismo e gerar erros em comparações entre genomas. A lição dos autores: filtrar contaminantes conhecidos, como o PhiX, faz parte do controle de qualidade, antes de depositar ou analisar os dados.

!!! info "Como filtrar"
    A forma mais simples é a do teste acima: alinhar as leituras contra o genoma do PhiX e ficar com as que **não** alinham. Ferramentas de limpeza como o BBDuk, do pacote BBTools, já trazem o PhiX como referência de contaminante.

---

## Cola para salvar

| PhiX em números | |
|---|---|
| Genoma | 5.386 bases, DNA circular de fita simples |
| Genes | 11 |
| GC | 44,8% |
| Sequenciado | 1977, por Sanger e colegas |
| Na corrida | uma fração pequena (~1%) numa corrida comum; mais em bibliotecas pouco diversas |
| Referência | NCBI NC_001422.1 |

Isso fecha o ciclo "Qualidade antes de tudo". O próximo começa com o **MW Explica** sobre o genoma de referência: GRCh38, Ensembl, GENCODE e RefSeq.

---

## Referências

[^1]: Sanger F, Air GM, Barrell BG, Brown NL, Coulson AR, Fiddes JC, et al. Nucleotide sequence of bacteriophage φX174 DNA. *Nature*. 1977;265(5596):687–695. doi: [10.1038/265687a0](https://doi.org/10.1038/265687a0).

[^2]: Mukherjee S, Huntemann M, Ivanova N, Kyrpides NC, Pati A. Large-scale contamination of microbial isolate genomes by Illumina PhiX control. *Standards in Genomic Sciences*. 2015;10:18. doi: [10.1186/1944-3277-10-18](https://doi.org/10.1186/1944-3277-10-18).
