---
title: "Por que a qualidade vira letra?"
description: "Por que a 4ª linha do FASTQ usa símbolos como J, ? e # em vez de números: a escala Phred, o deslocamento +33, a história do Phred+64 e a armadilha do @, com dados reais."
serie: "O que sai do sequenciador"
parte: 4
de: 4
tags:
  - Postagem
  - MW Curiosidade
  - FASTQ
  - Qualidade
---

# 🔤 Por que a qualidade vira letra? O Phred+33 explicado

> **A 4ª linha do FASTQ parece um código secreto: `HJJJJJJ####00?`. Na verdade, cada símbolo é um número, a nota de qualidade de uma base, escrito de um jeito que ocupa um único caractere.**

!!! tip "Para quem tem pressa"
    Cada base recebe uma nota **Q** na escala Phred: **Q = −10 × log₁₀(P)**, onde P é a chance de a base estar errada. **Q30** quer dizer 1 erro em 1.000. Para caber **um caractere por base**, a nota ganha **+33** e vira o código ASCII de um símbolo: Q41 + 33 = 74 = `J`. O 33 foi escolhido porque é o **primeiro caractere visível** da tabela ASCII. Arquivos antigos da Illumina (versões 1.3 a 1.7) usavam **+64**. E como `@` também é uma nota válida (Q31), contar leituras com `grep '^@'` pode dar errado: no nosso arquivo deu **1.000.788** para 1 milhão de leituras.

Este é o **MW Curiosidade**, o post leve que fecha cada ciclo. No [post anterior](fastq-real.md) abrimos um FASTQ real e vimos que a 4ª linha é cheia de `J`, `?` e `#`. Aqui vamos entender **por que** ela é escrita assim.

<figure markdown>
![Capa do carrossel MW Curiosidade #001, em roxo e âmbar, com a pergunta "Por que a qualidade vira letra?" e a linha de qualidade de uma leitura real](../assets/qualidade_phred/slide-capa.jpg){ width="380" }
<figcaption>A capa do carrossel no Instagram.</figcaption>
</figure>

---

## O problema: uma nota para cada base

O sequenciador não tem certeza absoluta de cada base que lê. Para cada posição, ele estima a chance de ter errado, e essa informação precisa viajar junto com a sequência. O FASTQ guarda isso na 4ª linha: **um valor de qualidade para cada base da linha 2, na mesma posição**.

Veja as 8 primeiras bases da primeira leitura do arquivo `SRR1039508_1.fastq.gz`:

| | |
|---|---|
| sequência | `CATTGCTG` |
| notas, como números | `39 41 41 41 41 41 41 40` (23 caracteres) |
| notas, como símbolos | `HJJJJJJI` (8 caracteres) |

Escritas como números, as notas precisam de espaços e ocupam quase o triplo de caracteres. Pior: as linhas 2 e 4 deixam de ter o mesmo tamanho, e fica difícil achar qual nota é de qual base. Com **um caractere por nota**, as duas linhas ficam alinhadas e o arquivo fica menor. Num arquivo com milhões de leituras, isso faz diferença.

---

## A nota: escala Phred

A nota vem da **escala Phred**, que recebeu o nome do programa *phred*, criado por Brent Ewing e Phil Green para ler os traços do sequenciamento Sanger e estimar a probabilidade de erro de cada base[^1]:

$$
Q = -10 \times \log_{10}(P)
$$

onde **P** é a probabilidade de a base estar errada. Por causa do logaritmo, **cada 10 pontos a mais significam 10 vezes menos erro**:

| Nota | Chance de erro | Acerto |
|---|---|---|
| Q10 | 1 em 10 | 90% |
| Q20 | 1 em 100 | 99% |
| Q30 | 1 em 1.000 | 99,9% |
| Q40 | 1 em 10.000 | 99,99% |

**Q30** é o corte mais usado para dizer que uma base é boa. No post anterior, 97,3% das bases das primeiras 100 mil leituras tinham Q30 ou mais.

---

## O truque: somar 33

Para virar um único caractere, a nota ganha **+33**, e o resultado é tratado como um **código ASCII**, a tabela que associa cada número de 0 a 127 a um caractere:

| Nota | + 33 | Código ASCII | Símbolo |
|---|---|---|---|
| Q41 | 41 + 33 | 74 | `J` |
| Q30 | 30 + 33 | 63 | `?` |
| Q20 | 20 + 33 | 53 | `5` |
| Q2 | 2 + 33 | 35 | `#` |

Para ler de volta, faz-se a conta inversa: **Q = código ASCII − 33**. Esse formato se chama **Phred+33** (ou "Sanger"), e é o padrão de hoje[^2].

No terminal, `printf` mostra o código de um símbolo:

```bash
printf '%d\n' "'J"
# 74   →   74 − 33 = Q41
```

### Por que logo 33?

Porque os códigos ASCII de **0 a 31 são caracteres de controle**: quebra de linha, tabulação, retorno de carro e outros comandos que não aparecem na tela. O **32 é o espaço**. Uma nota que caísse num deles poderia quebrar a linha no meio ou sumir na tela. O **33** (`!`) é o **primeiro caractere visível**, então ele vale Q0, e a escala segue até o `~` (código 126), que vale Q93.

<figure markdown>
![Slide do carrossel com a tabela ASCII dividida em comandos (0 a 31), espaço (32), símbolos visíveis (33 a 126) e DEL (127)](../assets/qualidade_phred/slide-por-que-33.jpg){ width="380" }
<figcaption>Só a faixa de 33 a 126 é usada para as notas.</figcaption>
</figure>

No nosso arquivo, nenhuma nota passa de **Q41**: contamos os símbolos de qualidade no primeiro milhão de leituras e o maior foi `J`, que sozinho representa 47% das bases.

---

## Nem sempre foi +33

A história tem um desvio que ainda confunde quem trabalha com dados antigos[^2]:

| Formato | Deslocamento | Nota 0 vira | Faixa típica |
|---|---|---|---|
| Sanger / Phred+33 | +33 | `!` | `!` a `J` |
| Illumina 1.3 a 1.7 | +64 | `@` | `@` a `h` |
| Illumina 1.8 em diante | +33 | `!` | `!` a `J` |

Entre as versões 1.3 e 1.7 do *pipeline* da Illumina, as notas eram escritas com **+64**. Por isso a qualidade desses arquivos é cheia de letras **minúsculas**, como `h` (Q40) e `g` (Q39). A partir da versão 1.8, a Illumina voltou ao +33.

!!! warning "Arquivo antigo?"
    Se a 4ª linha tem letras minúsculas e nenhum símbolo abaixo de `;` (código 59), é provável que esteja em **Phred+64**. Um arquivo +33 de boa qualidade, como o nosso, tem muitos símbolos entre `#` e `?`. O relatório do **FastQC** informa a codificação na linha *Encoding*. Programas que esperam +33 vão errar todas as notas de um arquivo +64, então vale conferir antes de analisar.

---

## A armadilha do @

O `@` abre o cabeçalho de cada leitura. Mas ele também é um símbolo de qualidade válido: código 64, ou seja, **Q31**. O `+`, que separa a sequência da qualidade, também vale nota (código 43, Q10). Por isso um programa não pode procurar só o `@` para achar onde cada leitura começa[^2].

Testamos isso no primeiro milhão de leituras do arquivo real:

```bash
$ grep -c '^@' sub1M.fq
1000788
$ awk 'NR % 4 == 0 && /^@/' sub1M.fq | wc -l
788
```

O `grep` contou **1.000.788** "leituras" num arquivo que tem exatamente 1.000.000. As 788 a mais são **linhas de qualidade que começam com `@`**, ou seja, leituras cuja primeira base teve nota Q31. A contagem certa é a do post anterior: **número de linhas ÷ 4**.

```bash
echo $(( $(wc -l < sub1M.fq) / 4 ))
# 1000000
```

---

## Decodificador de qualidade

Cole uma linha de qualidade (a 4ª linha de uma leitura) e veja a nota de cada símbolo. O decodificador também tenta adivinhar a codificação pelo menor símbolo encontrado.

<div class="mw-widget" id="phq">
<style>
#phq { border: 1px solid var(--md-default-fg-color--lightest); border-radius: 10px; padding: 18px; margin: 1.5rem 0; }
#phq input { width: 100%; box-sizing: border-box; padding: 10px 12px; border-radius: 8px; border: 1px solid var(--md-default-fg-color--lightest); background: var(--md-code-bg-color); color: var(--md-code-fg-color); font: .8rem var(--md-code-font-family); font-variant-ligatures: none; }
#phq .phq-btns { display: flex; flex-wrap: wrap; gap: 8px; margin: 10px 0 4px; }
#phq button { font: 600 .75rem var(--md-text-font-family); padding: 6px 14px; border-radius: 6px; border: 1px solid var(--md-primary-fg-color); background: transparent; color: var(--md-primary-fg-color); cursor: pointer; }
#phq .phq-enc { font-size: .8rem; margin: 8px 0; min-height: 1.2em; }
#phq .phq-cells { display: flex; flex-wrap: wrap; gap: 4px; }
#phq .phq-c { width: 34px; text-align: center; border-radius: 6px; padding: 3px 0; font-family: var(--md-code-font-family); color: #fff; }
#phq .phq-c b { display: block; font-size: .85rem; }
#phq .phq-c small { display: block; font-size: .6rem; opacity: .95; }
#phq .phq-leg { display: flex; gap: 14px; flex-wrap: wrap; font-size: .72rem; color: var(--md-default-fg-color--light); margin-top: 10px; }
#phq .phq-leg i { display: inline-block; width: 10px; height: 10px; border-radius: 2px; margin-right: 4px; vertical-align: -1px; }
</style>
<input id="phq-in" spellcheck="false" aria-label="Linha de qualidade" value="HJJJJJJJJJJJJJJ########00?GHIJJJJJJJIJJJJJJJJJJJJJJJJJHHHFFFFFD">
<div class="phq-btns">
  <button type="button" data-ex="HJJJJJJJJJJJJJJ########00?GHIJJJJJJJIJJJJJJJJJJJJJJJJJHHHFFFFFD">Exemplo real (+33)</button>
  <button type="button" data-ex="hhhhhgggfffeeeddcccBBBBB">Exemplo antigo (+64)</button>
  <button type="button" data-ex="5D&amp;F">Desafio do carrossel</button>
</div>
<div class="phq-enc" id="phq-enc" aria-live="polite"></div>
<div class="phq-cells" id="phq-cells"></div>
<div class="phq-leg"><span><i style="background:#2e9d5b"></i>Q30 ou mais</span><span><i style="background:#d9a514"></i>Q20 a Q29</span><span><i style="background:#d0463b"></i>abaixo de Q20</span></div>
<script>
(function(){
  var inp = document.getElementById("phq-in"), enc = document.getElementById("phq-enc"), out = document.getElementById("phq-cells");
  function cor(q){ return q >= 30 ? "#2e9d5b" : q >= 20 ? "#d9a514" : "#d0463b"; }
  function esc(c){ return c.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;"); }
  function run(){
    var s = inp.value.trim(); out.innerHTML = "";
    if (!s) { enc.textContent = ""; return; }
    var codes = [], bad = false;
    for (var i = 0; i < s.length; i++) { var c = s.charCodeAt(i); if (c < 33 || c > 126) bad = true; codes.push(c); }
    if (bad) { enc.textContent = "Há caracteres fora da faixa 33 a 126: isso não parece uma linha de qualidade."; return; }
    var min = Math.min.apply(null, codes), max = Math.max.apply(null, codes), off = 33, msg;
    if (min < 59) msg = "Codificação: Phred+33 (há símbolos abaixo de ';', impossíveis em +64).";
    else if (min >= 64 && max > 74) { off = 64; msg = "Codificação provável: Phred+64 (tudo a partir de '@' e letras acima de 'J'). Notas calculadas com −64."; }
    else msg = "Codificação ambígua: todos os símbolos servem para +33 e +64. Notas calculadas como Phred+33, o padrão atual.";
    var soma = 0;
    out.innerHTML = codes.map(function(c, k){
      var q = c - off; soma += q;
      return '<span class="phq-c" style="background:' + cor(q) + '" title="posição ' + (k + 1) + ': código ' + c + ' − ' + off + ' = Q' + q + '"><b>' + esc(s[k]) + '</b><small>' + q + '</small></span>';
    }).join("");
    enc.textContent = msg + " Nota média: Q" + (soma / codes.length).toFixed(1).replace(".", ",") + ".";
  }
  inp.addEventListener("input", run);
  document.querySelectorAll("#phq [data-ex]").forEach(function(b){ b.addEventListener("click", function(){ inp.value = b.getAttribute("data-ex"); run(); }); });
  run();
})();
</script>
</div>

??? question "Resposta do desafio do carrossel"
    `5` = 53 − 33 = **Q20** · `D` = 68 − 33 = **Q35** · `&` = 38 − 33 = **Q5** · `F` = 70 − 33 = **Q37**.

---

## Cola para salvar

| Símbolo | Código | Nota | Chance de erro |
|---|---|---|---|
| `!` | 33 | Q0 | 1 em 1 |
| `+` | 43 | Q10 | 1 em 10 |
| `5` | 53 | Q20 | 1 em 100 |
| `?` | 63 | Q30 | 1 em 1.000 |
| `I` | 73 | Q40 | 1 em 10.000 |
| `J` | 74 | Q41 | 1 em 12.589 |

**Regra única:** Q = código ASCII − 33.

Isso fecha o ciclo "O que sai do sequenciador". No próximo, **"Qualidade antes de tudo"**, a nota Phred é só o começo: o [MW Explica](qualidade-sequenciamento.md) mostra o que mais pode estragar uma leitura, como adaptadores, duplicatas e viés de GC.

---

## Referências

[^1]: Ewing B, Green P. Base-calling of automated sequencer traces using phred. II. Error probabilities. *Genome Research*. 1998;8(3):186–194. doi: [10.1101/gr.8.3.186](https://doi.org/10.1101/gr.8.3.186).

[^2]: Cock PJA, Fields CJ, Goto N, Heuer ML, Rice PM. The Sanger FASTQ file format for sequences with quality scores, and the Solexa/Illumina FASTQ variants. *Nucleic Acids Research*. 2010;38(6):1767–1771. doi: [10.1093/nar/gkp1137](https://doi.org/10.1093/nar/gkp1137).
