# Plano — Posições, leitura e baixo nos diagramas de acorde

> **Como retomar:** abra o Claude Code nesta pasta e peça *"vamos executar o PLANO-posicoes-acorde.md"*
> (ou *"vamos pro Incremento 1 das posições"*).
>
> **Status: ✅ CONCLUÍDO (v0.67.2→v0.70.0)** _(planejado com o app na v0.67.1, 2026-12-05)._ O desenho passou por validação
> adversarial com 3 revisores (teoria e pegadas · interface e navegação · regressão), que rodaram
> protótipos no app e o repertório real. Foram **26 achados, 5 bloqueantes**; todos já entram
> corrigidos neste texto (ver "O que a validação mudou").
> **Pré-requisito — v0.67.2 ✅:** o toque que fechava o diagrama no celular (bug desde a v0.25.0,
> confirmado no aparelho pelo dono) foi corrigido, com regressão por toque real (524 verificações).
> **Inc. 1 — v0.68.0 ✅:** leitura da cifra pela tabela, 504 formas móveis + curadas do repertório,
> `OPEN` por assinatura e detecção de tom protegida. Sem diagrama: 566 → **0** ocorrências; 53
> pegadas do repertório mudaram, todas revisadas; tom: 2 músicas mudam, ambas para melhor (538
> verificações, 14 novas). Lições no fim do Incremento 1.
> **Inc. 2 — v0.69.0 ✅:** `chordPositions` (principal → curadas alternativas → simplificada de 4 cordas
> → outras pestanas → leitura alternativa), popover com setas/deslize/teclado, folha "Todas as
> posições" e memória com as 6 regras do 2.4 (574 verificações, 34 novas, todas com toque real).
> Lições no fim do Incremento 2.
> **Inc. 3 — v0.70.0 ✅:** 19 formas com barra cadastradas + `formasComBaixo` (busca local em volta das
> posições). Os **47 acordes com barra do repertório (692 ocorrências) tocam o baixo**, em todas as
> posições; o aviso "sem o baixo" fica para casos raros (`C7M/Bb`). 42 pegadas da foto do repertório
> mudaram de propósito (581 verificações, 7 novas). Lições no fim do Incremento 3.
>
> **Decisões do dono (2026-12-05):**
> 1. Trocar de posição **dentro do popover** e **também** abrir todas numa **folha**.
> 2. Lembrar a posição escolhida deve ser **configurável** e também **decidida na hora**. O desenho
>    segue a pesquisa de usabilidade abaixo.
> 3. Nona e sétima são lidas **como a teoria musical lê**. Onde havia dúvida, foi feita pesquisa.
> 4. O **baixo** do acorde com barra (`E/G#`) **entra agora**.

---

## O pedido
O diagrama mostra **uma** pegada por acorde. O violonista do ministério quer ver outras: a versão sem
pestana do F, a do Bm que cabe na mão, a que fica perto da anterior no braço. Para quem não reconhece
o desenho de primeira, cada pegada também precisa dizer em palavras o que é.

## O que o repertório da equipe mostra (medido em 2026-12-05)
Medido no `louvai.json` vivo, com o próprio motor do app: **70 músicas, 6.014 acordes, 126 distintos**.

| O que acontece hoje | Ocorrências | Exemplos |
|---|---|---|
| Acorde com **pestana**: é onde a 2ª posição ajuda | **1.705 (28%)** | F ×262 · F#m ×186 · Bm ×176 · Bb ×112 · F7M ×90 |
| **Sem diagrama** nenhum | **566 (9,4%)** | C9 ×115 · D9 ×92 · A9 ×79 · F9 ×65 · Bb9 ×41 · G9 ×34 |
| Diagrama de **outro acorde** (`4` lido como maior) | ~194 | G4 ×86 · B4 ×36 · D4 ×23 · C4 ×18 · A4 ×18 |
| Diagrama de **outro acorde** (`2` lido como maior) | ~51 | A2 ×33 · G2 ×18 |
| Acorde com **barra**: a forma não toca o baixo | 692 no total; 4 curadas certas | E/G# ×65 · A/C# ×52 · F/A ×27 · B/D# ×15 |

**Conclusão:** "mais posições" resolve a primeira linha. As outras quatro são **leitura errada ou
faltando**, e precisam ser corrigidas antes, porque o motor de posições depende de ler o acorde certo.

> **Cuidado com o gabarito:** o campo `key` das músicas **não** é o tom da cifra escrita. O Santo
> Espírito está com `key` E, capo 2 e cifra escrita em D. O Galileu tem duas cópias, com `key` G e
> `key` C, e os mesmos acordes em C. Qualquer conferência de tom usa o **tom da cifra escrita**.

## O que o motor faz hoje (e por que não basta)
- `fingering(nome)` usa a forma aberta curada (`OPEN`), se houver. Senão chama `placeTemplate`, que
  calcula a pestana **forma de Mi** **e** a **forma de Lá** e descarta a mais alta.
- O `OPEN` é buscado pela **grafia literal**: com o `4` lido como sus4, `D4` cairia na pestana
  `x57785`, embora `Dsus4 xx0233` já esteja curado. O mesmo vale para `C9`/`Cadd9`, `A2`/`Asus2` e
  `Bb`/`A#`.
- As posições extras que o motor já calcula são **altas no braço** (F na 1ª ou na **8ª** casa). Elas
  não servem ao violonista da igreja: o que falta é a versão **simplificada** e as formas abertas comuns.

## Princípios que o desenho respeita
- **Regra nº3 intacta:** o `parseChord` continua sendo a única definição de acorde **válido**. Este
  plano não aceita símbolo novo. O que muda é o **significado**, e ele mora num lugar só.
- **Ambiguidade sem escolha silenciosa, e sem desafinar.** Onde a notação não tem consenso, a leitura
  principal vem da prática brasileira e do repertório. A outra leitura vira **posição extra rotulada**
  só se combinar com o contexto: "Com terça" no `2` e "Tríade" no `°`. Uma alternativa que acrescenta
  nota fora do tom (como "com sétima" no `C9`) **não** entra.
- **"Sem diagrama" honesto** continua valendo para o que o motor não monta com segurança. Acorde com
  barra que não dá para tocar com o baixo **diz isso**.
- **Domingo de manhã:** acorde com uma posição só abre o popover **como hoje**. Setas e folha só
  aparecem quando há o que mostrar.
- **Validação por notas + gesto real por TOQUE:** toda pegada é conferida pelas notas que soa, e toda
  interface é testada com toque de verdade (CDP `touchStart`/`touchEnd`), não só com clique de mouse,
  medindo a geometria (lição da v0.55.0).

---

## Leitura da cifra — a pesquisa e a tabela

### Nona
- **Convenção internacional:** `C9` = dominante com nona, ou seja, **com** sétima menor
  ([Wikipedia — Ninth chord](https://www.Wikipedia.org/wiki/6/9_chord)).
- **Prática brasileira:** *"Nas cifras brasileiras, quase sempre `C9` e `Cadd9` indicam Dó maior com a
  nona acrescentada, sem a sétima"* ([Mundo do Violão](https://www.mundodoviolao.com.br/cifras/como-ler-cifras/)).
  Há quem discorde ([Quero Aprender Agora](https://queroaprenderagora.com.br/acorde-c9-violao/);
  [fórum do Cifra Club](https://forum.cifraclub.com.br/forum/3/121074/)). Há também quem lembre que
  *"nem todos fazem essa distinção"* ([Descomplicando a Música](https://www.descomplicandoamusica.com/como-montar-acordes-escrever-cifras/)).
- **Extensões entre parênteses:** o material da USP escreve as extensões depois da estrutura do acorde,
  como `C7M(9)` e `Gm7(9)` ([USP](https://edisciplinas.usp.br/mod/resource/view.php?id=4678925)).
- **O repertório decide:** **25 músicas** usam `X9` e só **2** usam `7(9)`, ou seja, a equipe **escreve
  a sétima quando a quer**. Pelo tom detectado, só 90 dos 492 `X9` estão no V. Lida com sétima, a nona
  poria uma nota fora da escala na maior parte dos casos (o C9 em Sol ganharia um Si bemol, que bate
  com o Si da escala).
- **Regra adotada:** **extensão sem sétima escrita = adicionada.** Sem alternativa "com sétima", porque
  ela acrescentaria nota fora do tom.

> **Correção de argumento (validação):** a 1ª versão deste plano contava os graus pelo `song.key`, que
> erra nas músicas com capo. Também dizia que "dominante no IV/bVII não tem função", o que é falso em
> teoria (o IV7 do gospel e o bVII7 têm função). O argumento que vale é o 25×2 acima.

### Sétima e o "+"
- `7` = sétima **menor** (dominante) em todas as fontes. `7M`/`maj7`/`M7` = sétima **maior**.
- **`7+`:** a USP registra que o "+" **eleva o grau a que se refere**: `Xm(7+)` é sétima maior e
  `X7(5+)` é quinta aumentada ([USP](https://edisciplinas.usp.br/mod/resource/view.php?id=4678925)).
  Logo, `7+` = **sétima maior**. No repertório, `Bb7+` é o **IV em Fá** (`F Dm Bb7+ F`).
- `+` sozinho (`C+`) e `5+`/`(#5)` continuam significando **quinta aumentada**.

### `2` e `°` — sem consenso
- **`A2`:** uma fonte lê como `sus2` (sem terça) e outra como `add9` (com terça)
  ([Songtive](https://www.songtive.com/ro/chords/guitar/a/A2)). Principal: **`sus2`**, a forma mais
  tocada (`x02200`). Alternativa: **"Com terça (add9)"**.
- **`°`:** a grafia varia (`X7º`, `X7dim`, `Xº` na USP), e o material de estudo registra que *"a tríade
  diminuta é pouco utilizada, pois usa-se a tétrade"* ([Scribd — Acordes](https://pt.scribd.com/document/870870616/Acordes)).
  Principal: **tétrade** (`dim7`). Alternativa: **"Tríade"**, só para `°` e `dim` sem o 7.
  Não há nenhuma ocorrência no repertório.

> As citações vieram de resultados de busca, não de leitura integral. São fontes informais (blogs,
> fóruns, apostilas). Por isso o **repertório real** tem peso de desempate.

### A tabela (significado de cada símbolo)
| Escrito | Leitura | Intervalos | Hoje o app lê | Certeza |
|---|---|---|---|---|
| `C9` `C(9)` `Cadd9` | nona adicionada, sem 7ª | 0·2·4·7 | com 7ª ❌ | alta |
| `Cm9` `Cm(9)` | menor + nona adicionada | 0·2·3·7 | m7(9) ❌ | média |
| `C7(9)` | dominante com nona | 0·2·4·7·10 | igual | alta |
| `C7M(9)` `Cmaj9` | 7ª maior + nona | 0·2·4·7·11 | igual | alta |
| `Cm7(9)` | menor, 7ª e nona | 0·2·3·7·10 | igual | alta |
| `C7` | dominante | 0·4·7·10 | igual | alta |
| `C7M` `Cmaj7` `CM7` **`C7+`** | sétima maior | 0·4·7·11 | `7+` = 7(#5) ❌ | alta |
| `Cm7M` `Cm(7M)` **`Cm(7+)`** | menor com 7ª maior | 0·3·7·11 | `m(7+)` = 0·3·8·10 ❌ | alta |
| `C+` `Caug` `C5+` | aumentado | 0·4·8 | igual | alta |
| `C7(#5)` `C7(5+)` | dominante, 5ª aum. | 0·4·8·10 | igual | alta |
| **`C4`** `Csus4` | quarta suspensa | 0·5·7 | **maior** ❌ | alta |
| **`C7(4)`** `C7sus4` | 7ª + 4ª suspensa | 0·5·7·10 | dominante comum ❌ | alta |
| **`C2`** `Csus2` | segunda suspensa | 0·2·7 | **maior** ❌ | média *(alt.: com terça)* |
| **`C5`** | quinta (sem terça) | 0·7 | **maior** ❌ | alta |
| **`C5(7M)`** | quinta + 7ª maior, sem terça | 0·7·11 | maior com 7M (pestana `354433`) | média |
| `C6` | sexta | 0·4·7·9 | igual | alta |
| **`C6(9)`** `C6/9` | sexta e nona | 0·2·4·7·9 | **com 7ª** ❌ | alta |
| `Cm6` | menor com sexta | 0·3·7·9 | igual | alta |
| **`C7(b9)`** | dominante, 9ª menor | 0·1·4·7·10 | 9ª maior ❌ | alta |
| **`C7(#9)`** | dominante, 9ª aum. | 0·3·4·7·10 | 9ª maior ❌ | alta |
| **`C°`** `Cdim` `C°7` **`C7º`** **`C7dim`** | diminuto (tétrade) | 0·3·6·9 | `°`: tríade; `7º`/`7dim`: meio-diminuto ❌ | média *(alt.: tríade em `°`/`dim`)* |
| `Cm7(b5)` `Cø` | meio-diminuto | 0·3·6·10 | igual | alta |
| `Cm7(11)` | menor, 7ª e 11ª | 0·3·5·7·10 | igual (sem diagrama) | alta |
| `C7(11)` | tocado como 7(4) | 0·5·7·10 | 0·4·5·7·10, sem diagrama | média |
| `C11` `Cm11` (sem 7ª escrita) | 11ª adicionada | 0·4·5·7 / 0·3·5·7 | com 7ª | média |

- **`C7(11)` = 7(4):** a 11ª justa sobre a terça maior é nota evitada; a terça sai. O repertório
  confirma: `A7(11)` resolve em `A7`, como o `C7(4)` em `C7`.
- **`11` sem 7ª:** segue a mesma regra da nona. `G11/B x20013` no baixo descendente C–B–A, e
  `Bm11 x24430` como tônica.
- **Fora da tabela:** `C7/9`, `C7/4`, `C4/7`, `C7M/9` e `Cm7/9` são **inválidos** no `parseChord` hoje,
  e nenhum aparece no repertório. Aceitá-los exigiria mexer no `QUAL_RX` (regra nº3). Ficam fora.

---

# Pré-requisito — o toque que fecha o próprio diagrama (v0.67.2) ✅

**Achado da validação, existe desde a v0.25.0.** No emulador de toque, o `pointerup` abre o popover e
mostra o `#chorddiagbg`. O `click` sintetizado do **mesmo** toque cai nesse fundo, que fecha o popover
na hora (log: `pointerdown:chord · pointerup:chord · click:chorddiagbg`). A suíte não pega porque abre
o acorde com `.click()` de mouse. **Confirmado pelo dono no aparelho (2026-12-05):** *"no computador o
desenho do acorde aparece ao clicar na cifra e fica na tela; no celular, o desenho do acorde não
aparece".* Sai como correção própria antes do Inc. 1:
- O fundo e os controles do popover só agem se o `pointerdown` aconteceu **neles, depois da abertura**
  (flag zerada no `showChordDiagram`). No protótipo, o popover ficou aberto, e um toque real no fundo
  continuou fechando.
- **Regressão:** toque por CDP no acorde → o popover continua aberto 400 ms depois.

---

# Incremento 1 — ler a cifra certo e desenhar o que falta (v0.68.0) ✅

## 1.1 `chordReadings` e `chordIntervals`
- `chordReadings(suffix)` devolve `[{iv, rotulo}]`: a leitura principal primeiro e, nos símbolos
  ambíguos (`2`, `°`, `dim`), a alternativa rotulada.
- `chordIntervals(suffix)` continua devolvendo **um array**: `chordReadings(suffix)[0].iv`. O contrato
  atual fica intacto, porque `qualityFamily` usa `.join`, `triadOf`/`isDomChord` usam `.includes` e os
  testes usam os dois.
- A tabela é implementada por **tokens** dentro dessa função, sem regex de acorde nova (regra nº3).
  Ela segue **generosa**: o que não casar cai na tríade.

## 1.2 Detecção de tom: proteger o que já funciona
`triadOf`/`isDomChord` reaproveitam `chordIntervals`. Simulando a tabela nas 70 músicas, **4 pioram**
(Jesus Em Tua Presença, A Ele a Glória e as duas cópias do Galileu). O motivo: os 261 acordes `4`/`2`/
`5(7M)` viram "sus", que funciona como **coringa** e ganha bônus de tônica. Hoje o repertório não tem
nenhum sus escrito. Correções medidas:
- **Suspensão escrita à brasileira** (`4`, `7(4)`, `2`, `5`, `5(7M)`) conta como **maior** para efeito
  de função. O `sus` escrito continua coringa, como hoje. Implementação: sem terça nos intervalos e
  sem `sus` no sufixo → `"maj"`.
- **`triadOf` testa a terça maior antes da menor.** Senão `7(#9)` (0·3·4·7·10) vira menor:
  `E7(#9) A7 E7(#9) B7` seria detectado como Em.
- **Resultado medido:** sobram 2 mudanças, nenhuma piora. O alarme falso do Santo Espírito some, e no
  Ruja o Leão o 1º colocado vira Dm, que é o correto. O palpite do `parseImport` só muda no Santo
  Espírito, de G para D, que é o tom escrito.
- **A suíte atual não pega nada disso.** Com o protótipo, todos os testes de tom continuam verdes. Por
  isso entram **progressões reais como teste permanente**:
  - G4 terminando em F7M no tom de Dó;
  - A2 no fim, no tom de Mi;
  - `E7(#9)` blues em Mi.
- **Teste que muda de propósito:** `smoke.mjs:818` espera `dim === "0,3,6"`, e passa a esperar a tétrade.

## 1.3 `OPEN` indexado pela assinatura
A chave passa a ser a classe de altura da raiz + os intervalos + o baixo. Assim:
- `D4` encontra o `Dsus4 xx0233` já curado;
- `C9` encontra o `Cadd9 x32030`;
- `A2` encontra o `Asus2`;
- `Bb` e `A#` dividem a mesma forma.

## 1.4 Regra de tocabilidade — **filtro**, não gerador
A 1ª versão recusava formas-padrão (`C7(9) x32333`, `C6 x35555`) e aprovava a que o plano quer trocar
(`F7M 132211`). Regra corrigida:
- **Vão:** `casa máxima − casa mínima ≤ 3` entre as notas presas (cordas soltas não contam).
- **Pestana:** trecho **contínuo** de cordas na mesma casa, em **qualquer** casa, sem corda solta,
  muda ou de casa menor no meio. No máximo 2 pestanas.
- **Dedos:** notas presas fora de pestana + pestanas ≤ 4.
- **Sem corda muda entre cordas tocadas.** Única exceção: a 5ª logo acima de um baixo na 6ª
  (padrão `4x2100`). Calar a 1ª corda (`x6444x`) é permitido.
- **A principal fica até a 7ª casa.** Acima disso, a principal vem de uma curada ou da simplificada.
  Sem isso, o `G2` sairia como `x-10-12-12-10-10`, e a regra a aprovaria.

## 1.5 Formas para o que falta (todas conferidas por nota em 2026-12-05)
- **Curadas novas:**
  - nona adicionada: `C9 x32030` (já existe como `Cadd9`), `A9 x02420`, `G9 320203`, `F9 xx3213`,
    `Bb9 x10311`, `E9 024100`, `D9 x54230`;
  - suspensões e quintas: `G4 3x0013`, `G2 300033`, `G5(7M) 3x4033`;
  - sextas: `D6 xx0202`, `G6 320000`;
  - diminuto e décima primeira: `Cdim7 x3424x`, `G11/B x20013`, `Bm11 x24430`.
- **Templates móveis** (distância à casa da raiz; o teste de notas confirma nas 12 raízes):

| Qualidade | Raiz na 6ª | Raiz na 5ª | Raiz na 4ª |
|---|---|---|---|
| 7(4) | `0 2 0 2 0 0` | `x 0 2 0 3 0` | — |
| add9 | **não existe** (vão 4) | `x 0 −1 −3 0 x` (esticada) | `x x 0 −1 −2 0` |
| m(add9) | **não existe** | `x 0 −2 −3 0 x` | `x x 0 −2 −2 0` |
| 6 | `0 x −1 1 0 x` | `x 0 −1 −1 −2 x` | — |
| m6 | `0 x −1 0 0 x` | `x 0 −2 −1 −2 x` | — |
| 7(9) | `0 2 0 1 0 2` (confirmar com músico) | `x 0 −1 0 0 0` | — |
| m7(9) | `0 2 0 0 0 2` | `x 0 −2 0 0 0` | — |
| 7M(9) | **não existe** com ≤ 4 dedos | `x 0 −1 1 0 x` | — |
| dim7 | `0 x −1 0 −1 x` | `x 0 1 −1 1 x` | — |
| m7(b5) | `0 x 0 0 −1 x` | `x 0 1 0 1 x` | — |
| aug | `0 x 2 1 1 x` | `x 0 −1 −2 −2 x` | — |
| 5 | `0 2 2 x x x` | `x 0 2 2 x x` | — |
| m7(11) | `0 0 0 0 0 0` | `x 0 0 0 1 0` | — |
| 6(9) | — | `x 0 −1 −1 0 0` | — |

Também entraram as formas de raiz na 5ª para `7(#9)` (`x 0 −1 0 1 x`) e `7(b9)` (`x 0 −1 0 −1 x`), e
a de raiz na 4ª para sus2 (`x x 0 2 3 0`). O `Cdim7` não precisou de curada: a forma móvel já dá
`x3424x`.

## O que a execução do Inc. 1 ensinou
- **O sinal logo depois da nota é a qualidade da tríade.** A regra "o `+`/`-` altera o número
  vizinho" transformava `C-7` em acorde maior (o `-` "abaixava" o 7). Agora, na 1ª posição do sufixo,
  `-` é menor e `+` é aumentado (`C-7` = Cm7, `C+7` = C7(#5)), exceto antes do 5 (`C+5`). Quem achou
  foi a conferência da tabela inteira, não o teste por notas.
- **Acorde com barra sem forma própria cai na forma-base curada.** O `G/A` passou a mostrar o Sol
  aberto em vez da pestana na 3ª casa. O baixo continua de fora até o Inc. 3, que vai atualizar essas
  linhas da foto do repertório.
- **A "principal até a 7ª casa" não precisou virar regra no Inc. 1.** O `formasDoMotor` ordena pela
  casa mais alta presa, e o único caso real (o `G2` na 10ª casa) ganhou forma curada. As famílias com
  uma forma só (`7M(9)`, `6(9)`, `7(#9)`, `7(b9)`) caem acima da 7ª casa em algumas raízes e aparecem
  assim mesmo, o que é melhor que "sem diagrama". O Inc. 2 traz as alternativas.
- **Progressão inventada não pega regressão de tom; só a real pega.** As progressões sintéticas
  ("G4 → F7M em Dó") davam o mesmo resultado com e sem o coringa. Os trechos reais do Galileu e do
  Jesus Em Tua Presença separam os dois casos e foram para a suíte.
- **A foto do repertório é a rede para os próximos incrementos.** Ela trava a pegada principal dos 126
  acordes. O Inc. 2 não pode mudar a principal; o Inc. 3 muda só as com barra, de propósito.

---

# Incremento 2 — várias posições: popover, folha e memória (v0.69.0) ✅

## 2.1 Motor
- **`chordPositions(nome)`** devolve uma lista em **ordem estável** de `{id, frets, barre, rotulo}`.
- **`fingering(nome)`** continua **pura**: devolve a principal e **não lê** `settings`. As chamadas e os
  testes atuais não mudam.
- **`posicaoInicial(nome)`** aplica a memória (2.4) por cima da lista.

Ordem da lista:
1. **Principal:** curada ou a pestana mais baixa, até a 7ª casa (1.4).
2. **Curadas alternativas** (`OPEN_ALT`): F7M `xx3210` (90 ocorrências, hoje sai como pestana); as
   sétimas, que não têm simplificada: Bm7 `x20202`, C#m7 `x42100`, B7 `x21202`, Gm7 `3x333x`,
   F#m7 `2x222x`, Bb7M `x1323x`.
3. **Simplificada · 4 cordas:** só para **tríades e sus**, tirada da pestana mais baixa (cordas 4→1).
   Exemplos: F `xx3211` · Bm `xx4432`. Nas sétimas ela **falha**: na forma de Lá perde a raiz, e na
   forma de Mi põe a 7ª no baixo (Gm7 → `xx3333` = Gm7/F). Por isso as sétimas usam as curadas do item 2.
   Na forma de Lá o baixo vira a quinta, e o rótulo diz "4 cordas" para não esconder isso.
4. **Pestanas** forma de Mi e forma de Lá, todas, por casa crescente, até a 12ª.
5. **Leitura alternativa** dos ambíguos: "Com terça (add9)" no `2`, "Tríade" no `°`/`dim`.

O `id` é a sequência de casas (`x-x-3-2-1-1`), sem depender da posição na lista. Duplicatas saem pelo
`id`.

## 2.2 Popover com troca de posição
```
┌────────────────────────────┐
│          Bm             ★  │   ★ = posição GRAVADA (nunca a que "vai virar sua")
│  ‹     [ diagrama ]     ›  │   setas ao lado do diagrama: alvo 44×128
│        Simplificada        │   rótulo numa linha só, embaixo
│         ○ ● ○ ○            │
│       Ver todas (4)        │
└────────────────────────────┘   largura fixa ~214px
```
- **Por que este formato (validação):**
  - O popover de hoje mede 128×169. Entre duas setas de 44 px sobrariam 16 px para o rótulo, que
    mede de 55 a 185 px ("Simplificada · 4 cordas" = 143).
  - Com setas ao lado e rótulo embaixo, cabe.
- **Trocar de posição só troca o conteúdo.** Não mede de novo pela âncora: com o auto-scroll rodando,
  o popover pularia 314 px.
- **Tela baixa (paisagem):** o popover abre **ao lado** do acorde, não por cima, para não cobrir o
  dedo. Por cima, o click fantasma acionou o "Ver todas" sozinho no protótipo.
- **Girar a tela com o popover aberto** fecha o popover **sem gravar**. Sem isso ele fica fora da tela,
  com o fundo bloqueando tudo.
- **Deslizar:** `#chorddiag{touch-action:none}` é **obrigatório**. Sem isso, o toque termina em
  `pointercancel` mesmo com `user-select:none`, `dragstart` barrado e `preventDefault`; com ele, o
  gesto completa. Também é preciso suprimir o `click` que segue o deslize.
- **←/→ no teclado:** agir **só com o popover visível**, com `preventDefault`. Sem isso, no Modo
  Página a posição troca **e** a página vira por baixo, e um pedal Bluetooth que manda → passaria a
  trocar posição em vez de virar página.
- Trocar de posição **não mexe no histórico**: o voltar fecha o diagrama, como hoje.
- Acorde com **uma** posição só: sem setas, sem bolinhas e sem "Ver todas".
- **Acessibilidade:**
  - o SVG ganha `role="img"` e `aria-label` ("Bm, simplificada, 2 de 4");
  - ‹ › ★ e as bolinhas ganham rótulos ("Posição anterior", "Sua posição");
  - a grade passa a ter um token próprio, porque o `--line` dá contraste de 1,31:1 sobre o painel.

## 2.3 Folha "Todas as posições" (`#chordsheet`)
- **"Ver todas" no mesmo handler de click:** primeiro `hideChordDiagram()`, depois abre a folha. Assim
  vira um `replace` na pilha, inclusive sobre a tela cheia (conferido no protótipo). Na ordem inversa
  sobra um `diag` fantasma. Fechando num evento e abrindo noutro, a folha fica fora da pilha e o 1º
  voltar sai do player.
- Grade de 2 colunas: diagrama + rótulo + **"Usar esta"**. A posição gravada mostra **"✓ Sua
  posição"**. No rodapé, **"Voltar à mais comum"** quando houver escolha.
- **Teto de altura:** incluir `#chordsheet` na regra de 86dvh com corpo rolável (lição da v0.51.1).
  Sem isso, em paisagem a folha fica em `top −393`, com o título fora da tela.
- **Estilo do SVG por classe própria**, usada pelo popover e pela folha. Os estilos de hoje estão
  presos a `.chorddiag svg …`, e na folha a grade some e as bolinhas ficam pretas.
- Registrar em `NAV_SHEETS`, `SHEET_BG` e `enableSheetDrag`. As cores vêm dos tokens (3 temas).

## 2.4 Lembrar a posição — a pesquisa e as regras
**O que a pesquisa diz** (fontes informais e antigas, sem estudo controlado, o que fica registrado):
- *O que funcionou da última vez tende a funcionar de novo*: padrão **Remembered State**
  ([Tidwell](https://www.mit.edu/~jtidwell/language/remembered_state.html)).
- Caixas "lembrar minha escolha" são **esquecidas** pelo usuário
  ([UX Movement](https://uxmovement.com/forms/why-remember-me-on-logins-should-be-the-default/)).
- Lembrar **escondido** frustra. O estado lembrado precisa ser **visível e fácil de desfazer**
  ([Mozilla, bug 203269](https://bugzilla.mozilla.org/show_bug.cgi?id=203269)).
- O **padrão** decide: a maioria não muda o que vem configurado
  ([Smashing](https://shop.smashingmagazine.com/2015/05/designing-for-explicit-choice/)).
- Síntese: escolha de **baixo risco e reversível** se lembra sem perguntar. Posição de acorde é esse caso.

**Regras** (configurar **e** decidir na hora, como o dono pediu):
1. **Dois tipos de escolha:** **explícita** (botão "Usar esta" na folha) e **implícita** (com o ajuste
   *"Lembrar a posição que eu deixar aberta"* ligado, no ⚙ Leitura). O ajuste vem **ligado**.
2. **A implícita só é gravada se a pessoa trocou de posição nesta abertura e dispensou o popover**:
   toque no fundo, voltar ou Esc. "Ver todas", girar a tela, sair do player e o click fantasma **não
   gravam**. Por isso a gravação fica nesses handlers, e não no `hideChordDiagram`, que é chamado por
   todos os caminhos.
3. **A explícita só muda por outro gesto explícito:** outro "Usar esta", "Voltar à mais comum" ou
   "Esquecer minhas posições". Fechar na principal apaga só a implícita.
4. **A ★ marca a posição gravada**, nunca a que vai virar sua.
5. **Com o ajuste desligado**, o app não grava nem aplica implícitas. As explícitas continuam valendo.
6. **`id` gravado que o motor não gera mais:** o popover abre na principal, sem ★, e a entrada é
   descartada. "Esquecer minhas posições (N)" conta só as que valem. Isso acontece de propósito no
   Inc. 3, quando o baixo muda as casas.
7. **Só neste aparelho** (`settings.chordPos`). Conferido: `settings` não entra em nenhum envelope
   (nuvem, link, backup), e o `saveSettings` não acende o aviso de backup. Por isso a memória **não
   entra no backup**, o que é aceitável para uma preferência pessoal.
8. **Chave** = classe de altura da raiz + intervalos da leitura principal + baixo, + uma marca quando o
   símbolo é ambíguo. Assim `Bb`/`A#` e `7M`/`maj7` dividem a escolha, mas `C°` (ambíguo) não divide
   com `Cdim7`. No player, o acorde exibido já é a forma com capô (`ctxShape`), então a escolha é
   sobre a forma da mão.

## 2.5 Sair da tela cheia pelo sistema com uma camada aberta — ✅ antecipado na v0.68.1
> **Entregue antes do Inc. 2** (v0.68.1), com outra solução: em vez de segurar o imersivo ligado, o
> `navRender` remove sozinho a entrada `full` que volta ao topo com o imersivo desligado. Assim o 1º
> voltar fecha a camada e o 2º sai da Apresentação. O texto abaixo é o diagnóstico original.

No Android, o voltar sai do fullscreen **sem** `popstate`; no desktop, o Esc faz o mesmo. O
`fullscreenchange` chama `setImmersive(false)`, mas o `navCloseTop(top.t==="full")` falha se houver um
`diag` ou um `sheet` por cima. Resultado: a pilha fica `…player > full > sheet` com o imersivo já
desligado, e o 2º voltar não faz nada. Isso já acontece hoje com o diagrama, e a folha amplia o caso.
**Correção:** desligar o imersivo só quando `full` estiver no topo da pilha; senão, desligar quando a
pilha voltar até ele.

## O que a execução do Inc. 2 ensinou
- **O click do toque não é confiável logo depois de um deslize rápido.** Com o fundo fechando no
  click, o 1º toque fora depois de deslizar entre posições não fazia nada: o navegador trata esse
  toque como "parar o arremesso" e não gera o click. Isso só aparece com toque real (CDP); com 1,5 s
  de espera ou com um deslize lento, o click volta. **Correção:** fundo e botões agem no `pointerup`
  (o dedo subiu onde desceu), e o `touchend` cancela o click sintetizado. O click do botão só vale
  pelo teclado (`detail===0`).
- **O cancelamento é garantia, não a causa.** Um protótipo sem o `touchend` mostrou que, no Chromium,
  o click não atravessa até o ⚙ que fica embaixo do fundo. O teste "tocar fora em cima do ⚙" trava o
  comportamento, e o comentário no código não afirma mais do que isso.
- **A simplificada só faz sentido quando a principal é pestana.** Para o C, o G e outros acordes com
  forma aberta, a "simplificada" sairia na 5ª casa ou acima e confundiria. Ela só entra quando a
  principal tem pestana.
- **A "Tríade" do `C°` precisou de forma própria.** Ela ganhou família `dim` (`0,3,6`) no `FAM_SIG`,
  com forma de raiz na 6ª e na 5ª, conferidas nas 12 raízes pelo teste.
- **Cada posição carrega os seus intervalos (`iv`).** Sem isso o teste não tinha como conferir as notas
  da leitura alternativa (a "Com terça" do `A2` soa uma terça que a principal não tem).

---

# Incremento 3 — o baixo do acorde com barra (v0.70.0) ✅

## 3.1 Curadas (conferidas por nota)
- `A/C# x42220` · `E/G# 4x2100` · `F/A x03211` · `B/D# x6444x`
- `C/Bb x12010` · `D/A x00232` · `G/A x00003` · `F/C x33211` · `D7M/A x00222`
- `F9/C x33213` · `C9/E 032030` · `D9/F# 2x0230` · `A9/C# x42200`
- `E/A x02100` · `Em/D xx0000` · `C/D xx0010` · `G/C x30003` · `Bm7/A x04432` · `G11/B x20013`

## 3.2 Geradas (busca **local**, em volta de cada posição do Inc. 2)
A 1ª versão mandava o baixo para o alto do braço (`E/A` saía `x09997`) e perdia as formas em que o
próprio baixo é a terça (`A9/C#` só saía na 9ª casa). Regras corrigidas:
1. O baixo pode ir em **qualquer** corda; as cordas abaixo dele calam.
2. Raiz, terça, 7ª e a extensão que dá nome são cobradas **contando o baixo**. Quando o baixo já é a
   terça ou a 7ª, a parte de cima pode ser a tríade ou o sus2.
3. Nenhuma corda muda no meio (mesma exceção do 1.4). O baixo fora do acorde (`C/Bb`, `G/A`, `D/E`) é
   nota a mais, e é permitido.
4. Ordenar por casa mais baixa e depois por menos dedos.

## 3.3 Quando não dá
Se nenhuma posição for tocável com o baixo, o app mostra o acorde-base com **"sem o baixo G#"** no
rótulo. Nunca a forma calada como se estivesse certa.

## O que a execução do Inc. 3 ensinou
- **"Mais grave" é pela altura do som, não pela corda.** Uma nota presa numa corda mais aguda pode
  soar abaixo do baixo posto numa corda grave na casa alta. Por isso o teste usa a altura de cada corda
  (`ALTURA_SOLTA`, em MIDI), e não "a corda mais grave tocada".
- **Calar a 1ª corda tem de ser plano B.** Como variante livre, ela ganhava na ordenação ("menos
  casas"): o G/D saía `xx000x`, só com 3 cordas, e o G/F `12000x`. Agora ela só entra quando a forma
  inteira não cabe na mão (o B/D# `x6444x`).
- **Baixo solto com a mão lá em cima soa certo, mas ninguém toca.** Formas como `x0-10-10-10-8` (F/A)
  passavam em todas as regras e poluíam a lista com o rótulo "Aberta". Foram descartadas, e o "Aberta"
  passou a valer só para forma com corda solta até a 5ª casa.
- **O teste antigo assumia só notas do acorde.** O teste da v0.25.0 recusava o C/Bb porque o Si bemol
  não é nota de Dó maior. Mas o baixo fora do acorde é a razão de ser do símbolo: o teste passou a
  admiti-lo.
- **A busca local deu conta do repertório inteiro.** Das 47 com barra, 23 vêm de formas cadastradas e
  24 da busca, todas com o baixo. A busca genérica em todo o braço, que ficou fora do escopo, não fez
  falta.

---

## O que a validação mudou (26 achados, 5 bloqueantes)
| Revisor | Bloqueantes | Principais correções |
|---|---|---|
| Teoria e pegadas | regra de tocabilidade recusava formas-padrão; simplificada falhava nas sétimas | 1.4 refeita; simplificada só em tríades/sus + curadas das sétimas; baixo em qualquer corda contando o baixo; "com sétima" removida; tabela completada (`5(7M)`, `11`, `m7(11)`, `G2`, sextas) |
| Interface e navegação | toque que fecha o próprio diagrama (já existe hoje); deslize morria sem `touch-action` | pré-requisito v0.67.2; popover redesenhado (setas ao lado, largura fixa, paisagem ao lado do acorde); ordem do "Ver todas"; teto da folha; SVG por classe; ←/→ só com popover; tela cheia; acessibilidade medida; regras da memória fechadas |
| Regressão | detecção de tom piorava em 4 músicas sem a suíte perceber | suspensão brasileira conta como maior; terça maior primeiro no `triadOf`; progressões reais como teste; `chordReadings` preserva o contrato; `OPEN` por assinatura; `fingering` pura; teto de casa da principal; `id` órfão; símbolos inválidos fora da tabela |

## Testes (Playwright — `tests/smoke.mjs`, gesto REAL por toque + medição)
- **Leitura:** a tabela inteira travada em `chordIntervals`/`chordReadings`, incluindo os ❌ corrigidos.
- **Notas:** todas as posições de 12 raízes × todas as qualidades: só notas do acorde (+ baixo), raiz,
  terça/suspensa, 7ª e extensão que dá nome. Com barra: a nota mais grave é o baixo.
- **Tocabilidade** (1.4) em toda posição gerada.
- **Guarda do repertório:** lista fixa dos 126 acordes do repertório (foto de 2026-12-05) no próprio
  teste. Nenhum perde o diagrama ou muda de pegada sem estar na lista de mudanças esperadas.
- **Detecção de tom:** as progressões reais do 1.2. A conferência nas 70 músicas (contra o tom da cifra
  escrita) é feita num `tests/_*.mjs` temporário, apagado antes do commit.
- **Interface, por toque CDP (não só `.click()`):**
  - tocar o acorde → o popover continua aberto 400 ms depois (pré-requisito);
  - › troca o rótulo; o retângulo mantém o tamanho e fica dentro da tela, em retrato e em paisagem;
  - deslizar troca a posição, sem `pointercancel`;
  - → troca a posição e o `curPage()` não muda;
  - acorde com uma posição só não mostra setas;
  - "Ver todas" abre a folha com `top ≥ 0` em paisagem; o voltar fecha a folha e a cifra continua
    aberta; o mesmo vale sobre a tela cheia;
  - as 6 regras da memória (2.4), uma por teste;
  - girar a tela fecha o popover sem gravar;
  - contraste medido nos 3 temas: ≥ 4,5 no texto, ≥ 3 na ★ e na grade.

## Ritual (por incremento, sem exceção)
Versão (`APP_VERSION` + `package.json`), CHANGELOG, ROTEIRO, README, este plano (status + lições),
`CLAUDE.md` (anatomia: `chordReadings`, assinatura do `OPEN`, `chordPositions`, folha, memória), `npm
test` verde, commit e tag validados com o dono, `npm run deploy`.

## Fora de escopo (registrado para não virar surpresa)
- Cavaco, ukulele, afinações alternativas e canhoto.
- Busca genérica de pegadas em todo o braço (o plano faz busca **local**).
- Aceitar `C7/9`, `C7/4` e parecidos (exigiria mudar o `QUAL_RX`).
- Tocar o som do acorde; sincronizar a posição entre aparelhos.
- Uma lista "acordes desta música" com todos os diagramas.
