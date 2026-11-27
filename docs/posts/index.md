---
title: Postagens
description: Todas as postagens do MwInSilico, organizadas em séries — textos completos, com figuras e referências, das publicações do Instagram @MWInSilico.
---

# Postagens

Aqui fica a **versão completa** do que publico no Instagram [@MWInSilico](https://www.instagram.com/mwinsilico/): o carrossel resume a ideia, e o texto daqui aprofunda, com figuras, widgets interativos e referências. Os textos estão organizados em **séries** que funcionam melhor quando lidas em ordem, mas cada um também se sustenta sozinho.

!!! tip "Dica de leitura"
    Siglas sublinhadas (como NGS ou UMI) mostram a definição quando você passa o mouse sobre elas. A lista completa está no [Glossário](../glossario.md).

## :material-dna: Série 1 — Fundamentos

Os conceitos que sustentam qualquer análise em bioinformática: como a informação genética flui na célula e como aprendemos a lê-la.

<div class="mw-card-grid" markdown>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 1 de 2</div>
<div class="mw-card-title">O Dogma Central da Biologia evoluiu — e a Bioinformática ajuda a acompanhá-lo</div>
<div class="mw-card-body">DNA → RNA → proteína, as "transferências especiais", os RNAs que nunca viram proteína e as camadas ômicas.</div>
[Ler :octicons-arrow-right-24:](dogma-central.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 2 de 2</div>
<div class="mw-card-title">Sequenciamento de DNA: da descoberta às tecnologias modernas</div>
<div class="mw-card-body">Sanger, NGS e terceira geração (PacBio e Nanopore): leituras curtas e longas, e a queda do custo do genoma.</div>
[Ler :octicons-arrow-right-24:](sequenciamento-de-dna.md){ .mw-card-link }
</div>

</div>

## :material-chart-scatter-plot: Série 2 — Como medimos o transcriptoma

Três tecnologias para medir a expressão gênica. Cada uma resolve uma limitação da anterior: a média do bulk, a perda de resolução celular e, por fim, a perda da posição no tecido.

<div class="mw-card-grid" markdown>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 1 de 3</div>
<div class="mw-card-title">RNA-Seq (Bulk): a Fotografia Média do Transcriptoma</div>
<div class="mw-card-body">Preparo de biblioteca, sequenciamento por síntese, alinhamento e matriz de contagens.</div>
[Ler :octicons-arrow-right-24:](rna-seq-bulk.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 2 de 3</div>
<div class="mw-card-title">Transcriptômica de Célula Única (scRNA-seq)</div>
<div class="mw-card-body">Isolamento de células, códigos de barras e UMIs, dados esparsos e a heterogeneidade celular.</div>
[Ler :octicons-arrow-right-24:](rna-seq-celula-unica.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 3 de 3</div>
<div class="mw-card-title">Transcriptômica Espacial</div>
<div class="mw-card-body">Métodos por imagem e por sequenciamento: como medir a expressão sem perder a posição de cada célula.</div>
[Ler :octicons-arrow-right-24:](transcriptomica-espacial.md){ .mw-card-link }
</div>

</div>

## :material-file-document-multiple-outline: Série 3 — O que sai do sequenciador

Os arquivos que aparecem em toda análise: o que cada formato guarda, como ler cada um e em que etapa do pipeline ele entra.

<div class="mw-card-grid" markdown>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 1 de 4</div>
<div class="mw-card-title">Os arquivos do RNA-Seq: FASTQ, FASTA, GTF, BAM e a matriz de contagens</div>
<div class="mw-card-body">O caminho do dado bruto até a tabela genes × amostras, um formato de cada vez.</div>
[Ler :octicons-arrow-right-24:](arquivos-rna-seq.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 2 de 4</div>
<div class="mw-card-title">Terminal Linux para biólogos: abrir, contar e buscar nos seus dados</div>
<div class="mw-card-body">ls, head, zcat, wc e grep aplicados a arquivos de sequenciamento, com um terminal interativo para treinar.</div>
[Ler :octicons-arrow-right-24:](terminal-linux.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 3 de 4</div>
<div class="mw-card-title">Abrindo um FASTQ real: contar leituras e ler a qualidade</div>
<div class="mw-card-body">Uma amostra pública de RNA-Seq, do download no ENA à qualidade base a base, com um analisador para colar as suas leituras.</div>
[Ler :octicons-arrow-right-24:](fastq-real.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 4 de 4</div>
<div class="mw-card-title">Por que a qualidade vira letra? O Phred+33 explicado</div>
<div class="mw-card-body">A escala Phred, o deslocamento +33, o antigo Phred+64 e a armadilha do @, com um decodificador de qualidade.</div>
[Ler :octicons-arrow-right-24:](qualidade-phred.md){ .mw-card-link }
</div>

</div>

## :material-check-decagram-outline: Série 4 — Qualidade antes de tudo

Antes de alinhar qualquer leitura, é preciso saber se o dado presta: o que pode dar errado no sequenciamento, como o FastQC mostra isso e como limpar as leituras.

<div class="mw-card-grid" markdown>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 1 de 4</div>
<div class="mw-card-title">O que estraga uma leitura: qualidade, adaptadores, duplicatas e viés de GC</div>
<div class="mw-card-body">Os problemas mais comuns de um dado de sequenciamento, de onde eles vêm e quais são normais em RNA-Seq.</div>
[Ler :octicons-arrow-right-24:](qualidade-sequenciamento.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 2 de 4</div>
<div class="mw-card-title">FastQC e MultiQC: como ler cada gráfico</div>
<div class="mw-card-body">Os módulos do relatório, um por um, num FASTQ real, e quais alertas são esperados em RNA-Seq.</div>
[Ler :octicons-arrow-right-24:](fastqc-multiqc.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 3 de 4</div>
<div class="mw-card-title">QC e trimming em 3 comandos: FastQC, Trim Galore e MultiQC</div>
<div class="mw-card-body">Uma amostra pareada inteira, do relatório bruto às leituras limpas, com os números de antes e depois.</div>
[Ler :octicons-arrow-right-24:](qc-trimming.md){ .mw-card-link }
</div>

<div class="mw-card" markdown>
<div class="mw-card-kicker">Parte 4 de 4</div>
<div class="mw-card-title">Por que tem um vírus na sua corrida? O PhiX da Illumina</div>
<div class="mw-card-body">O genoma de controle que entra em quase toda corrida, por que ele está lá e quanto dele sobra num FASTQ real.</div>
[Ler :octicons-arrow-right-24:](phix.md){ .mw-card-link }
</div>

</div>

---

Procurando um tema específico? Veja todas as postagens [organizadas por tags](../tags.md).
