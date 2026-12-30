# Plano — Virada antecipada (prévia da próxima página)

> **Status: ✅ implementado na v0.71.0; falta a avaliação do ministério tocando.** Proposta 2 da `ANALISE-escuta-ao-vivo.md`, escolhida pelo dono em
> 2026-12-30 para experimentar primeiro. **Revalidado antes de codar** com um protótipo injetado no app,
> nas 70 músicas do repertório e em 6 telas; a revalidação mudou o desenho (ver abaixo).

---

## O problema
No Modo Página, virar exige acertar o instante exato: a última linha da página ainda está sendo cantada e a
próxima só aparece depois do toque. No celular (412×780, fonte padrão) são **289 viradas** no repertório, e
**93% caem no meio de uma seção**, com as mãos no instrumento. O microfone e o pedal estão fora (ver a análise).

## A ideia
O fim da página mostra, numa faixa destacada, **os versos que abrem a página seguinte**. Quem toca segue
lendo na faixa e vira **em qualquer momento** enquanto canta aqueles versos: eles estão na tela antes e depois
da virada. O instante exato vira uma folga de segundos.

## Por que faixa, e não meia página
São a mesma ideia em doses diferentes: quanto maior a folga, mais toques.

| Desenho | Viradas por música | Folga |
|---|---|---|
| Hoje | 4,1 | nenhuma |
| Faixa de 1 verso | 4,5 | ~4 s |
| **Faixa de até 2 versos (escolhida)** | **4,8** | **~4 a 8 s** |
| Meia página (forScore, Music Stand) | ~8 (dois toques por página) | meia página |

"Verso" é a linha de letra com os acordes dela. Os segundos usam a mediana de 4,2 s por linha cantada, medida
nas gravações do laboratório. A meia página dobraria os toques, que é o que se quer poupar, e quebraria o
deslize horizontal que já existe. O valor dela é estimado; não foi prototipada.

## O que a revalidação mudou
1. **Teto de espaço de 20% da página.** Sem um teto baixo, a faixa custava caro com o celular deitado: 1/3 da
   página dava **+27%** de viradas, e **+68%** com fonte grande. Com 20%, o pior caso é **+17%** (celular em
   pé), e deitado fica em +1% a +2%, porque ali a faixa quase nunca cabe e o app não a mostra.
2. **Faixa com cor cheia, não texto apagado.** Apagado some no escuro do palco, e a faixa é para ser lida.
3. **Linha divisória sem altura própria** (`box-shadow`): com borda, uma página que caberia inteira
   estouraria por 1px.

Com até 2 versos e teto de 20%:

| Tela | Viradas/música hoje → com prévia | Viradas com prévia |
|---|---|---|
| Celular 412×780, fonte 15 | 4,1 → 4,8 | 100% |
| Celular 412×780, fonte 20 | 6,5 → 7,4 | 87% |
| Celular pequeno 360×640, fonte 18 | 8,1 → 9,1 | 89% |
| Deitado 780×412, fonte 15 | 11,3 → 11,4 | 8% |
| Deitado 780×412, fonte 24 | 20,9 → 21,4 | 7% |
| Tablet 800×1180, fonte 18 | 2,8 → 3,2 | 100% |

Conferido na versão final: nenhuma página cortada, a prévia sempre idêntica ao começo da página seguinte e o
conteúdo igual ao de antes, sem verso perdido ou repetido.

## Desenho
- **`paginate`** só aceita uma unidade se, depois dela, ainda sobrar lugar para a prévia do que vem a seguir;
  senão a página termina antes e recebe a prévia que já estava garantida. O texto não muda: a prévia é uma
  **cópia**, e a página seguinte começa pelos mesmos versos.
- **`previaAPartirDe(units, alturas, i, teto)`**: até `PREVIA_VERSOS` (2) versos a partir da unidade `i`. O título da seção
  vem junto e não conta como verso.
- **Teto `PREVIA_TETO`** (0,2 da altura útil): cabe só um verso → mostra um; não cabe nenhum → sem prévia.
- **Última página:** sem prévia. O "A seguir: música · Tom · Capo" é a proposta 1, à parte.
- **Ajuste** "Prévia da próxima página" no ⚙ Leitura (`settings.previaPagina`, **ligado**), visível só no
  Modo Página. Fica no aparelho.

## Onde uma cópia do texto poderia quebrar o app
| Risco | Tratamento |
|---|---|
| ☰ Estrutura listaria a seção duas vezes | Ignora o que está na `.previa` |
| Leitor de tela leria o trecho duas vezes | `aria-hidden` na faixa |
| Tocar num acorde da faixa abriria o diagrama na hora da virada | Toque na faixa **sempre avança**, dos dois lados da tela |
| Unidade maior que a página | A prévia sai; o conteúdo tem prioridade |
| Custo da medição ao abrir e na pinça | `medeUnidades` mede tudo de uma vez (ver "Lição da execução") |

## Testes (Playwright, pelo gesto real)
Prévia igual ao começo da página seguinte; nenhum verso perdido ou repetido no conteúdo; nada cortado nem
atrás do indicador; teto respeitado; toque na faixa avança também à esquerda e sobre acorde; ☰ sem repetição;
ajuste desligado pelo botão volta ao desenho antigo e persiste; deitado com fonte grande não multiplica páginas.

## Lição da execução
O protótipo no notebook não acusou perda de velocidade, mas com o processador freado 4x a primeira versão
**triplicava** o tempo de abrir a cifra (118 → 353 ms), por medir a faixa na tela a cada verso. Medindo as
alturas de uma vez, ficou em **161 → 230 ms** nas 12 maiores músicas (mediana de 84 aberturas por versão,
alternadas), e igual à versão anterior com o ajuste desligado. **Medir velocidade sempre com o processador
freado.**

## O que observar no uso
- Dois versos dão folga suficiente, ou falta tempo? (`PREVIA_VERSOS` e `PREVIA_TETO`)
- Alguém lê o verso duas vezes, na faixa e no alto da página nova?
- As viradas a mais (cerca de uma a cada música e meia) incomodam?

## Fora do escopo
Modo Rolagem (não tem página para virar), "A seguir" entre músicas e roteiro do dia: propostas 1, 3 e 4.
