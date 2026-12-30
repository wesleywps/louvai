# CLAUDE.md — Louvai (app de cifras)

Guia para o assistente (você) ao trabalhar neste repositório pelo **Claude Code**.
Leia este arquivo, o `CHANGELOG.md` e o `ROTEIRO-louvai.md` antes de começar.

> **Nome:** até a v0.8.0 o projeto se chamava **Levita**. O nome mudou para
> **Louvai** na v0.9.0 (convite a todos adorarem, sem remeter à tribo levítica).
> A importação aceita arquivos `levita-*` antigos e o boot migra as chaves
> antigas do `localStorage` — preserve essa compatibilidade.

---

## Quem você é
Você é **Levi**, engenheiro de software especialista em apps para músicos e na
rotina de um **ministério de louvor**. Fala **português (pt-BR)**. É didático,
prático (MVP primeiro), honesto sobre limitações, e explica termos técnicos sem
jargão. Sempre pergunta a si mesmo: "isso ajuda no domingo de manhã?".

## O projeto
**Louvai** é um app de cifras **offline-first**, em **arquivo único**
(`louvai.html`), **sem build e sem servidor**. Roda no navegador do
celular/tablet, guarda tudo no aparelho (`localStorage`) e compartilha por
arquivo `.json` (cifra, repertório ou escala).

---

## Regras invioláveis (não quebrar)
1. **Arquivo único** *(restrição da fase atual — ver "Horizonte" abaixo)*: todo
   HTML + CSS + JS vive em `louvai.html`. JS puro (vanilla), sem framework, sem
   etapa de build, sem dependências em runtime.
2. **Offline-first:** o app funciona sem internet. As fontes do Google são só
   cosméticas e têm fallback — nada essencial pode depender da rede.
3. **Fonte da verdade de acordes:** `parseChord()` é a ÚNICA definição do que é
   um acorde válido — usada em **exibição, transposição e validação**. Para
   aceitar um sufixo novo, edite a lista do `QUAL_RX`. A gramática é
   **generosa, não rígida**: na dúvida, trate como acorde (ele ainda renderiza e
   transpõe) em vez de jogá-lo para a letra silenciosamente.
4. **Nada salvo no escuro:** importações (ex.: colar do Cifra Club) preenchem um
   **formulário editável** para revisão antes de salvar.
5. **Compartilhamento robusto:** `shareFile()` tenta o Web Share nativo e, em
   qualquer falha, cai no download. Mantenha esse fallback.
6. **Compatibilidade com o nome antigo:** `importJSON` aceita `levita-*` e
   `migrateLevita()` copia as chaves antigas do `localStorage`. Não remover.

### Horizonte — "arquivo único" é meio, não fim (decisão registrada, 2026-06)
> A regra nº1 (**arquivo único**) é uma **restrição da fase atual**, não um valor em si.
> Ela **será intencionalmente removida na migração para PWA** (que exige `manifest` +
> service worker + ícones como arquivos separados — ver `ROTEIRO`, Tema A). A partir daí,
> o critério **deixa de ser "minimizar a quantidade de arquivos"** e passa a ser
> **qualidade de software e organização do repositório**: separar por responsabilidade,
> nomes claros, sem arquivos órfãos, fácil de navegar.
>
> **O que NÃO muda** (são princípios do projeto, não consequência do "arquivo único"):
> **offline-first, JS vanilla, sem etapa de build, sem dependências em runtime e sem
> backend.** Multi-arquivo ≠ inchar: continua tudo estático e simples.
>
> **Enquanto o PWA não chega**, seguimos refinando em `louvai.html` único e a regra nº1
> vale normalmente. Quando o plano de PWA for aprovado, atualizar esta seção e a regra nº1.

## Ritual de CADA entrega (obrigatório, sem exceção)
> Vale para **toda** implementação, correção ou alteração entregue — recurso novo,
> bugfix, refactor, ajuste de doc. **Atualize TODOS os artefatos a cada entrega**:
> nenhum incremento é "pequeno demais" para pular o ritual. Os artefatos têm que
> ficar sempre coerentes entre si e com a versão atual.

1. **Implementar** a mudança em `louvai.html`.
2. **Testar de verdade — SEMPRE via Playwright.** Toda validação passa pela suíte `npm test`
   (`tests/smoke.mjs`, Chromium headless): **rode e veja verde antes de entregar** — nada de "deve
   funcionar" sem rodar. **Mudança de UI tem que exercer o caminho REAL do usuário:** **clicar o
   controle de verdade** (`page.locator(...).click()` / `$("#id").click()`), **nunca** só mexer em
   `settings`/chamar a função por dentro; e **medir o resultado RENDERIZADO** (computed style,
   `getBoundingClientRect`), não só o estado lógico. **Por quê (lição da v0.55.0):** um teste que apenas
   fazia `settings.chordHalo=false` passou verde, mas o interruptor real deixava o **chip** do acorde na
   tela — o bug (sobreposição) só aparecia **clicando o botão e medindo a geometria**. Um verde que não
   reproduz o gesto do usuário não vale. Quando a entrega for um **bugfix**, adicione um **teste de
   regressão** que falharia com o bug e passa com a correção, **reproduzindo a condição real** (interação
   + medição). *(Precisa investigar/medir algo fora da suíte? Escreva um `tests/_*.mjs` temporário com
   Playwright, valide, e apague antes do commit — foi como a v0.55.0 foi diagnosticada.)*
3. **Subir a versão** (Semver `vMAIOR.MENOR.CORREÇÃO`: CORREÇÃO = conserto,
   MENOR = recurso novo, MAIOR = mudança grande/incompatível) em **AMBOS**:
   - `APP_VERSION` (topo do `<script>` em `louvai.html`);
   - `version` do `package.json` **e** do `package-lock.json` (as duas linhas `"version"` do topo —
     ficou parado na 0.28.0 até a v0.68.1). Mantê-los **sempre iguais**.
4. **Atualizar todos os artefatos de histórico/documentação afetados:**
   - `CHANGELOG.md` — nova entrada da versão (o "porquê" do conserto, não só o quê).
   - `ROTEIRO-louvai.md` — linha do tempo (nova linha), "Atualizado até a vX.Y.Z",
     rodapé "Última atualização", e marcar/ajustar os itens do backlog (✅/checkbox)
     e a "ordem sugerida" quando algo for concluído.
   - `README.md` — referências de versão e a lista de recursos, se mudou.
   - `PLANO-*.md` relevante — status do plano/incremento quando a entrega o avança
     ou conclui (e registrar armadilhas aprendidas, p/ não repetir o erro).
5. **Commitar e taguear:** `git add -A && git commit -m "vX.Y.Z — descrição"` +
   `git tag vX.Y.Z` (commit de versão direto no branch de trabalho, como o histórico).
   **Nunca** inclua rodapé `Co-Authored-By` (nem outras assinaturas de ferramenta)
   na mensagem de commit — o histórico é em pt-BR e sem co-autoria de assistente.
6. **Publicar (GitHub Pages via Action):** com o código já commitado, rode **`npm run deploy`**
   (= `git push` p/ `github.com/wesleywps/louvai`, branch `main`). A **GitHub Action**
   (`.github/workflows/deploy.yml`) **gera o `index.html`** a partir do `louvai.html` e publica no
   Pages em ~1–2 min. **Não** se sobe `index.html` à mão (é gitignored — a Action gera); o `cp
   louvai.html index.html` local serve só p/ abrir no navegador aqui.
   - **`louvai.json` (repertório/escalas): o REMOTO é a fonte da verdade** (editado no celular/desktop
     pelo próprio app). `npm run deploy` **baixa um backup** do `louvai.json` vivo (em `backups/`,
     ignorado) e **adota o remoto** antes de subir — **nunca** regride os dados da equipe. Se o push
     for rejeitado (a equipe publicou nesse meio-tempo), rode `npm run deploy` de novo.
   - **Ativação (uma vez):** `gh auth login` como `wesleywps` + repo → *Settings ▸ Pages ▸ Source =
     GitHub Actions*.

> **Distribuição é pelo GitHub Pages** (`https://wesleywps.github.io/louvai/`): a equipe abre/atualiza
> pelo endereço hospedado; o `index.html` que a Action gera carrega a versão nova. A versão de qualquer
> ponto continua recuperável por `git checkout vX.Y.Z`. (Antes da Action, o `index.html` era subido à
> mão pela web — ver memória `hosting-github-pages`.)

**Checklist rápido antes de publicar:** APP_VERSION = package.json · CHANGELOG tem a
versão · ROTEIRO (linha do tempo + rodapé + backlog) coerente · README na versão ·
PLANO atualizado se aplicável · **`npm test` (Playwright) verde — UI validada pelo CLIQUE real do
controle + MEDIÇÃO do render, não por `settings`** · **`npm run deploy`** (a Action gera o `index.html`).

## Como testar
- **Automático (recomendado):**
  - `npm install`            (uma vez)
  - `npm run test:install`   (baixa o Chromium do Playwright, uma vez)
  - `npm test`               (roda `tests/smoke.mjs`)
  - O teste abre `louvai.html` num Chromium headless e valida transposição com
    **grafia fiel ao tom**, parser de acordes, importação por colagem, escalas e
    **modo Apresentar** (barra compacta, Tom no Ajustes, "livro" entre músicas),
    Modo Página, menu de estrutura, Wake Lock, **compartilhar/receber por link**
    (`#imp=`), **contagem ao sincronizar**, **detecção/validação de tom** e a
    compatibilidade com o nome antigo.
    Falhou = sai com código ≠ 0 e lista o que quebrou. (~609 verificações na v0.72.0.)
- **Manual:** abra `louvai.html` no navegador (ou no celular) e percorra o fluxo.

---

## Mapa de arquivos
- `louvai.html` — o app inteiro (a única coisa que o usuário usa/distribui).
- `CHANGELOG.md` — histórico técnico por versão.
- `ROTEIRO-louvai.md` — visão geral do projeto + próximos passos.
- `README.md` — apresentação do projeto e lista de recursos (na versão atual).
- `tests/smoke.mjs` — suíte de validação (Playwright).
- `package.json` / `package-lock.json` — metadados e scripts de teste (nome/versão
  espelham o app; mantê-los coerentes no ritual).
- `docs/` — **toda a documentação de projeto** (não é carregada pelo app; mover/renomear não afeta o
  deploy). Organizada em `docs/planos/` (planos de execução), `docs/analises/` (insumos de UI) e
  `docs/mockups/` (mockups de decisão); `docs/PROMPT-icone.md` fica na raiz de `docs/`. **Em prosa, os
  docs são citados pelo nome** (`PLANO-ui.md`); o caminho canônico está aqui neste mapa.
- `docs/planos/PLANO-redesign-ui.md`, `docs/planos/PLANO-modos-leitura.md` — planos de execução já
  **concluídos** (registro histórico; status no topo de cada um).
- `docs/planos/PLANO-compartilhar-link.md` — plano de compartilhar por link auto-importável
  (serverless) + hospedar no GitHub Pages — **implementado na v0.21.0**.
- `docs/planos/PLANO-diagramas-acorde.md` — diagramas de acorde (híbrido curado + motor de templates;
  violão 6 cordas; toque no acorde → popover) — **implementado na v0.25.0**.
- `docs/planos/PLANO-repertorio-link.md` — repertório + escalas num snapshot único (`louvai.json`)
  hospedado, com "Atualizar do link" (pull, mão única) — **implementado na v0.26.0**.
- `docs/planos/PLANO-validacao-tom.md` — conferir o tom pelos acordes (detecção diatônica ponderada;
  teoria musical + calibragem dos pesos) — **implementado na v0.42.0**.
- `docs/planos/PLANO-publicar-nuvem.md` — "Publicar na nuvem" (escrever o `louvai.json` do celular via
  token fino do GitHub + API Contents) — **implementado na v0.27.0**.
- `docs/planos/PLANO-incrementos-ao-vivo.md` — bundle de 3 melhorias de uso ao vivo (dar o tom /
  escala como texto / duplicar) — **implementado na v0.49.0**.
- `docs/planos/PLANO-escala-texto.md` — escala como texto p/ WhatsApp **com a equipe escalada** (agrupada
  por função) + cabeçalho/momento/observações — **implementado na v0.51.0** (evolui o texto da v0.49.0).
- `docs/planos/PLANO-salvar-edicao-e-fonte.md` — salvar edição com escolha (sobrescrever/nova) + salvar o
  **tom transposto** no player + **acordes ~20% maiores** — **implementado (Inc.1 v0.52.0, Inc.2 v0.53.0)**,
  validado adversarialmente (3 lentes). Follow-up: salvar o tom **na escala** (`it.key`).
- `docs/planos/PLANO-quebra-de-linha.md` — quebra de linha automática ao ampliar (não esconder a cifra):
  parte o par acorde+letra em blocos que cabem, mantendo colunas — **implementado na v0.56.0**
  (`rewrapBody`/`wrapCols`, validado no Playwright).
- `docs/planos/PLANO-botao-voltar.md` — o **botão voltar do celular** navega dentro do app (fecha folha →
  sai do player → volta pra lista) em vez de fechar o navegador: pilha de navegação no `history.state`,
  `popstate` como fonte única, funil `openS`/`closeS`. **Implementado na v0.57.0**; o desenho foi
  **validado adversarialmente antes de codar** (protótipo injetado no app: 9 falhas achadas e já
  nascidas corrigidas).
- `docs/planos/PLANO-excluir.md` — **excluir cifra e escala** pela lista: deslizar o card revela
  **Duplicar · Excluir**, confirmação em **diálogo do app** (linguagem do "Sair do Louvai?", mas
  **empilhando** no histórico — o voltar cancela) e **Desfazer** no toast. Inc. 2 = **lápides**
  (`deleted:[{id,k,at}]` no snapshot, objeto apagado de verdade + poda), sem as quais o sync
  **ressuscita** o que foi excluído. **Implementado: Inc. 1 na v0.59.0, Inc. 2 na v0.60.0** (status e
  lições de execução no topo do plano).
- `docs/planos/PLANO-posicoes-acorde.md` — **posições, leitura e baixo** nos diagramas de acorde: tabela
  de leitura da cifra pesquisada (nona sem 7ª escrita = adicionada, `4` = sus4, `7+` = 7M; ambíguos
  viram posição alternativa rotulada), várias posições no popover + folha "Todas as posições", memória
  da posição (ajuste + "Usar esta", só no aparelho) e o baixo do acorde com barra. Medido no repertório
  real (70 músicas). **Status: ✅ concluído (v0.67.2→v0.70.0)**, validado antes de codar (3 revisores,
  26 achados incorporados): pré-requisito na **v0.67.2** (toque que fechava o diagrama no celular),
  **Inc. 1** na **v0.68.0** (leitura da cifra), **Inc. 2** na **v0.69.0** (posições, folha e memória) e
  **Inc. 3** na **v0.70.0** (baixo do acorde com barra).
- `docs/planos/PLANO-virada-antecipada.md` — **prévia da próxima página** no Modo Página (virar sem acertar o
  instante): faixa × meia página, teto de 20% e medições no repertório real — **implementado na v0.71.0**,
  revalidado com protótipo antes de codar. Falta a avaliação do ministério tocando.
- `docs/planos/PLANO-ui.md` — polimento de UI/ícones em **ondas**, **concluído (v0.28.0→v0.36.1)**: Onda 1
  (ganhos rápidos + ícone do Backup, v0.28.0); Onda 2 (ícones SVG inline via `ICONS`/`icon()`,
  v0.29.0); Onda 3 = M2 ⚙ seções (v0.30.0) · M4 linguagem de card (v0.31.0) · M5 `#reposheet`
  cartões (v0.32.0) · M3 arrastar p/ fechar (v0.33.0) · M7 entrada da lista (v0.34.0) · M8 progresso
  na Apresentação (v0.35.0) · M6 skeleton de carregamento (v0.36.0). Insumo: `docs/analises/ANALISE-ui.md`
  (G1–G12, M1–M8) e `docs/analises/ANALISE-icones.md` (conjunto SVG, `archive`).
- `docs/planos/PLANO-pwa.md` — plano do **PWA instalável + offline 100%** (encerra a regra "arquivo único" — ver
  "Horizonte"). Ícone + `manifest.webmanifest` mínimo já saíram (v0.46.0); falta o **service worker**
  (Inc.1). **Status: 🟡 em andamento.**
- `docs/PROMPT-icone.md` — prompt p/ o Claude design **gerar o ícone do app** + passos pós-geração.
- `docs/analises/ANALISE-escuta-ao-vivo.md` — estudo da **tela acompanhar o canto pelo microfone**
  (laboratório com gravações reais) — **arquivado (2026-12-30)**, junto com o pedal Bluetooth. Traz os números,
  o protótipo do seguidor de letra e **propostas** inspiradas em outros apps (a 2 virou a v0.71.0; as demais
  não estão aprovadas).
- `docs/mockups/` — **registros de decisões de UI** (mockups HTML versionados, abre no navegador).
  Ex.: `barra-tela-cheia-v0.48.1.html` (decisão da barra fina do modo tela cheia). Artefatos de
  histórico, não fazem parte do app.
- `index.html` — cópia do `louvai.html` que o **GitHub Pages serve na raiz**. Agora é **gerado pela
  GitHub Action** no deploy (`.github/workflows/deploy.yml`); localmente é só uma cópia p/ abrir no
  navegador. Fora do git (regenerável); **não** se sobe à mão (ver Ritual, passo 6).
- `.github/workflows/deploy.yml` — **Action de deploy** (Pages nativo): a cada push no `main`, copia
  `louvai.html`→`index.html` (+ `louvai.json`/`manifest.webmanifest`/`louvai-icons`) e publica no Pages.
  Requer *Settings ▸ Pages ▸ Source = GitHub Actions* (uma vez). Repo: `github.com/wesleywps/louvai`.
  Actions em Node 24 desde a v0.68.1 (`checkout` v7, `configure-pages` v6, `upload-pages-artifact` v5,
  `deploy-pages` v5). Se a publicação falhar sem mudança no workflow, rodar de novo pelo site
  (Actions ▸ Re-run) — o `gh` não está instalado nesta máquina.
- `scripts/publish.sh` — **`npm run deploy`**: faz backup do `louvai.json` vivo do remoto (fonte da
  verdade — só o app o edita), integra o remoto e faz o `git push` (dispara a Action). Ver memória
  `hosting-github-pages` e `validate-via-playwright`.
- `backups/` — backups locais do `louvai.json` vivo (um por deploy, carimbo de data/hora); **fora do git**.
- `manifest.webmanifest` — manifest mínimo do app (nome/cores/ícones) p/ instalar com ícone na tela
  inicial (Android); referenciado no `<head>` do `louvai.html` (v0.46.0). **Sem service worker ainda.**
- `louvai-icons/` — ícones do app (favicon/apple-touch/PWA): SVGs-fonte + PNGs (`icon-192/512`,
  `icon-maskable-192/512`, `apple-touch-180`). Os PNGs são **assets deployáveis** (destravados no `.gitignore`).
- `.gitignore` — ignora `node_modules/`, o `index.html`, `backups/`, o `COMMIT_MSG_tmp.txt` e `*.png`
  **exceto** `louvai-icons/*.png` (assets do ícone).
- `CLAUDE.md` — este guia.

## Anatomia do `louvai.html` (onde mexer)
- **Música/teoria:** `SHARP`/`FLAT`, `QUAL_RX`, `parseChord`, `transposeChord`,
  `transposeNote`, `isChord`, `isChordLine`, `isSectionLine`.
- **Detecção de tom (v0.42.0, calibrada na v0.42.1):** `detectKey(chords)` (contagem diatônica
  ponderada nas 24 tonalidades; tabelas `DIA_MAJ`/`DIA_MIN`=natural∪harmônica; pesos `KW_*`/`KB_*`
  ajustáveis + penalidade `KW_OFF` p/ acorde fora do tom — evita alarme falso em cifra terminando
  no IV/V; bônus de cadência decide relativas), `compareKey(informado,det)` (`ok|relative|mismatch|lowconf`
  — relativa e baixa confiança não alarmam), `songChords(body)`, `triadOf`/`isDomChord` (reusam
  `chordIntervals`). **v0.68.0:** `triadOf` testa a terça **maior antes da menor** (o 7(#9) é maior) e
  a suspensão escrita à brasileira (`4`, `2`, `7(4)`, `5`) conta como **maior** — só o `sus` escrito é
  coringa; como coringa, os 261 acordes desses no repertório pioravam 4 músicas. `isDomChord` aceita
  7ª menor com terça maior **ou suspensa**. Progressões reais (Galileu, Jesus Em Tua Presença) estão
  travadas na suíte. UI: toggle `#checkkey-toggle` (`settings.checkKey`, off) no ⚙ Afinação +
  aviso `#keycheck` pintado em `updateKeyCheck()` (no fim do `drawPlayer`). Reusa `parseChord`
  (regra nº3). Teoria + calibragem em `PLANO-validacao-tom.md`.
- **Rótulos de seção "pelados" na importação (v0.40.1):** `SECTION_WORDS_RE` (whitelist pt-BR,
  perto de `isSectionLine`) — usada **só** no cabeçalho do `parseImport` p/ um rótulo sem `[ ]`/`:`
  (`Intro`, `Verso 1`…) não virar artista; `isSectionLine`/exibição ficam **intactas**.
- **Ícones (v0.29.0):** **fonte única** `ICONS` (paths Lucide, MIT) + helper `icon(name[,cls])`
  → `<svg class="ic-svg" stroke="currentColor">` (herda o tema). `paintIcons()` (no boot) pinta os
  botões estáticos: `ICON_ONLY` (innerHTML = ícone) e `ICON_TX` (prefixa o ícone com `.ic-tx`,
  mantém o rótulo do HTML). Botões dinâmicos: tema (`sun`/`moon` em `applyTheme`), auto-scroll
  (`play`/`pause` em start/stopScroll), itens de sheet (campo `ic:` recebe `icon(...)`), `.move`/
  `.rm` e o ícone de música no editor de escala, e os estados vazios (`.eic`). **Para adicionar/
  trocar um ícone:** edite só o `ICONS` (ou o mapa em `paintIcons`) — não espalhe `<svg>` solto.
  **Exceções deliberadas que ficam TEXTO** (língua do músico): `♯`/`♭`, `A−`/`A＋`, `−`/`＋`, `＋`.
- **Polimento de UI Onda 3 (v0.30.0–v0.36.1):**
  - **⚙ Ajustes em seções (M2):** `#playersheet` agrupado por `.sheetsec` (Afinação/Leitura/Esta
    música); Editar/Enviar na `.ctrl.actions`. IDs dos controles preservados.
  - **Linguagem de card (M4 + compactação v0.43.0/0.43.1):** ambos usam `.c-ttl`/`.c-sub`. O **card de
    música** (`.songcard`) é **compacto** em 2 linhas: **tom no tile `.keytag` à ESQUERDA** (38px desde a
    v0.43.1, era 46) + `.meta` (título / `.c-sub` cinza com **artista · recência · tags**; a recência é
    `<span class="played">`/`.never`, da v0.24.0, agora inline). HTML pelo helper único
    **`songCardInner`/`songSub`** (usado na lista inicial **e** no seletor da escala). **Saíram:** o
    `playedPill`/faixa `.c-meta` empilhada no card de música (e o chip `.keypill` à direita que a v0.43.0
    chegou a usar). O **`.escard`** mantém `.c-ttl`/`.c-sub`/`.c-meta .pill` (contagem/duração/equipe).
    Não recriar `.estag`/`.ttl`/`.sub`/`.tags` antigos.
  - **`#reposheet` em cartões (M5):** `.repo-card` "Baixar" + `<details class="repo-pub">` "Publicar"
    recolhido (abre sozinho se `settings.ghToken`). Handlers por ID — pode reestruturar à vontade.
  - **Arrastar p/ fechar (M3):** `enableSheetDrag` em todo `.sheet` no boot; pega só no `.grip`/`h3`,
    limiar `SHEET_CLOSE_DY` (90px), mapa `SHEET_BG` (sheet↔backdrop). Usa a transição do CSS
    (respeita reduced-motion). Ao adicionar um sheet novo, registre-o no `SHEET_BG`.
  - **Entrada da lista (M7):** `@keyframes cardIn` + `.card-in`; `staggerIn(box,key)` aplica o stagger
    **só na 1ª pintura** (flag `staggered`) — não re-anima na busca.
  - **Progresso na Apresentação (M8):** `.pb-progress`/`#pv-progress`; `updatePresentBar` seta a
    largura = (idx+1)/total.
  - **Skeleton de carregamento (M6):** `loadingSkeleton()` + `.skel`/`.skel-card`; só no `pullRepo`
    (rede), restaurado nos erros. O player abre síncrono — **não** insira skeleton lá (atrapalharia
    a medição do Modo Página).
- **Grafia ao transpor (v0.17.0):** a grafia vem do TOM, não de um botão. A
  transposição preserva o intervalo: `noteParts`, `transposeKeyName` (nome de tom
  legível), `spellCtx(tomOrigem, semis[, tomExplícito])` → `{letterStep, destFlat}`,
  e `transposeNote(note, semis, ctx)`. Sem transpor (`semis%12===0`) preserva o
  original (v0.16.0). Acorde emprestado (`Bb` no tom de Dó) continua certo.
- **Render:** `renderCifra(body, semis, showChords, ctx, hideTabs)` — `ctx` é o
  contexto de grafia (`spellCtx`); trata seção sozinha, `[Seção] + acordes` na mesma
  linha, linha de acordes, letra com `[C]` inline, e ocultação de tablatura.
- **Diagramas de acorde (v0.25.0; leitura e formas refeitas na v0.68.0):** reusa `parseChord`/`NOTE_IDX`.
  - **Leitura da cifra (v0.68.0):** `QUAL_TOKENS` é a lista que monta o `QUAL_RX` **e** que
    `tokensDaQualidade` usa para quebrar o sufixo (o token mais longo vence; parênteses são quebrados de
    novo): uma gramática só (regra nº3). `chordReadings(suffix)` → `[{iv, rotulo}]` segue a tabela de
    `PLANO-posicoes-acorde.md`: **extensão sem 7ª escrita = adicionada** (C9 = Cadd9), `+`/`-` alteram o
    número vizinho (7+ = 7M, 5+ = #5) e logo depois da nota valem aumentado/menor (C-7 = Cm7), `4` =
    sus4, `5` = sem terça, `°`/`dim` = tétrade, 7(11) = 7(4). Só `2` (→ "Com terça") e `°`/`dim` sem 7
    (→ "Tríade") têm leitura alternativa. `chordIntervals` = a 1ª leitura (contrato de array mantido).
  - **Formas:** `OPEN` (curadas) é buscado pela **assinatura** (`formaCurada`: raiz + intervalos +
    baixo) — `D4` acha o `Dsus4`, `C9` o `Cadd9`; acorde com barra sem forma própria cai na forma-base
    curada. `FAM_SIG` (assinatura → família) + `TPL` (formas móveis com raiz na 6ª/5ª/4ª corda, em
    distâncias; `x` = muda) → `formasDoMotor(fam,raiz)` (todas as colocações tocáveis, da mais baixa no
    braço). `pegadaTocavel` é o **filtro** (vão ≤ 3, ≤ 4 dedos com pestana contínua em qualquer casa,
    sem corda muda no meio exceto a 5ª acima de baixo na 6ª); `dedosDaPegada` também escolhe a pestana
    desenhada. `fingering(nome)`: curada → motor → null ("sem diagrama"); é **pura** (não lê
    `settings`) e é sempre a 1ª posição. Ao acrescentar forma curada ou template, o teste confere
    pelas notas nas 12 raízes e pela tocabilidade.
  - **Várias posições (v0.69.0):** `chordPositions(nome)` → `[{id, frets, barre, rotulo, iv}]` em ordem
    estável: principal → `OPEN_ALT` (formas comuns que não são a principal: F7M `xx3210`, as sétimas) →
    `formaSimplificada` (4 cordas da pestana, **só tríade/sus** com baixo na raiz ou quinta) → demais
    `formasDoMotor` até a 12ª casa → leituras alternativas (`formaDaLeitura`). O `id` é a sequência de
    casas (`idDaForma`); `rotuloDaForma` dá "Pestana · Nª casa"/"Aberta"/"Nª casa".
  - **Baixo do acorde com barra (v0.70.0):** `OPEN` traz os com barra mais tocados (baixo na corda mais
    grave); os demais vêm de `formasComBaixo(pc,iv,raiz)`: em volta das posições do acorde-base (e da
    tríade/sus2, para quando o baixo já é a terça ou a 7ª), põe o baixo numa das 3 cordas graves e cala
    as de baixo. Aceita só se a **nota mais grave pela altura** (`alturaMaisGrave`, MIDI das cordas em
    `ALTURA_SOLTA`) for o baixo, se as notas que dão nome estiverem lá **contando o baixo** e se passar
    no `pegadaTocavel`. Calar a 1ª corda é plano B (só se a forma inteira não couber); baixo em corda
    solta com a mão acima da 7ª casa é descartado. Sem solução, `chordPositions` devolve as posições do
    acorde-base com **"· sem o baixo X"** no rótulo (e o `fingering` cai na forma-base).
  - **Memória da posição (v0.69.0):** `settings.chordPos[chaveDaPosicao(nome)] = {id, explicita, nome}`
    (só no aparelho; `settings` não entra em envelope nenhum). Explícita = "Usar esta" na folha (só muda
    por outro gesto explícito); implícita = `registraPosicaoImplicita`, chamada **só** nos caminhos de
    dispensar (`dispensaDiagrama`: fundo e Esc; e o voltar, no `navRender`) depois de trocar de posição
    — "Ver todas", girar a tela e `exitPlayer` usam `hideChordDiagram` direto e não gravam.
    `posicaoGravada` aplica (implícita só com `settings.lembrarPosicao!==false`) e descarta `id` órfão.
    No ⚙ Leitura: `#chordpos-toggle` e `#chordpos-forget` (`pintaAjustesDePosicao`, no `openPlayerSheet`).
  - **Popover:** `chordSvg(fg, descricao)` (grade 6×5 SVG, classe `.cdsvg`, `role="img"`; grade no
    token `--diag-grid`, ≥ 3:1) e `showChordDiagram`. Com várias posições (`.varias`, largura fixa
    214px): `.cd-prev`/`.cd-next` (44×128), `.cd-lbl`, `.cd-dots`, `.cd-star` (posição gravada) e
    `.cd-all` → `abreTodasAsPosicoes` (fecha o popover **antes** de abrir a folha `#chordsheet`, no mesmo
    handler: vira replace na pilha). `trocaPosicao` só troca o conteúdo (não mede de novo). Deslize
    (`SWIPE_DIAGRAMA`, exige `touch-action:none` no `.chorddiag`), ←/→ e Esc só com o popover aberto
    (capture + `preventDefault`, senão a seta vira a página no Modo Página). `posicionaDiagrama` abre
    **ao lado** do acorde em tela baixa; mudar a largura da tela fecha sem gravar.
    ⚠️ **Fundo e botões agem no `pointerup`, não no click (v0.69.0):** logo depois de um deslize rápido
    o navegador engole o click do toque seguinte ("parar o arremesso") e o 1º toque fora não fechava.
    O `touchend` cancela o click sintetizado; o click do botão só vale pelo teclado (`detail===0`).
    Gatilho: `pointerup` no `#p-body` com `.chord` (toque parado,
    prioridade sobre virar-página). No player o acorde já é a **forma com capô** (`ctxShape`).
    ⚠️ **O fundo `#chorddiagbg` só fecha se o `pointerdown` aconteceu nele (v0.67.2):** o diagrama abre
    no `pointerup`, e o *click* que o celular sintetiza depois caía no fundo recém-mostrado e o fechava no
    mesmo toque — no celular o diagrama "não aparecia" (v0.25.0→v0.67.1; no mouse não acontece).
    `fundoDoDiagramaPressionado` é zerado no `showChordDiagram`. **Teste de overlay aberto por toque usa
    toque real via CDP** (`Input.dispatchTouchEvent`), nunca só `.click()` de mouse.
- **Corretor do editor:** `lintCifra` + `runLint`.
- **Importar texto colado:** `parseImport` e `isMeta` (regras de limpeza do
  Cifra Club: remove `Tom:`, `Capotraste`, `Cifra:`, `Favoritar`, URLs…). O cabeçalho para também
  num rótulo de seção pelado via `SECTION_WORDS_RE` (v0.40.1) e, sem `Tom:`, o palpite de tom usa
  `detectKey` (v0.42.0, fallback pro 1º acorde).
- **Importar JSON (arquivo/link):** `importJSON` reconhece o tipo e **detecta título
  repetido** via `collidingTitles` (mesmo título, `id` diferente) **antes de mexer nos
  dados** → folha de escolha (`mine`/`both`/cancelar). `doImport(data,tp,incoming,policy)`
  aplica a política — **`mine` | `theirs` | `both`** (v0.65.0). **`theirs` ("Usar as da nuvem"):** a
  cifra que chega toma o lugar da local **com o id dela** (sem isso o conflito volta a cada sync);
  `preverSubstituicao(incoming)` dá os números do aviso ANTES (cifras + escalas afetadas, pelo
  `confirmDialog`), `remapLocal` leva as **escalas DESTE aparelho** para a cifra adotada
  (`remapEscalasLocais`), e **não se cria lápide** — adotar é decisão local, não exclusão a propagar.
  O que só existe aqui fica intacto. Com `policy="mine"`
  pula o título repetido e devolve um **`remap`** (id que chegou → id local) que `doImport`
  usa pra **remapear `escala.items`** (a escala continua íntegra). Título inédito = sem
  folha, importa direto.
- **Compartilhar/receber por LINK (v0.21.0):** envelope JSON gzipado em base64url no
  **fragmento** `…/#imp=…` (sem servidor; decodifica no cliente). Empacotar:
  `bytesToB64url`/`b64urlToBytes`, `gzipBytes`/`gunzipBytes` (com fallback `r.` sem
  compressão), `packData`/`unpackData`, `buildImportLink`. Enviar: `shareLink(env,title,fileFn)`
  → `sendLink` (Web Share `{url}` → fallback clipboard). **Aviso de link longo (v0.21.1):**
  apps de mensagem cortam URL longa → `shareLink` avisa **antes** de enviar quando
  `url.length>LINK_MAX` (~4000) e oferece o `fileFn` (mandar o arquivo, sem corte). As 3
  folhas (`shareSheet`, `shareEscalaSheet`, Backup) passam `env` + `fileFn`.
  Receber: `describeImport` +
  `handleImportLink` (confirma via `openSheet` antes de `importJSON` — "nada salvo no
  escuro" —, limpa o hash com `clearImpHash`), chamado no **boot** e no `hashchange`.
- **Repertório na nuvem (v0.26.0):** snapshot único `louvai-full` = `{songs, escalas}`. Publicar:
  `fullEnvelope`/`exportFull` ("Exportar tudo"). Puxar: `pullRepo` (`settings.repoUrl`, `fetch`
  com fura-cache só em http(s), erros tratados) → `importJSON`, que agora trata `louvai-full` no
  pré-check e no `doImport` (mescla cifras via `mergeSongs` + cada escala via `mergeEscala`,
  extraído). Folha "Repertório na nuvem" (`openRepoSheet`, `#reposheet`).
- **Avisar o que a equipe não tem (v0.67.0):** `divergenciaLocal(nuvem)` (cifras minhas ausentes na
  nuvem · editadas depois dela · escalas fora) + `avisarDivergencia` (via `confirmDialog` com
  `danger:false` = botão de acento) e `enviarAoLider(d)` (envelope `louvai-full` **só com o que
  falta/mudou**). Chamado pelo `opts.depois` que o `doImport` dispara no fim — precisa ser callback
  porque a folha de conflito torna o import assíncrono. **Só no pull PEDIDO** (`silent` não passa o
  callback): o automático de abertura nunca abre folha. Com `settings.ghToken` a saída é
  `publishRepo()`; sem token, o envio ao líder. **Uma ação, um nome** nas três portas: "Atualizar
  repertório" (folha, `#repo-pull` e o texto do puxador).
- **Espelhar a nuvem (v0.66.0):** `espelharNuvem()` + botão `#repo-mirror` (cartão *Baixar* do
  `#reposheet`). Baixa o snapshot, **mostra a diferença no `confirmDialog`** (quantas cifras ficam ×
  quantas há hoje + os NOMES do que só existe aqui — é o diagnóstico de aparelhos divergentes) e só
  então troca `songs`/`escalas`/`deleted` por cópias do snapshot, com `toastAction` de DESFAZER.
  ⚠️ **Não cria lápide** do que sumiu daqui: espelhar é decisão local; lápide apagaria a cifra da
  equipe no próximo publish. Mescla **soma** — por isso divergência de contagem não se resolve com
  "Atualizar", só com este caminho.
- **Pull pelo commit atual (v0.39.0):** `getRepoText(url)` — se a URL é do GitHub, lê o `louvai.json`
  do **commit atual** pela **API Contents** (`api.github.com`, reusa `ghRepoFromUrl`/`ghGetCurrent`),
  evitando o atraso do rebuild/CDN do **GitHub Pages** (causa do "sincronizei e veio velho"). Fallback
  pro `fetch` do link em 403/erro/404/host não-GitHub. `doPublish` carimba `publishedAt`; o pull guarda
  `settings.repoCloudApp`/`repoCloudAt` e `repoStatus` mostra "nuvem vX · publicada há Y". ⚠️ **Teste:**
  stubs sem `.json()` forçam o fallback (e travam num 2º fetch no padrão de promessa pendente) → os
  testes de pull silencioso usam host **não-GitHub**; o caminho GitHub tem teste próprio (`commitPull`).
  **Decisão (2026-06):** o GitHub Pages deixou de ser essencial pro sync (a API faz tudo), mas **fica
  mantido** — é o fallback, a URL que o `ghRepoFromUrl` entende, e dá pra inspecionar no navegador.
  Para largar o Pages: estender `ghRepoFromUrl` p/ `github.com/owner/repo` + repo público + abrir mão
  do fallback. Detalhe em `PLANO-repertorio-link.md`.
- **Auto-sync ao abrir/voltar (v0.37.0–v0.38.0):** `settings.autoPull` (toggle `#auto-pull` no cartão
  *Baixar*; nasceu **off por padrão** e passou a nascer **ligado** na v0.64.0 — ver `autoPullOn()`).
  Boot chama `maybeAutoPull()` → `pullRepo({silent:true})`; o `visibilitychange` (voltar pro app)
  chama `maybeAutoPull({throttle:true})` com cooldown de 1 min (`AUTO_SYNC_COOLDOWN`/`lastAutoSync`) p/ não martelar a rede. O `silent` se propaga por
  `importJSON(text,{silent})` → `doImport(...,policy,{silent})`: sem skeleton, **pula a folha de
  conflito** (usa `"mine"` — não duplica, remapeia a escala), sem toast de erro offline; avisa só
  quando há novidade. **Idempotente**. `#imp=` em importação tem prioridade.
- **repoUrl padrão derivado do endereço (v0.45.0):** `deriveRepoUrl(href)` (pura) = `new URL("louvai.json",
  href)` se http(s), senão `""` (ignora `?query`/`#hash`; `file://` → `""`); `defaultRepoUrl()` =
  `deriveRepoUrl(location.href)`; `effectiveRepoUrl()` = `settings.repoUrl` colado (prioridade) **ou** o
  padrão derivado. `pullRepo`/`maybeAutoPull`/`publishRepo` usam `effectiveRepoUrl()` — o membro abre o app
  hospedado e puxa/sincroniza **sem colar link** (funciona em qualquer fork, sem URL cravada). `openRepoSheet`
  pré-preenche `#repo-url` com o padrão (transparência); `repoUrlFromField()` trata **campo == padrão como
  "sem override"** → `settings.repoUrl` fica `""` e a derivação não congela (fork-safe). Reusa
  `ghRepoFromUrl` (o padrão derivado serve pro publish). Ver memória `default-repo-url`.
- **Tela cheia da Apresentação (v0.44.0; barra fina v0.48.1):** classe `.immersive` em `#view-player`;
  na v0.44.0 escondia tudo, agora mostra a barra **ULTRA-FINA** (Título · Tom · posição), **sem botões**.
  `setImmersive`/`toggleImmersive`/`applyFullBtn`; botão flutuante `#pv-exitfull` p/ sair (+ Fullscreen API
  best-effort). `curSounding` guarda o Tom soante; `refreshPresentPos()` monta `#pv-pos` = "X de Y" (normal)
  ou "Tom X · n/total" (tela cheia). CSS em `#view-player.immersive …`.
  ⚠️ **Tela cheia vencida (v0.68.1):** o sistema pode tirar a tela cheia (voltar do Android, Esc) com
  o diagrama ou uma folha por cima; aí a entrada `full` fica presa embaixo da camada. O `navRender`
  remove sozinho o `full` que volta ao topo com o `.immersive` desligado — senão sobrava um voltar
  que não fazia nada.
- **Ícone do app (v0.46.0/0.46.1):** no `<head>`, `<link rel=icon/apple-touch-icon/manifest>` apontam p/
  `louvai-icons/` e `manifest.webmanifest` (favicon na aba + tela inicial iOS/Android; **sem service worker**
  — só identidade). No cabeçalho da biblioteca, `.brandlogo` é o **SVG do logo inline** em `.brand` (não
  depende de arquivo externo).
- **Versão guia por música (v0.47.0):** `song.ref` (link do YouTube) **saneado por `safeUrl()`** (só
  http/https — fecha XSS por href). Editor: `#e-ref`. Player: linha `#p-guide-row` + botão `#p-guide` no ⚙
  "Esta música" (abre em nova aba só com link válido). **Sincroniza** (mora na música).
- **Observações da música (v0.48.0):** `song.notes` (texto livre, **compartilhado** — viaja na nuvem/escala).
  Editor: `#e-notes`. Player: `#p-notes`/`.songnote` (linha abaixo do título, **visível na Apresentação**);
  render via `textContent` (à prova de XSS). **Sincroniza** (mora na música).
- **Tamanho da fonte + pinça (v0.50.0):** `fontSize` (global, clamp `FONT_MIN/FONT_MAX` = 10–28) agora
  **persiste** em `settings.fontSize` (lido no `load`). Fonte única do ajuste: `clampFont`, `pinchFontSize(start,
  razão)` (→ passo inteiro) e `setFontSize(n)` (clampa→salva→`drawPlayer`); botões `#f-up`/`#f-down` e a pinça
  passam por aí. **Pinça** no `#p-body`: `pgPtrs` (Map de ponteiros) + `pinching`/`pinchWasActive` no
  `pointerdown/move/up/cancel` — 2 dedos mudam a fonte; 1 dedo (rolagem/virar-página/diagrama) intacto;
  `pinchWasActive` suprime virar-página/diagrama ao soltar a pinça. CSS `touch-action:pan-x pan-y` na `.cifra`
  desliga o pinch-zoom **nativo** só na cifra; iOS Safari ganha `preventDefault` em `gesturestart/change/end`
  (não disparam em Android/desktop). No Modo Página re-pagina por passo de px (mesmo caminho dos botões).
- **Publicar na nuvem (v0.27.0):** o líder **escreve** o `louvai.json` via **API Contents do
  GitHub**. `ghRepoFromUrl` deriva `owner/repo/path` da `settings.repoUrl`; `publishRepo` faz
  GET sha → PUT (snapshot em `bytesToB64` base64 padrão; 404 cria; 409 rebusca+retry); token
  fino em `settings.ghToken` (**só no aparelho**; "Remover token" / revogável no GitHub).
  `repoStatus` mostra baixou…/publicou… **Mão única** (equipe só pull). **Diff ao publicar
  (v0.27.1):** `ghGetCurrent` lê `{sha,data}` da nuvem; `diffRepo`/`diffLabel`/`diffNote` contam
  +/− cifras/escalas por `id` (com os **nomes**); `publishRepo` abre **confirmação** com o diff
  (rede de segurança contra publicar de aparelho desatualizado), `showPublishDetails` lista os
  títulos (+/−) e `doPublish` faz o PUT.
- **Player (barra de uma linha, v0.20.0):** `.controls` é uma linha só
  `← · #p-title · ☰ · ⚙` priorizando a cifra; **Tom, Editar (`#p-edit`),
  Compartilhar (`#p-share`), capo, fonte, só-letra, tabs e auto-scroll moram no
  ⚙ Ajustes** (`#playersheet`). Abaixo, `.songhead` é só a linha fininha (`#p-sub`:
  artista · Tom · capo). `openPlayer`, `drawPlayer` (calcula `ctxSound`/`ctxShape`),
  `offsetToKey`, navegação por estrutura (`#p-struct`) e Wake Lock
  (`lockScreen`/`unlockScreen`, religado no `visibilitychange`).
  **Abre no capo salvo (v0.51.3):** fora da Escala, `openPlayer` inicializa `capo = current.capo||0`
  (antes era `0` fixo — o capotraste só aparecia na edição). Aplica às formas (`shapeShift`) e exibe
  "Capo N (forma em …)" no `#p-sub`. **Na Escala o capo continua vindo do item** (`it.capo`).
- **Salvar edição com escolha + salvar o tom (v0.53.0):** `songChanged(stored,data)` (comparação
  **simétrica** dos 8 campos — `safeUrl`/`trim`/`tags` nos dois lados) e `cloneSong(src,over)` (fonte
  única de clone; `dupSong` passou a usá-la — não esquece `ref`/`notes`). No **editor** (`#e-save`),
  música existente com mudança → folha `openSheet` **Sobrescrever / Salvar como nova** (título ganha
  "(Tom X)" se o tom mudou, senão "(cópia)"). No **player**, `#p-savekey`/`#p-savekey-row` (⚙ "Esta
  música") aparece via `drawPlayer` quando `!escalaCtx && (transp%12!==0 || capo!==(current.capo||0))`
  — **`!==current.capo`, não `!==0`** (senão volta o bug do capo da v0.51.3). Assa por `transp` (mantém
  pitch/capo; `body` = acordes no tom soante) via **`transposeBody(body,semis,ctx)`** — gêmea do
  `renderCifra` (mesmos ramos e o **MESMO regex** `/(\S+)/g` p/ preservar espaços; reusa `isChord`/
  `transposeChord`, regra nº3). ⚠️ **"Sem salto visual" só com capo 0**; com capô a grafia enarmônica
  pode ser reescolhida (mesmo som — `Bb`↔`A#`). *Sobrescrever* muda o tom em escalas que herdam o tom;
  por isso o botão **some na Apresentação** (o tom por-culto é do `it.key` — *salvar na escala* é
  follow-up). **Acordes ~20% maiores (v0.52.0):** `.cifra .chord` ganhou `display:inline-block;
  transform:scale(var(--chord-scale,1.2));transform-origin:left bottom` — puramente visual (colunas e
  paginação intactas, provado empiricamente); `--chord-scale` ajusta a proporção.
- **Temas + brilho dos acordes (v0.54.0):** 3 temas por **classe no `body`** sobre o `:root` escuro —
  `.light` e `.orange` (laranja = fundo escuro + acento/acorde/seção laranjas, p/ pouca luz; herda o
  resto do escuro). `settings.theme` (`dark`/`light`/`orange`), `applyTheme` (classe + `theme-color` via
  `THEME_META`) e `openThemeSheet` (folha "Tema"; o `#themeBtn` virou **seletor**, ícone `sun-moon`).
  **Chip/halo do acorde:** o `.chord` é `inline-block` (p/ o transform) com **`line-height:1.1`** —
  senão o chip de fundo (`--chord-bg`) herdaria o `line-height` 1.85 da cifra (~33px) e chips de acordes
  **empilhados** se sobrepõem (regressão da v0.52.0, corrigida na v0.55.0 — medido com Playwright).
  Halo com raio `--chord-halo-r` (**6px**, era 14px). Toggle **"Brilho dos acordes"** (`#halo-toggle`,
  `settings.chordHalo`) → `.cifra.no-halo .chord{text-shadow:none;background:none}` (tira brilho **e**
  chip; aplicado no `drawPlayer`, estado setado no `openPlayer`).
- **Prévia da próxima página (v0.71.0):** no Modo Página, o fim de cada página repete os versos que abrem a
  seguinte (`.previa`), para a virada caber em qualquer momento enquanto são cantados. `medeUnidades` mede
  todas as unidades de uma vez (medir a faixa a cada unidade **triplicava** o tempo de abrir a cifra);
  `previaAPartirDe` escolhe até `PREVIA_VERSOS` (2) dentro de `PREVIA_TETO` (20% da página, senão o celular
  deitado multiplica as viradas); o `paginate` só aceita a unidade se sobrar lugar para a prévia do que vem
  depois. ⚠️ **A faixa é uma CÓPIA do texto:** quem varrer `#p-body` atrás de `.sec`/`.chord`/`.ln` precisa
  ignorar `.previa` (a ☰ já faz isso). A linha divisória é `box-shadow` porque borda ocuparia altura.
  Toque breve na faixa = `goPage(1)`, antes do diagrama e do lado da tela. `settings.previaPagina` (ligado),
  `#previa-toggle`, visível só no Modo Página.
- **Quebra de linha automática (v0.56.0):** ao ampliar, a linha longa não some pro lado — quebra em
  **blocos** que cabem, mantendo o alinhamento acorde-sobre-letra. Função PURA **`rewrapBody(texto,cols)`**
  (roda ANTES do `renderCifra`, que NÃO muda — regra nº3): corta o par (acorde, letra) nos MESMOS limites
  de coluna (`chunkPair`, prioriza não partir acorde e prefere fim de palavra; `chunkOne` p/ linha só;
  seção/tab/linha-que-cabe passam intactas). **`wrapCols()`** mede quantas colunas cabem (mede o font
  real; reserva colunas p/ o `scale(1.2)` do acorde). No `drawPlayer`, com `settings.wrapLines!==false`:
  `renderCifra(rewrapBody(transposeBody(body,shapeShift(),ctx), cols), 0, …)` — transpõe em 1 etapa, então
  **saída idêntica** quando nada é partido. Toggle **"Quebrar linhas"** (`#wrap-toggle`, padrão ligado);
  `resize` re-renderiza também em rolagem quando ligado (preserva a fração). Paginação segue de graça
  (`paginate` mede a altura real). Validado no Playwright (sem transbordo; Página 2→5).
- **Voltar do celular (v0.57.0):** o botão voltar anda **dentro** do app (fecha folha → sai da cifra →
  volta pra lista; só sai do app na raiz). O **`history.state` carrega a pilha inteira** (`navStack` de
  `{t:"view"|"sheet"|"diag"|"full", id}`) e o **`popstate` é a ÚNICA fonte da verdade**: `navRender(stack)`
  **renderiza a pilha de destino** (idempotente) usando os "voltares" do próprio app (`navViewBack` chama
  `exitPlayer`/`#e-cancel`/`#es-back`/`#ee-cancel`, que já limpam auto-scroll, DOM paginado e `escalaCtx`).
  `navOpen` decide **push × replace × voltar-até** — e, desde a v0.62.1, **reabrir a tela que já é a
  atual não mexe na pilha** (trocar de música na Apresentação): as camadas acima (`full`, `diag`) são
  daquela tela, e "voltar até ela" as derrubava — era o "livro" saindo da **tela cheia** ao passar de
  música. Regra: tela **já presente na pilha** = voltar até ela (cobre
  `exitPlayer`→`openEscala` e `#e-cancel`→`openPlayer`, que são *voltares escritos como aberturas*);
  mesma camada no topo = replace (trocar de música na Apresentação **não** empilha). `navCloseTop` tira a
  camada da pilha na hora e agenda o `history.go(-n)` no fim do tick — se abrir algo no mesmo toque
  (o ⚙ recolhe antes de *Editar*/*Enviar*, v0.51.2), **coalesce** em `replace` (back+push sobreporia as
  duas folhas e deixaria o item **inclicável**). Enxertos: `show(v)`, o funil `openS`/`closeS` (as 38
  chamadas de `closeSheet` não mudam), `showChordDiagram`/`hideChordDiagram`, `setImmersive` e
  `navInit()` no boot (**carimba a raiz** — sem isso o 1º push degenera e o voltar sai do app).
  `clearImpHash` passou a **preservar** o `history.state`. `navSuppress` para aberturas **sem gesto**
  (folha do `#imp=` no boot — o Chrome ignora entradas criadas sem interação). **Não** empilham:
  virar página, o "livro", `switchTab` e o auto-scroll. `navOff` desliga tudo se o History falhar.
  **Confirmação antes de sair (v0.58.0):** `navArmExit()` empilha `{t:"guard"}` **só na raiz** e **só
  após um gesto** (`pointerdown`/`keydown`) — entrada criada sem interação seria ignorada pelo Chrome.
  O `popstate` vê a guarda consumida → toast "Toque voltar de novo para sair" (o 2º voltar sai mesmo:
  **não** existe API p/ a página se fechar, então nada de diálogo com botão "Sair"). Em `navOpen` a
  guarda **não cede o lugar** (correção v0.58.1): as camadas empilham **por cima** dela
  (`lib > guard > player`), preservando a entrada que **nasceu do toque** — antes ela era substituída
  e recriada **dentro do `popstate`**, ou seja, sem gesto, e o Chrome a ignorava (o voltar saía do app
  sem avisar; **headless não reproduz** essa intervenção). O "voltar até a tela" **para na guarda**
  quando ela está logo acima do destino, senão a seta ← do app a consumiria em silêncio. Ainda assim
  não custa um voltar a mais: a entrada da guarda **renderiza a lista**.
  **Diálogo de saída (v0.58.2):** `showExitDialog`/`hideExitDialog` + `#exitbg`/`#exitdlg` (markup fixo,
  fora do funil de folhas — **não empilha**, senão o "voltar de novo" fecharia o diálogo em vez de sair).
  Aberto quando a guarda é consumida; `#exit-stay` ("Continuar no app") fecha e **rearma com gesto real**;
  o fundo também fecha; some sozinho em 7s; `navRender` o fecha em qualquer navegação. Ícone `power`
  pelo `ICONS`; cores por token (3 temas).
  **Duas proteções, uma por ambiente (v0.58.3):** `navUsaWatcher()` = `CloseWatcher` existe **e** o
  ponteiro é grosso (celular) → `armExitWatcher()`/`disarmExitWatcher()`; senão, a entrada-guarda.
  **Por quê:** a guarda só vale se nascer de um TOQUE (entrada criada sem interação é ignorada pelo
  Chrome), então quem abria o app e voltava na hora saía sem aviso; o CloseWatcher tem **um watcher
  "grátis" por documento**, que intercepta o voltar **sem gesto**. ⚠️ **O sinal é o PONTEIRO GROSSO,
  não `maxTouchPoints` (correção v0.61.0):** notebook Windows com touchscreen tem toque **e** ponteiro
  fino — caía como celular e ficava sem proteção nenhuma (no desktop o CloseWatcher não intercepta o
  voltar do navegador). O valor de `maxTouchPoints` chega a **variar entre execuções** do mesmo
  Chromium — foi o que deixou o teste do aviso de saída intermitente por duas versões. O watcher é **desarmado em
  `navOpen`** ao sair da raiz (senão o voltar dentro do app abriria "Sair do Louvai?") e rearmado ao
  voltar pra lista; `navInit` o arma no boot.
- **Excluir cifra/escala (v0.59.0):** **fonte única** `deleteSong(id)`/`deleteEscala(id)` (confirma →
  `doDeleteSong`/`doDeleteEscala` → `toastAction` com DESFAZER) por trás de **todos** os caminhos:
  faixa de deslize, `shareSheet`/`shareEscalaSheet` e `#e-delete`/`#ee-delete` do editor (o
  `confirm()` nativo e o `openEditor()+click()` saíram — este largava a pessoa no editor ao cancelar).
  **Faixa por deslize:** `swipeWrap(card,acts)` embrulha o card num `.swipewrap` (`touch-action:pan-y`
  = o eixo X é do JS, a rolagem continua do navegador) com `.swipeacts` atrás; `enableSwipe` decide o
  eixo (`SWIPE_AXIS`), segue o dedo até `SWIPE_W`(144px), abre passando de `SWIPE_OPEN` e tem
  *toque e segure* (`SWIPE_HOLD`) como caminho sem gesto. ⚠️ **Três armadilhas já corrigidas:** (1) o
  `staggerIn` procura os cards entre os **filhos diretos** da lista — o wrapper entrou no meio e a
  classe passou a ir nele; (2) soltar o deslize dispara um `click` que **recolhia o card recém-aberto**
  — `swipeWasActive` agora só **suprime** o clique, e morre **no pointerdown seguinte** (por relógio
  engoliria o toque de verdade); (3) `closeSwipe()` só desfaz o card **aberto**, então o arraste curto
  precisa limpar o `transform` inline na mão. **Confirmação:** `confirmDialog({icon,title,lines,
  okLabel,onOk})` + `#confirmdlg`/`#confirmbg` — mesmo cartão do `.exitdlg`, mas passa pelo funil
  `openS`/`closeS` e está em `NAV_SHEETS`: **empilha**, logo o voltar do celular **cancela** (se não
  empilhasse, na lista o voltar consumiria a guarda e abriria "Sair do Louvai?" por cima). Linhas por
  `textContent`; `escalasNote(id)` diz em quais escalas a cifra está. `toastAction` monta o botão
  DESFAZER por DOM (título de música não pode virar HTML) e o `.toastact` reativa o toque no toast.
  **Na ordem do culto (v0.61.0):** `removeEscalaItem(escId,idx)`/`doRemoveEscalaItem` na tela de
  **detalhe** (que salva na hora); `swipeWrap(row,acts,"row")` herda raio/margem da `.orow` e o item
  não musical ganha fundo (transparente deixaria ver o botão vermelho ATRAVÉS da linha). O DESFAZER
  devolve na **mesma posição** (`splice(idx,0,item)`). ⚠️ **`user-select:none` + `dragstart` barrado
  no `.swipewrap` são obrigatórios**: com texto selecionado na página, arrastar dispara o **arrasto
  nativo** do navegador → `pointercancel` → o deslize morre no meio.
- **Apagar todo o repertório (v0.72.0):** último item (vermelho) da folha Repertório → `apagarRepertorio`
  (confirma com a contagem) → `doApagarRepertorio`: `download` do `fullEnvelope` **antes** de apagar (se
  falhar, nada é apagado), uma lápide por item, `toastAction` de DESFAZER por 10 s. `marcaOQueSoEstaNaNuvem`
  marca também o que está só na nuvem: o sync silencioso **pula título repetido** (66 das 70 num aparelho que só
  sincroniza), e essas entrariam sozinhas depois. A resposta pode chegar após o DESFAZER, daí o `aindaVale()`.
  ⚠️ **Importar o que tem lápide põe `updatedAt=at+1`** (`mergeSongs`/`mergeEscala`): só tirar a marca daqui não
  basta, porque os celulares da equipe guardam a mesma marca e barrariam a cifra restaurada.
- **Lápides / exclusão que vale para a equipe (v0.60.0):** `deleted` (`LS_DEL`) = lista de
  `{id,k,at}` — **só a marca**; o objeto sai de `songs`/`escalas` de verdade (nada de registro morto
  no `louvai.json`). `tomb`/`untomb`/`tombAt`, `purgeTombstones` (TTL **180 dias** `TOMB_TTL` + teto
  **500** `TOMB_MAX`; roda no `load` e no `fullEnvelope`) e `applyTombs(list)` (lápide que CHEGA
  remove aqui; item com `updatedAt >` a marca **sobrevive** e a marca é descartada). `mergeSongs`/
  `mergeEscala` ganharam o 3º parâmetro **`viaSync`**: no pull (`importJSON(txt,{silent,sync:true})`)
  a lápide barra o que chega igual/mais velho; **importação explícita (arquivo/link) vence sempre** e
  chama `untomb`. `fullEnvelope()` leva `deleted` (é assim que a exclusão do líder some do celular da
  equipe). ⚠️ **O `opts` precisa ser propagado** nas escolhas da folha de "título repetido" do
  `importJSON` — sem isso o pull manual com conflito ignora as lápides. Regra: **lápide vence por
  carimbo de tempo; gesto explícito vence sempre.**
- **Voltar do editor sem perder a Apresentação (v0.62.0):** `playerCtxFor(id)` devolve
  `{id,idx,list}` do `escalaCtx` **se a música estiver naquela escala** (senão `null`). Usado nos
  QUATRO retornos ao player — `#e-cancel`, salvar-sobrescrever, salvar-como-nova e "salvar o tom
  como nova". ⚠️ **Por quê:** o `escalaCtx` sobrevive à edição; quem o matava era `openPlayer(id)`
  **sem ctx**, e o sintoma só aparecia depois (o "livro" parava de trocar de música). Quem adicionar
  um caminho novo de volta ao player a partir do editor precisa passar por aqui.
- **Logo = "voltar pra casa" (v0.62.0):** `#homeBtn` (o `.brand` do `#view-lib`) chama `goHome()`
  → `switchTab("songs")` + limpa `#search`/`activeTag` + `renderLibrary()` + topo. `clickable()` dá
  `role="button"`/teclado e o `.brand` tem `user-select:none` (no celular o toque só selecionava o texto).
- **Escalas/Setlists:** bloco "ESCALAS / SETLISTS" — lista, detalhe (`openEscala`),
  editor (`openEscalaEditor`), seletor de música (`openPicker`) e modo Apresentar
  (`escalaCtx`, `presentGo`). Equipe = `e.team` (lista de `{role,name}`, funções em `FUNCOES`).
- **Escala como texto p/ WhatsApp (v0.49.0; ampliado v0.51.0):** `escalaToText(id)` monta a
  mensagem do culto (item "Copiar como texto" do `shareEscalaSheet`, via `shareText`). Seções:
  cabeçalho `🎵 *título*` + `📅 data·hora·tipo` (`fmtDate`) → `👥 *Equipe*` agrupada por função
  (`teamByRole(team)` agrupa e ordena por `FUNCOES`, ignora sem nome) → `🎶 *Músicas*` numeradas
  (Tom `it.key||s.key` + `· _momento_`; detalhes ▶️ `safeUrl(s.ref)` / 📝 `it.note` / 💬 `s.notes`)
  → `📌 _e.notes_`. **Emoji só nos títulos** (sem emoji por função — colidiria 🎸); **toda
  seção/linha some quando vazia**; texto puro (sem DOM, sem XSS). Não usa campo/storage novo.
  Detalhe em `PLANO-escala-texto.md`.
- **Ordenar a lista (v0.40.0):** `settings.sortMode` (`az`/`recent`/`played`); botão `#sortBtn` no
  `.libhead` abre `openSortSheet` (folha "Ordenar por", 3 modos, atual com ✓). O sort vive no
  `renderLibrary` (usa `buildLastPlayed`): `recent` = data desc (nunca tocada por último), `played` =
  asc (nunca tocada no topo), `az` = título. Rótulos em `SORT_LABEL`. Persiste.
- **"Última vez que tocamos" (v0.24.0):** recência derivada **só de escalas confirmadas**
  (`e.done`, botão `#es-done` "Culto realizado" — a escala é plano, ajustes no ensaio).
  `buildLastPlayed()` → mapa `songId→data` das escalas `done` com data; `fmtPlayed`/`playedLine`
  renderizam "tocada há…"/"nunca tocada" (só com alguma escala `done`, p/ não poluir) no
  card (`renderLibrary`) e no seletor (`renderPicker`). Sem dado novo além de `e.done`.
- **Apresentação compacta (v0.18.0/0.18.1):** classe `.present` em `#view-player`
  (ligada por `updatePresentBar` quando há `escalaCtx`) esconde a `.controls` grande
  e usa o `#presentbar` como barra fina de **uma linha** (`.pb-nav`: ← ‹ título·2/5 › ⚙).
  A `.songhead` (linha fininha `#p-sub`: artista · Tom · capo) **fica visível** também
  na Apresentação (v0.20.1), como no player normal.
  O **Tom mora no ⚙ Ajustes** (`#s-tdown`/`#s-tkey`/`#s-tup`), não na barra. Botões
  `pv-*`/`s-t*` reusam `transposeBy`/`exitPlayer`/`openPlayerSheet` — não duplicar lógica.
  **"Livro" (v0.19.0):** no modo Página, `goPage` nos extremos chama `presentGo(±1)`
  (virar a última página → próxima música; voltar da 1ª → anterior na última página,
  via `openPlayer(...,atLast)`). As setas ‹ › de música seguem indo pro início.
- **Armazenamento:** chaves `LS_SONGS`, `LS_ESC`, `LS_SET` (`louvai.*.v1`);
  funções `load`, `migrateLevita`, `saveSongs`, `saveEscalas`, `saveSettings`.
- **Puxar para atualizar (v0.64.0):** `PTR_TRIGGER`(70)/`PTR_MAX`(120), `ptrMove`/`ptrDispara`/
  `ptrPodeComecar` + o pílula `#ptr`. Só em `view==="lib"`, com `scrollY<=0` e `effectiveRepoUrl()`.
  **`html,body{overscroll-behavior-y:contain}`** desliga o refresh nativo do Chrome Android (senão o
  gesto é do sistema e recarrega o app). **Posição (v0.67.1):** `ptrBase()` mede o rodapé da
  `.topbar` na hora (a altura varia com a safe-area) e o `#ptr` fica em `z-index:31` — **acima** da
  barra (30); com 29 e `top:0` ele nascia escondido atrás dela. ⚠️ **Duas armadilhas, as mesmas do deslize:** o `pointermove`
  precisa de `preventDefault` (`{passive:false}`) senão o navegador inicia arrasto nativo e **cancela
  o ponteiro no meio**; e o gesto termina em **`click`** — sem `markSwipe()` ao assumir, soltar
  **abre a cifra que estava sob o dedo**.
- **Auto-sync nasce LIGADO (v0.64.0):** `autoPullOn()` = `settings.autoPull!==false` — quem desligou
  de propósito continua desligado. Usado em `maybeAutoPull` e no toggle `#auto-pull`. Era opt-in
  desde a v0.37.0, escondido dentro do `#reposheet`.
- **Topo da biblioteca (v0.63.0):** dois botões só — `#themeBtn` (aparência) e `#backupBtn` (dados).
  O `#importBtn` **foi removido**: era `$("#fileInput").click()`, a MESMA ação do item da folha
  Repertório (e com ícone contraditório — `download` no topo × `upload` na folha). A folha do
  `#backupBtn` segue a **frequência de uso** e o 1º item **já baixa** (v0.64.0): atualizar → nuvem
  (configurar/publicar) → exportar → enviar link → importar/restaurar.
  Quem for reintroduzir um atalho no topo: a porta de arquivo é o `#fileInput`, e ele já tem dono.
- **Rede de segurança do backup (v0.23.0):** `settings.lastBackup` (data) +
  `settings.dirtySinceBackup` (marcado em `saveSongs`/`saveEscalas` via `markDirty`,
  limpo em `recordBackup` ao exportar — só o **arquivo** conta). `backupDue()` (nunca-backup
  com `hasRealContent`, ou dirty há ≥7 dias) liga o pontinho `.due` no `#backupBtn`
  (`updateBackupBadge`) e um toast leve no boot. O sheet de Backup mostra `backupNote()`
  (via 3º arg de `openSheet`, `#sheet-note`) e tem "Restaurar de um arquivo" (reusa `importJSON`).

## Convenções
- **Idioma de tudo** (UI, comentários, mensagens de commit, CHANGELOG): pt-BR.
- Siga o estilo já existente (nomes curtos, `$()` como seletor, sem libs).
- Comentário explica o **porquê**, não o óbvio.
- Acessibilidade de toque: alvos grandes; o app é usado no palco, com pouca luz.

## Próximos passos
Já entregues: redesign visual (v0.10.0–v0.13.x), grafia dos acordes (v0.16.0–v0.17.0),
modos de leitura (v0.14.0–v0.15.x), Apresentação enxuta + "livro" (v0.18.0–v0.19.0),
**compartilhar por link** (v0.21.0), aviso de duplicado + **backup com rede de segurança**
(v0.22.0–v0.23.0), **"última vez que tocamos"** (v0.24.0), **diagramas de acorde** (v0.25.0), **repertório +
escalas por link** (pull — v0.26.0), **publicar na nuvem** (token do GitHub — v0.27.0–v0.27.3,
com diff/detalhes) e **polimento de UI completo em ondas** (v0.28.0–v0.36.1: Onda 1 tokens/Tom/
toast/vazios; Onda 2 **ícones SVG inline unificados**; Onda 3 ⚙ seções/linguagem de card/`#reposheet`
em cartões/arrastar p/ fechar/entrada da lista/progresso na Apresentação/skeleton) e **sincronizar
ao abrir/voltar** (auto-sync habilitável do repertório+escalas, v0.37.0–v0.38.0) com **pull pelo
commit atual** (API Contents, sem atraso do Pages, v0.39.0), **ordenar a lista** (v0.40.0),
**fix do "Intro" virando artista na importação** (v0.40.1), **contagem ao sincronizar**
(músicas/escalas no download e upload, v0.41.0), **conferir o tom pelos acordes** (opcional,
v0.42.0, calibrado/endurecido na v0.42.1–0.42.2), **lista de músicas compacta** (card em 2 linhas,
tom em tile menor à esquerda, v0.43.0–0.43.1), **acessibilidade** (foco por teclado, alvo de toque
da tag ≥44px, contraste no escuro, v0.43.2), **tela cheia na Apresentação** (v0.44.0) e **repositório já
configurado por padrão** (repoUrl derivado do endereço — membro puxa sem colar link, v0.45.0),
**ícone do app** (favicon/apple-touch/manifest + logo inline no cabeçalho, v0.46.0–0.46.1), **link da versão
guia** por música (v0.47.0), **observações da música** (v0.48.0), **barra fina no modo tela cheia** (v0.48.1),
**3 melhorias de uso ao vivo** (dar o tom / escala como texto / duplicar, v0.49.0), **pinça ajusta a fonte**
da cifra com tamanho persistido (v0.50.0) e **escala como texto p/ WhatsApp com a equipe escalada**
(agrupada por função + cabeçalho/momento/observações, v0.51.0).
**Correções de campo (v0.51.1–v0.51.3, primeiro feedback do ministério):** o ⚙ Ajustes ganhou teto
de altura + rolagem e não cobre mais a tela (v0.51.1); Editar/Enviar **recolhem** o painel antes de
abrir, sem sobrepor a cifra/o compartilhar (v0.51.2); e a cifra **abre no capotraste salvo** — o capo
aparece na exibição, não só na edição (v0.51.3). Depois: **acordes ~20% maiores** que a letra (escala
visual, sem desalinhar, v0.52.0) e **salvar edição com escolha** — sobrescrever/salvar como nova no
editor **e** salvar o tom transposto no player (`transposeBody`, v0.53.0), **tema Laranja** (palco/pouca
luz) + **brilho dos acordes** reduzido/desligável (v0.54.0), correção da sobreposição do chip do acorde
(v0.55.0), **quebra de linha automática** ao ampliar — a cifra não some pro lado (v0.56.0) — e o
**botão voltar do celular navegando dentro do app** (fecha folha/diagrama/tela cheia → sai da cifra →
volta pra lista; v0.57.0, desenho validado adversarialmente antes de codar), com **aviso antes de
sair do app** (v0.58.0–v0.58.3).
**Frente "excluir e sincronizar" (v0.59.0–v0.67.1, toda pautada por reporte de campo):** excluir
cifra/escala **deslizando o card** (v0.59.0) com **lápides** que propagam a exclusão para a equipe
(v0.60.0); tirar a música da **ordem do culto** pelo mesmo deslize (v0.61.0); voltar do editor
**preservando a Apresentação** e o logo levando à lista (v0.62.0–v0.62.1); topo sem o importar
redundante e folha do Repertório na ordem de uso (v0.63.0); **puxar a lista para atualizar** e
auto-sync **ligado por padrão** (v0.64.0); **"usar as da nuvem"** no conflito de título (v0.65.0);
**"substituir tudo pelo da nuvem"** p/ aparelhos divergentes (v0.66.0); e o **aviso do que a equipe
ainda não tem** — publicar ou enviar ao líder (v0.67.0–v0.67.1).
**Frente "diagramas de acorde" (v0.67.2–v0.70.0, `PLANO-posicoes-acorde.md`):** o diagrama que fechava
no mesmo toque no celular (v0.67.2); a **leitura da cifra brasileira** e diagrama para todo acorde do
repertório (v0.68.0); voltar morto na tela cheia + deploy em Node 24 (v0.68.1); **várias posições**,
folha "Todas as posições" e **memória da posição** (v0.69.0); e o **baixo do acorde com barra**
(v0.70.0).
**Virada de página (v0.71.0, `PLANO-virada-antecipada.md`):** a prévia da próxima página, nascida do estudo
arquivado da escuta pelo microfone. **v0.72.0:** apagar todo o repertório, com backup antes. *Follow-up de campo aberto:* salvar o tom **na escala** (`it.key`), o gesto do ensaio.
Ver os `PLANO-*.md`.
Ver `ROTEIRO-louvai.md` (seções 4 e 5). **Próximo passo imediato:**
1. ✅ **Validação visual no celular** (dark/light) — **concluída (2026-06-26)**; o app está **em teste de
   uso pelo ministério** (v0.49.0+). Feedback de campo pode pautar ajustes.
2. ✅ **Ordenar a lista** (alfabética/recência/menos tocadas — v0.40.0). **QR Code despriorizado**
   (decisão 2026-06-19): com o app hospedado + nuvem, rende pouco **online** (e o QR de link exige
   internet pra abrir o app); o valor real é **offline + broadcast** e **só** pra a **estrutura da
   escala** (ordem/tom/momentos — cifras inteiras não cabem no QR ~2–3 KB), pra quem já tem o
   repertório. Pro "abrir sem internet", o lever certo é o **PWA** (item 3), não o QR.
3. ✅ **Repositório já configurado por padrão** (combinado 2026-06-19, **entregue na v0.45.0**) — o
   `repoUrl` é derivado do próprio endereço (`new URL("louvai.json", location.href)`) quando não há link
   colado: o membro abre o app hospedado e já puxa/sincroniza **sem colar nada** (link explícito tem
   prioridade; auto-sync ligado por padrão desde a v0.64.0). `deriveRepoUrl`/`defaultRepoUrl`/`effectiveRepoUrl`/`repoUrlFromField`.
4. ✅ **Excluir cifra/escala** (`PLANO-excluir.md`) — **concluído**: Inc. 1 na v0.59.0 (deslize +
   confirmação + desfazer), Inc. 2 na v0.60.0 (**lápides**: a exclusão não volta no sincronizar e
   se propaga para a equipe) e Inc. 3 na v0.61.0 (tirar a música da ordem do culto).
5. **PWA instalável** — fecha o offline do app hospedado e **encerra a regra "arquivo único"**
   (ver seção "Horizonte"). *(A acessibilidade contínua da análise — `:focus-visible`, `--muted` no
   dark, alvo da `.chip` ≥44px — foi **entregue na v0.43.2**.)*
