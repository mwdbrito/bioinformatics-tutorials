---
title: Glossário
description: Glossário de bioinformática em português — siglas e termos de sequenciamento, transcriptômica e biologia molecular usados nas postagens do MwInSilico.
---

# Glossário

Os termos técnicos que aparecem nas postagens, em ordem alfabética. Nos textos, as siglas sublinhadas mostram uma versão curta destas definições quando você passa o mouse (ou toca) sobre elas.

## A–C

Adaptador
:   Sequência artificial ligada às duas pontas de cada fragmento da biblioteca, que permite que ele se prenda à lâmina e seja lido. Quando o fragmento é mais curto que a leitura, o fim da leitura entra no adaptador, que precisa ser cortado (veja **Trimming**). Nos kits TruSeq da Illumina, começa com `AGATCGGAAGAGC`.

Alinhamento
:   Etapa em que cada leitura (*read*) é posicionada no genoma ou transcriptoma de referência, encontrando a região de onde ela provavelmente veio. Exemplos de ferramentas: STAR, HISAT2, BWA.

ASCII
:   Tabela que associa cada número de 0 a 127 a um caractere. No FASTQ, a nota Phred de cada base é somada a 33 e gravada como o caractere ASCII correspondente: Q41 + 33 = 74 = `J`.

Biblioteca (de sequenciamento)
:   O conjunto de fragmentos de DNA (ou cDNA) preparados para entrar no sequenciador: fragmentados no tamanho certo e ligados a adaptadores que o equipamento reconhece.

Bulk
:   Medida feita sobre uma amostra inteira, com milhares a milhões de células misturadas. O resultado é a média da expressão dessas células.

cDNA
:   DNA complementar. É a cópia em DNA de uma molécula de RNA, sintetizada pela transcriptase reversa. Quase todo protocolo de RNA-Seq converte o RNA em cDNA antes de sequenciar.

Cluster
:   Cada ponto da lâmina Illumina: milhares de cópias de um mesmo fragmento, amplificadas no lugar, que são lidas juntas a cada ciclo.

Cobertura
:   Quantas leituras, em média, cobrem cada posição do genoma ou de um transcrito. Uma cobertura de 30× significa que cada base foi lida, em média, 30 vezes.

Código de barras (*barcode*)
:   Sequência curta adicionada às moléculas para identificar de qual amostra, ou de qual célula (no scRNA-seq), cada leitura veio.

CRISPR
:   Sistema de edição de genomas guiado por RNA, derivado de um mecanismo de defesa de bactérias contra vírus.

## D–L

DESeq2
:   Pacote R/Bioconductor de análise de expressão diferencial. Modela as contagens com uma distribuição binomial negativa e normaliza as amostras pela mediana das razões.

Dímero de adaptador
:   Molécula formada por dois adaptadores ligados sem nenhum fragmento de cDNA no meio. Gera leituras que são só adaptador.

Dogma Central
:   Princípio formulado por Francis Crick (1958, revisado em 1970) que descreve as transferências possíveis de informação sequencial entre DNA, RNA e proteínas.

Duplicata
:   Leituras idênticas, que começam no mesmo ponto. Podem ser cópias da PCR (artefato) ou moléculas diferentes de um gene muito expresso (biologia). Em RNA-Seq sem UMIs, não se removem.

ENA
:   *European Nucleotide Archive*. Arquivo público europeu de sequências, mantido pelo EMBL-EBI. Troca dados com o SRA (EUA) e o DDBJ (Japão), por isso uma corrida com código `SRR` também pode ser baixada do ENA, já em FASTQ comprimido.

Expressão diferencial
:   Análise estatística que identifica genes cuja expressão muda de forma significativa entre condições (por exemplo, tumor vs. tecido normal).

FASTQ
:   Formato de texto que guarda as leituras de sequenciamento. Cada leitura ocupa quatro linhas: identificador, sequência, separador e a qualidade (escore Phred) de cada base.

FastQC
:   Programa que gera um relatório de qualidade de um arquivo FASTQ, com 11 módulos marcados como *PASS*, *WARN* ou *FAIL*.

FISH
:   *Fluorescence In Situ Hybridization*. Sondas fluorescentes que se ligam a sequências específicas de RNA ou DNA, permitindo vê-las ao microscópio dentro da célula ou do tecido. É a base de métodos espaciais como MERFISH e seqFISH.

GENCODE
:   Projeto que mantém a anotação de referência de genes e transcritos humanos e de camundongo.

Hexâmeros aleatórios
:   *Primers* de 6 bases com sequência aleatória, usados para transformar RNA em cDNA em muitos protocolos de RNA-Seq. Como algumas combinações se ligam melhor que outras, as primeiras ~10 bases das leituras ficam com composição desigual.

Índice (*index*)
:   Código de barras de cada amostra numa corrida compartilhada. Depois da corrida, as leituras são separadas por índice (*demultiplexing*); as que não batem com nenhuma amostra vão para o arquivo *Undetermined*.

Leitura (*read*)
:   Cada sequência produzida pelo sequenciador a partir de um fragmento da biblioteca. As leituras curtas (Illumina) têm de 50 a 300 bases; as longas (PacBio, Nanopore) podem ter dezenas de milhares.

lncRNA
:   RNA longo não codificante, com mais de 200 nucleotídeos. Não é traduzido em proteína, mas pode regular a expressão de outros genes.

## M–R

Matriz de contagens
:   Tabela com uma linha por gene e uma coluna por amostra (ou por célula, no scRNA-seq), em que cada valor é o número de leituras atribuídas àquele gene. É a entrada da análise estatística.

miRNA
:   microRNA. RNA pequeno, de cerca de 22 nucleotídeos, que se liga a mRNAs-alvo e reduz sua tradução ou estabilidade.

mRNA
:   RNA mensageiro. Leva a informação de um gene codificante até o ribossomo, onde é traduzido em proteína. Em eucariotos, o mRNA maduro tem uma cauda poli-A.

MultiQC
:   Programa que procura relatórios de várias ferramentas (FastQC, Trim Galore, STAR, Salmon e outras) e junta todas as amostras num único relatório.

NGS
:   *Next-Generation Sequencing*. Tecnologias de sequenciamento massivamente paralelo, que leem milhões de fragmentos ao mesmo tempo. A Illumina é o exemplo mais comum.

PCA
:   Análise de Componentes Principais. Reduz dados com milhares de variáveis (genes) a poucos eixos que concentram a maior parte da variação. É muito usada para ver como as amostras se agrupam.

PCR
:   Reação em Cadeia da Polimerase. Amplifica exponencialmente um trecho específico de DNA e é usada no preparo de quase todas as bibliotecas de sequenciamento.

Phasing
:   Perda de sincronia entre as cópias de um cluster: a cada ciclo, uma fração fica atrasada (*phasing*) ou adiantada (*prephasing*). O sinal se mistura e a qualidade cai no fim da leitura.

Phred (escore de qualidade)
:   Nota de confiança de cada base lida, Q = −10 × log₁₀(P), em que P é a chance de a base estar errada. Q30 significa 1 erro em 1.000. No FASTQ, cada nota é gravada como um símbolo (codificação Phred+33).

PhiX
:   Genoma do bacteriófago φX174 (5.386 bases), usado como controle nas corridas Illumina: serve de gabarito para medir a taxa de erro e equilibra as bases em bibliotecas pouco diversas.

Poli-A (seleção por)
:   Estratégia de preparo de biblioteca que captura apenas RNAs com cauda poli-A, principalmente mRNAs maduros.

Pseudo-alinhamento
:   Estratégia (usada por Salmon e kallisto) que estima de qual transcrito cada leitura veio sem calcular a posição exata, base a base. É muito mais rápida que o alinhamento completo.

Read
:   Veja **Leitura**.

rRNA
:   RNA ribossômico. Faz parte da estrutura dos ribossomos e corresponde a cerca de 80% do RNA total de uma célula. Por isso costuma ser removido (depleção) antes do RNA-Seq.

RNA-Seq
:   Sequenciamento do RNA (convertido em cDNA) de uma amostra para medir quais genes estão sendo expressos e em que quantidade.

## S–Z

scRNA-seq
:   *Single-cell RNA sequencing*. RNA-Seq feito célula por célula, que gera uma matriz célula × gene e revela subpopulações e estados celulares.

SMRT
:   *Single Molecule, Real-Time*. Tecnologia da PacBio que observa, em tempo real, uma polimerase incorporando nucleotídeos em uma única molécula de DNA. O modo HiFi produz leituras longas e muito precisas.

Splicing
:   Remoção dos íntrons e união dos éxons de um pré-mRNA. Por causa dele, uma leitura de RNA-Seq pode cobrir dois éxons distantes no genoma, e por isso são necessários alinhadores "cientes de splicing", como o STAR.

STAR
:   *Spliced Transcripts Alignment to a Reference*. Alinhador de RNA-Seq rápido e ciente de splicing.

Transcriptoma
:   Conjunto de todos os RNAs presentes em uma célula, tecido ou amostra em um dado momento.

Transcriptômica espacial
:   Métodos que medem a expressão gênica preservando a posição de cada medida no tecido, por imagem (como MERFISH) ou por sequenciamento em grade (como o Visium).

Trim Galore
:   Programa que corta adaptadores e pontas de baixa qualidade das leituras, usando o Cutadapt, e descarta as que ficam curtas demais.

Trimming
:   Limpeza das leituras antes da análise: corte de adaptadores e de bases de baixa qualidade, e descarte de leituras curtas demais.

UMI
:   *Unique Molecular Identifier*. Código de barras aleatório adicionado a cada molécula antes da amplificação. Permite contar as moléculas originais e descartar as cópias geradas por PCR.

WSL
:   *Windows Subsystem for Linux*. Recurso do Windows que roda um Linux, como o Ubuntu, sem precisar de outro computador. É o caminho mais simples para usar o terminal Linux no Windows.
