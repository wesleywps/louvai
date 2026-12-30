# 🎸 Louvai — Roteiro do Projeto

App de cifras **offline-first** para ministério de música de igreja. Documento de
acompanhamento: liga o que já foi construído (ver `CHANGELOG.md`) ao que vem a
seguir. Atualizado até a **v0.72.0**.

> **Nome:** o projeto nasceu como **Levita** e foi renomeado para **Louvai** na
> v0.9.0 — "louvai" é convite a todos adorarem, sem remeter a uma classe
> separada de músicos. A compatibilidade com arquivos e dados antigos foi
> preservada.

> **Onde salvar:** mantenha esta pasta com o `CHANGELOG.md` e o zip do projeto
> (com o histórico git). A distribuição é pelo **GitHub Pages** (sem cópias por versão).

---

## 1. O que é e como foi pensado

Louvai é um **arquivo único HTML** que roda no navegador do celular/tablet,
guarda tudo no próprio aparelho e compartilha por arquivo. Zero servidor, zero
instalação complexa.

**Decisões de base (definições do projeto):**
- **Plataforma da v1:** celular/tablet, offline-first.
- **Compartilhamento:** por arquivo `.json` (cifra, repertório ou escala). A
  sincronização online fica para a "fase online".
- **Versionamento:** **semântico** (`vMAIOR.MENOR.CORREÇÃO`). CORREÇÃO = conserto,
  MENOR = recurso novo, MAIOR = mudança grande. A versão aparece dentro do app.
- **Qualidade:** cada incremento é validado em **navegador real** (Chromium via
  Playwright), com testes automatizados antes de entregar.

**Decisões de engenharia que valem lembrar:**
- **Fonte da verdade de acordes** (`parseChord`): uma única função define o que é
  um acorde válido, usada em exibição, transposição e validação.
- **Gramática generosa, não rígida:** na dúvida, tratar algo estranho como acorde
  (ele ainda renderiza/transpõe) em vez de jogá-lo para a letra silenciosamente.
- **Nada é salvo no escuro:** o importador de texto preenche um formulário
  editável para revisão antes de salvar.
- **Dados locais = responsabilidade de backup do usuário:** por isso existe o
  Backup; o histórico de verdade são os arquivos baixados (e o zip com git).
- **Compatibilidade com o nome antigo:** importação aceita `levita-*` e o boot
  migra as chaves antigas do `localStorage` (`migrateLevita`).

---

## 2. Linha do tempo (ligada ao CHANGELOG)

| Versão | Tipo | Entrega |
|---|---|---|
| **v0.1.0** | marco | Biblioteca + busca/tags; player com acordes sobre letra, transposição, capo, fonte, modo escuro/claro, "só letra", auto-scroll; editor (criar/editar/excluir); compartilhar por arquivo (cifra e repertório). |
| **v0.2.0** | correção | Bug crítico: camada invisível engolia todos os toques. Storage blindado. |
| **v0.3.0** | recurso | Fonte da verdade de acordes (`parseChord`) + corretor não-bloqueante no editor. |
| **v0.4.0** | recurso | **Escalas/Setlists:** ordem do culto (músicas + itens), tom/capo por escala, momento, duração e tempo total, equipe por função, modo Apresentar, compartilhar escala com as cifras juntas. |
| **v0.4.1** | correção | Compartilhamento à prova de falhas (sempre cai no download se o nativo falhar). |
| **v0.5.0** | recurso | Importar **colando texto** (Cifra Club): reconhece título, artista, tom e capotraste. |
| **v0.5.1** | correção | Colar: trata `[Seção] + acordes` na mesma linha (corrige `[Intro]` virando título). |
| **v0.6.0** | recurso+correção | Botão **ocultar tablaturas**; parser ignora linha `Cifra: … Favoritar` do Cifra Club. |
| **v0.7.0** | recurso | **Navegação por estrutura da música:** menu ☰ com as seções e rolagem até a seção escolhida. |
| **v0.7.1** | correção | Menu de estrutura com rolagem (músicas longas) e ignorando cabeçalhos `[Tab]`. |
| **v0.8.0** | recurso | **Wake Lock:** tela acesa enquanto o player está aberto; religa ao voltar pro app. |
| **v0.9.0** | mudança | **Renomeado para Louvai** (era Levita), com migração de dados e importação retrocompatível. |
| **v0.10.0** | recurso | **Redesign F1:** paleta near-black + acento violeta, Inter na UI, Fraunces só no logo, alvos ≥48px. |
| **v0.11.0** | recurso | **Redesign F2:** bottom nav fixa (Cifras\|Escalas), FAB "+" único contextual, Backup na topbar. |
| **v0.12.0** | recurso | **Redesign F3:** barra do player enxuta (só Tom + auto-scroll) e sheet "⚙ Ajustes". |
| **v0.13.0** | recurso | **Redesign F4:** foco violeta nos formulários, vidro fosco em sheets/toast, fade entre telas. |
| **v0.13.1** | correção | **Contraste da cifra no dark:** acorde com chip + halo, letra um tom abaixo do branco — leitura clara no palco. |
| **v0.13.2** | correção | **Robustez, segurança e acessibilidade:** `esc()` escapa aspas (fecha XSS por `.json` importado) e tolera não-string; re-importar escala atualiza em vez de duplicar; lint poupa palavras da letra; exemplo não ressuscita; `aria-label`/`aria-pressed`, "Reduzir movimento" e alvos de toque maiores. |
| **v0.14.0** | recurso | **Auto-scroll opcional** (modos de leitura, parte 1): a barra de auto-scroll fica oculta por padrão e liga num interruptor do ⚙ Ajustes; mais tela pra cifra. |
| **v0.15.0** | recurso | **Modo Página** (modos de leitura, parte 2): cifra em páginas horizontais (deslizar ou tocar nas laterais), fatiamento medido no DOM com unidades atômicas (acorde nunca se separa da letra). |
| **v0.15.1** | correção | **Modo Página no celular:** corrige paginação fragmentada (1 linha por página / centenas de páginas) — bug de sub-pixel na medição de overflow. Pego na validação em dispositivo. |
| **v0.16.0** | recurso | **Preservar a grafia original** dos acordes: `Bb` continua `Bb` (não vira `A#`) enquanto não há transposição; a preferência ♯/♭ só re-soletra ao transpor de verdade. Vale para cifra, cabeçalho "Tom:" e forma do capo. |
| **v0.17.0** | recurso | **Grafia fiel ao tom ao transpor:** a grafia vem do tom (não de um botão), via transposição que **preserva o intervalo** — `Bb` sobe pra `C`, vai pra `Eb` no tom de Fá, **nunca `A#`**, até em acordes emprestados. Tom de destino com nome legível; escala pode fixar a grafia. Botão ♯/♭ **removido** — só sobe/abaixa o tom. |
| **v0.18.0** | recurso | **Barra compacta no Modo Apresentação:** só na Apresentação, controles + título grande dão lugar a uma barra fina (← ‹ título·2/5 › ⚙) — mais cifra no palco. Player de cifra avulsa não muda. |
| **v0.18.1** | correção | **Apresentação enxuta de verdade:** o Tom saiu da barra e foi pro ⚙ Ajustes — barra de uma linha só, topo cai de ~100px para ~66px. |
| **v0.19.0** | recurso | **"Livro" na Apresentação:** no modo Página, virar a última página passa pra próxima música; voltar da 1ª página retoma a última página da anterior. As setas ‹ › de música seguem iguais. |
| **v0.20.0** | recurso | **Player normal em uma linha:** a tela de visualizar cifra vira `← · Título · ☰ · ⚙` (Tom, Editar e Compartilhar no ⚙ Ajustes; linha fininha com artista · Tom · capo). Mais cifra, menos cromo. |
| **v0.20.1** | correção | **Tom no topo da Apresentação:** mostra a mesma linha fininha (artista · Tom · capo) da visualização normal, em vez de esconder. |
| **v0.21.0** | recurso | **Compartilhar por link auto-importável (sem servidor):** envia escala/cifra/repertório num link `…/#imp=…` (envelope JSON gzipado em base64url no fragmento; decodifica 100% no aparelho). Quem recebe só toca — abre com confirmação antes de salvar. Código hosting-ready (GitHub Pages). |
| **v0.21.1** | correção | **Aviso de link longo:** apps de mensagem (WhatsApp) cortam URLs longas → "Link inválido" no destino. O aviso agora aparece **antes** de compartilhar (não só no clipboard) e com limite realista (~4 KB), oferecendo **mandar o arquivo** (sem o corte). Descoberto em campo com o repertório inteiro. |
| **v0.22.0** | recurso | **Aviso de título repetido ao importar:** quando a mesma música nasce em aparelhos diferentes (id distinto), importar avisa antes de mesclar — manter as minhas (sem duplicar, remapeando a escala) / importar como cópias / cancelar. Título inédito entra direto. |
| **v0.23.0** | recurso | **Backup com rede de segurança:** registra a data do último backup, marca "há mudanças desde então", cutuca quando está atrasado (pontinho no ↥ + toast leve ao abrir) e deixa o "restaurar de arquivo" claro. Tudo local (nuvem é fase online). |
| **v0.24.0** | recurso | **"Última vez que tocamos":** cada cifra mostra a recência (tocada há X / nunca tocada), na lista e no seletor de escala. Derivado só de escalas marcadas **"Culto realizado"** — porque a escala é plano, e o que rola se confirma no culto (não infla a recência). |
| **v0.25.0** | recurso | **Diagramas de acorde:** tocar num acorde no player abre a pegada no violão (popover SVG). Híbrido — formas abertas curadas + motor de pestanas móveis (E/A-shape) pros 12 tons; "sem diagrama" honesto pro resto. Capo-aware (mostra a forma). Validado por notas no CI. |
| **v0.26.0** | recurso | **Repertório + escalas por link (pull):** o líder publica um snapshot único `louvai.json` (cifras + escalas) no GitHub Pages; a equipe puxa com "Atualizar do link" e mescla (dedup por id/updatedAt). Mão única, sem backend. Complementa o link de WhatsApp da v0.21.0. |
| **v0.27.0** | recurso | **Publicar na nuvem:** o líder edita no celular e escreve o `louvai.json` direto, via API do GitHub (token fino, só no aparelho). 1ª publicação cria o arquivo; conflito (sha) tratado. Fecha o ciclo editar→Publicar / equipe→Atualizar, sem backend nosso. |
| **v0.27.1** | recurso | **Diff ao publicar:** antes de escrever, mostra **+/− cifras e escalas** (comparado à nuvem) numa confirmação — feedback e **rede de segurança** (publicar de um aparelho desatualizado mostra "−N" e avisa antes de remover itens da nuvem). |
| **v0.27.2** | recurso | **"Ver detalhes" no diff:** folha rolável com os **nomes** das cifras/escalas que entram (+) e saem (−, em vermelho) antes de publicar. |
| **v0.27.3** | correção | **Folha de publicar empilhava:** a confirmação abria atrás da folha "Repertório na nuvem" e o toast "Publicado" não aparecia. Agora a folha fecha antes da confirmação e o toast de sucesso fica visível. |
| **v0.28.0** | recurso | **Polimento de UI (Onda 1):** fundação de tokens (tipografia/8pt/raios), Tom em destaque no player, toast tipado + acessível, estados vazios certos (busca/ação embutida), acorde legível no tema claro, e ícone de Backup → "Repertório" (archive SVG). Ver `PLANO-ui.md`. |
| **v0.29.0** | recurso | **Polimento de UI (Onda 2):** ícones SVG inline unificados (Lucide) via fonte única `ICONS`/`icon()` + `paintIcons()` — some a mistura emoji+glifo e a família de setas ambíguas; herda o tema por `currentColor`. `♯/♭`, `A−/A＋`, `−/＋` e `＋` ficam texto (língua do músico). Ver `PLANO-ui.md`. |
| **v0.30.0** | recurso | **Polimento de UI (Onda 3 · M2):** sheet ⚙ Ajustes agrupado em três seções — **Afinação** / **Leitura** / **Esta música** — com subtítulos discretos; Editar/Enviar viram linha de ações. IDs preservados. Ver `PLANO-ui.md`. |
| **v0.31.0** | recurso | **Polimento de UI (Onda 3 · M4):** linguagem de card unificada entre cifras (`.songcard`) e escalas (`.escard`) — mesma gramática **título → subtítulo → faixa de pílulas** (`.c-ttl`/`.c-sub`/`.c-meta`/`.pill`), respiro 8pt, dois níveis de leitura. Ver `PLANO-ui.md`. |
| **v0.32.0** | recurso | **Polimento de UI (Onda 3 · M5):** `#reposheet` em dois cartões — **Baixar (equipe)** e **Publicar (líder)** recolhido por padrão (`<details>`; abre sozinho se há token). IDs preservados. Ver `PLANO-ui.md`. |
| **v0.33.0** | recurso | **Polimento de UI (Onda 3 · M3):** arrastar para fechar sheets (gesto no grip/cabeçalho, limiar ~90px, volta com mola); respeita `prefers-reduced-motion`. Ver `PLANO-ui.md`. |
| **v0.34.0** | recurso | **Polimento de UI (Onda 3 · M7):** entrada da lista com stagger sutil só na 1ª pintura (cifras/escalas); re-render por busca não re-anima; respeita `prefers-reduced-motion`. Ver `PLANO-ui.md`. |
| **v0.35.0** | recurso | **Polimento de UI (Onda 3 · M8):** barra fininha de progresso do culto no topo da Apresentação (fração música atual/total) — "onde estamos" de relance. Ver `PLANO-ui.md`. |
| **v0.36.0** | recurso | **Polimento de UI (Onda 3 · M6):** skeleton de carregamento no "Atualizar do link" (rede). Player abre síncrono, então o skeleton fica no pull. **Fecha a Onda 3** e o polimento em ondas. Ver `PLANO-ui.md`. |
| **v0.36.1** | correção | **Limpeza pós-auditoria:** os `.mag` (lupa) nascem vazios e são pintados só pelo `icon()` — fecha a coerência da fonte única de ícones. Sem mudança visual. |
| **v0.37.0** | recurso | **Sincronizar ao abrir (auto-sync):** opção habilitável (desligada por padrão) que puxa o repertório da nuvem ao abrir o app — cifras **e escalas** — com pull silencioso, não-interativo e idempotente; mão única preservada. Ver `PLANO-repertorio-link.md`. |
| **v0.38.0** | recurso | **Auto-sync ao voltar pro app:** o pull silencioso também roda no `visibilitychange` (app volta ao foco), com throttle de 1 min pra não martelar a rede. Ver `PLANO-repertorio-link.md`. |
| **v0.39.0** | recurso | **Pull pelo commit atual:** lê o `louvai.json` pela API Contents do GitHub (não o link do Pages) — reflete a publicação na hora, sem o atraso do rebuild/CDN; fallback p/ link em rate-limit/host não-GitHub; mostra "nuvem vX · publicada há Y". Ver `PLANO-repertorio-link.md`. |
| **v0.40.0** | recurso | **Ordenar a lista de cifras:** folha "Ordenar por" com 3 modos — **Alfabética**, **Tocadas recentemente** e **Menos tocadas** (usa a recência da v0.24.0); preferência persiste. |
| **v0.40.1** | correção | **"Intro" não vira mais o artista ao colar:** rótulos de seção "pelados" (sem `[ ]` nem `:`) — `Intro`, `Introd.`, `Verso 1`… — encerram o cabeçalho do `parseImport` (lista `SECTION_WORDS_RE`, só na importação); `isSectionLine`/exibição intactas. |
| **v0.41.0** | recurso | **Sincronizar diz a contagem:** download → "Sincronizado: +2 músicas, +1 escala" (ou "Já está tudo sincronizado"); upload → "Publicado: 12 músicas e 3 escalas (cifras +1)". Plural pt-BR (`pl()`); `mergeEscala` passa a contar escalas atualizadas; auto-sync silencioso só fala com novidade. |
| **v0.42.0** | recurso | **Conferir o tom pelos acordes** (opcional, off por padrão): `detectKey`/`compareKey` ranqueiam as 24 tonalidades por pertencimento diatônico ponderado (tônica/dominante + cadência) e avisam "Tom informado X · provável Y" no ⚙ Ajustes; relativa/baixa confiança não alarmam. Melhora também o palpite de tom da importação. Ver `PLANO-validacao-tom.md`. |
| **v0.42.1** | correção | **Pós-validação adversarial:** corrige o alarme falso de tom em cifra terminando no IV/V (penalidade a acorde fora do diatônico + bônus do 1º acorde); re-pull idêntico não conta mais como "atualizada" (silêncio real do auto-sync); `compareKey` com tom inválido → `lowconf`; contraste do aviso no tema claro. |
| **v0.42.2** | correção | **Conferir tom:** `compareKey` valida o tom informado por inteiro (`^[A-G](#/b)?(m)?$`) — string-lixo que começa com nota vira `lowconf` em vez de ser lida como aquela nota. |
| **v0.43.0** | recurso | **Lista de músicas compacta:** card em 2 linhas (título · linha cinza com artista/recência/tags); altura ~74–100px → ~61px (cabem mais músicas). Pesquisa de densidade (Spotify/OnSong/Material). |
| **v0.43.1** | ajuste | **Tom no tile à esquerda, menor:** a pedido, o tom volta ao tile à esquerda do nome (forma de antes), só menor (46→38px); sai o chip à direita da v0.43.0. Compactação mantida (altura ~58px). |
| **v0.43.2** | ajuste | **Acessibilidade:** foco visível por teclado (`:focus-visible`) em botões/chips/cards (cards ativáveis por Enter/Espaço); alvo de toque da tag ≥44px; `--muted` mais claro no escuro (contraste). Fecha os itens de a11y da análise. |
| **v0.44.0** | recurso | **Tela cheia na Apresentação:** botão maximiza a cifra (esconde barra/cabeçalho) + Fullscreen API (Android/desktop; iOS graceful); sair pelo botão flutuante no canto. Navegar segue por virar-página/‹ ›. |
| **v0.44.1** | correção | **Data do culto realizado** = data da escala (sem data, usa o dia do clique); **importar "Intro: \<acordes\>"** não vira mais título/autor (`sectionChordLead` + traço neutro). |
| **v0.44.2** | organização | **Índice de seções** no topo do `<script>` (navegação por Ctrl+F). Fatia segura; o refactor completo (nomes/agrupamento) fica como frente dedicada. |
| **v0.45.0** | recurso | **Repositório já configurado por padrão:** o app **deriva o `repoUrl` do próprio endereço** (`new URL("louvai.json", location.href)`) — o membro abre o app hospedado e **puxa/sincroniza sem colar link** (funciona em qualquer fork, sem URL cravada). Link colado tem prioridade; auto-sync segue opt-in; campo pré-preenchido (transparência) e "campo = padrão" não congela a URL (fork-safe). `file://` sem padrão. |
| **v0.46.0** | recurso | **Ícone do app:** favicon na aba (SVG+PNG), ícone na tela inicial do **iOS** (apple-touch) e do **Android** (`manifest.webmanifest` mínimo, fork-safe `./`). Identidade violeta/near-black gerada (monograma "L" + nota; ver `PROMPT-icone.md`), em `louvai-icons/`. **Sem service worker** — instalável + offline 100% é o Inc.1 do PWA. |
| **v0.46.1** | ajuste | **Logo no cabeçalho do app:** o símbolo (monograma "L" + nota, violeta) vira um selo arredondado ao lado do wordmark "Louvai" na biblioteca — **SVG inline** (nítido, offline, sem depender de arquivo externo). Antes o ícone só aparecia na aba/tela inicial, não dentro do app. |
| **v0.47.0** | recurso | **Link da versão guia (YouTube) por música:** campo no editor; guardado na própria música (`song.ref`), então **sincroniza** no publicar/puxar/compartilhar/backup. Botão "▶ Versão guia" no ⚙ Ajustes (só com link válido). `safeUrl` aceita só http(s) — fecha XSS por href. |
| **v0.48.0** | recurso | **Observações da música (compartilhadas):** campo no editor (`song.notes`) pro que o ministério todo precisa saber ("começa só voz"; "o tom da guia ≠ o que tocamos"). **Sincroniza** como o link guia; aparece abaixo do título no player **e na Apresentação ao vivo**. `textContent` = sem XSS. |
| **v0.48.1** | ajuste | **Tela cheia com barra fininha:** em vez de esconder tudo, a Apresentação em tela cheia mantém uma barra ultra-fina (**Título · Tom · 2/5 + progresso**), sem botões (~70px→~34px). Tom consolidado na barra (a `.songhead` some). Desenho definido com apoio do design. |
| **v0.49.0** | recurso | **3 melhorias de uso ao vivo:** **dar o tom** (toca a tônica do tom atual via Web Audio), **compartilhar escala como texto** (WhatsApp — Tom · observações · link guia por música) e **duplicar** cifra/escala. |
| **v0.50.0** | recurso | **Pinça ajusta a fonte da cifra:** dois dedos sobre a cifra aumentam/diminuem a fonte sem abrir o ⚙ Ajustes (clamp 10–28, mesmo dos botões A−/A＋); gestos de 1 dedo intactos. De quebra, o **tamanho da fonte passa a persistir** (`settings.fontSize`, lembrado ao reabrir). `touch-action:pan-x pan-y` na cifra + fallback `gesturestart` no iOS. Hospedagem inalterada (sem PWA). |
| **v0.51.0** | recurso | **Escala como texto p/ WhatsApp com a equipe:** o "Copiar como texto" da escala passa a montar a mensagem completa do culto — **equipe agrupada por função** (`Vocal: A, B`), **cabeçalho** (data · hora · tipo), **momento** por música, **as duas observações** (do culto + fixa) e a **obs. geral da escala**. Emojis só nos títulos de seção; sem campo/storage novo. `escalaToText` reescrita + `teamByRole`. |
| **v0.51.1** | correção | **⚙ Ajustes da cifra não cobre mais a tela toda:** em tela baixa (barra do navegador/fonte grande) o `#playersheet` crescia até esconder o puxador/título e o backdrop — sem rolar nem fechar. Ganhou **teto de altura** (`max-height:86dvh`) + `.sheetctrls` **rolável** com puxador/título fixos (mesmo tratamento do `#sheet`). Só CSS; teste de regressão em 412×560. |
| **v0.51.2** | correção | **"Editar" recolhe o ⚙ Ajustes:** tocar Editar abria o editor com o painel de Ajustes ainda por cima (é `fixed`), tampando a cifra em edição. `#p-edit`/`#p-share` passaram a chamar `closePlayerSheet()` antes de abrir editor/compartilhar — de quebra conserta o **Enviar**, que abria o sheet de compartilhar atrás do painel. Sem storage/markup/CSS novo; regressão para os dois. |
| **v0.51.3** | correção | **A cifra abre no capotraste salvo:** música com capo abria no player como capo 0 (o capo só valia na Escala) — o capotraste só aparecia na edição. `openPlayer` passou a inicializar `capo = current.capo`: o ⚙ já vem no capo certo, a linha de info mostra "Capo 2 (forma em F)" e os acordes viram as formas com o capô. A Escala segue mandando pelo item. Uma linha + regressão. |
| **v0.52.0** | recurso | **Acordes ~20% maiores que a letra:** pedido de campo — o acorde tinha o mesmo tamanho da letra e sumia no texto. Agora é renderizado ~20% maior, **sem desalinhar**: escala visual (`transform:scale`, **não** `font-size`, que alargaria os caracteres e quebraria as colunas monoespaçadas), ancorada em `left bottom` (fixa a coluna, cresce só p/ cima). Modo Página, pinça e toque no acorde intactos; ajustável por `--chord-scale`. Validado adversarialmente com medição empírica (bordas byte-idênticas, paginação estável). |
| **v0.53.0** | recurso | **Salvar edição com escolha + salvar o tom transposto:** editar com mudança → folha **Sobrescrever / Salvar como nova** (título desambiguado "(Tom D)"/"(cópia)"); e transpor no player agora tem **"Salvar tom/capo"** no ⚙ (grava o tom no corpo — Sobrescrever ou nova). Honesto: *Sobrescrever* muda o tom em toda escala que herda o tom, e com capô a grafia enarmônica pode mudar (mesmo som). Só no player normal (na Apresentação o tom é do item; *salvar o tom na escala* fica p/ depois). `transposeBody` (gêmea do `renderCifra`), `songChanged`, `cloneSong` (usado no `dupSong`). Validado adversarialmente (força bruta na grafia + medição). |
| **v0.54.0** | recurso | **Tema Laranja + brilho dos acordes ajustável:** feedback de campo — o halo dos acordes vazava entre acordes empilhados (pior com o acorde maior da v0.52.0) e faltava um tema p/ pouca luz. Halo reduzido (14px→6px) + interruptor **"Brilho dos acordes"** no ⚙ (desliga; `settings.chordHalo`); e novo tema **Laranja** (fundo escuro + acento/acordes laranja, leitura fácil no palco). O botão de tema virou **seletor** (folha Escuro/Claro/Laranja). `.orange`, `applyTheme`/`openThemeSheet`, `--chord-halo-r`/`.no-halo`. |
| **v0.55.0** | correção | **Acordes empilhados não se sobrepõem + interruptor tira o chip:** medindo com Playwright, a "sobreposição do sombreamento" era o **chip de fundo** — o `inline-block` da v0.52.0 fez o chip herdar o line-height 1.85 (~33px), então acordes um embaixo do outro se encostavam (gap −5,5px). `line-height:1.1` no `.chord` encolhe o chip (gap +11,7px) e o interruptor "Brilho dos acordes" passa a remover **halo E chip** (`text-shadow/background:none`). O teste agora clica o botão real e mede a geometria. |
| **v0.56.0** | recurso | **Quebra de linha automática:** ao ampliar a cifra, linha longa não some mais pro lado — quebra em **blocos** que cabem, mantendo o visual de colunas (acorde por cima da letra); no Modo Página gera mais páginas, em rolagem mais linhas. Acorde nunca é cortado. Interruptor **"Quebrar linhas"** no ⚙ (padrão ligado). `rewrapBody` (pura, roda antes do `renderCifra` intacto) + `wrapCols` (mede colunas) + reusa `transposeBody`. Validado no Playwright (rolagem fonte 26 sem transbordo; Página 2→5). |

| **v0.57.0** | recurso | **O botão voltar do celular anda dentro do app:** apertar voltar fechava o Louvai (inclusive com o ⚙ aberto no meio do culto). Agora fecha a camada aberta — folha, diagrama de acorde ou tela cheia —, depois sai da cifra, depois volta pra lista, e **só sai do app na raiz**. Virar página/trocar de música/trocar de aba não viram histórico. Pilha de navegação no `history.state` + `popstate` como fonte única (`navOpen`/`navCloseTop`/`navRender`), enxertada no funil `openS`/`closeS` e no `show`. Desenho **validado adversarialmente** antes de codar (9 falhas achadas com protótipo medido). |

| **v0.58.0** | recurso | **Confirmação antes de sair do app:** na lista, o primeiro voltar não fecha mais o Louvai — avisa **"Toque voltar de novo para sair"** (padrão Android); o segundo sai de verdade. Entrada-guarda (`navArmExit`) armada só na raiz e **só depois de um gesto** (o Chrome ignora entradas criadas sem interação); ela **cede o lugar** ao abrir uma cifra, então não gasta um voltar a mais, e rearma ao voltar pra lista. |

| **v0.58.1** | correção | **O aviso de saída sumia depois de abrir uma cifra:** ao voltar da cifra pra lista, o voltar seguinte fechava o app sem avisar. A guarda nascia com o toque do usuário, mas era **substituída** ao abrir a cifra e **recriada dentro do `popstate`** — sem gesto, e o Chrome ignora entrada criada sem interação (headless não reproduz, por isso o teste da v0.58.0 passava). Agora as camadas empilham **por cima** da guarda e o voltar pela seta do app **para nela** em vez de consumi-la em silêncio. |

| **v0.58.2** | recurso | **Aviso de saída com destaque:** fechar o app é ação forte demais para um toast — o primeiro voltar na lista passa a abrir um **diálogo central** (fundo escurecido, "Sair do Louvai?", botão **"Continuar no app"**). O botão rearma a proteção **com gesto real**; o diálogo **não empilha histórico**, então o segundo voltar sai normalmente. `role="dialog"`/foco no botão, cores por token nos 3 temas. |

| **v0.58.3** | correção | **Abrir o app e voltar na hora agora também avisa:** sem nenhum toque não havia proteção (o Chrome ignora entrada de histórico criada sem interação). Passa a usar o **`CloseWatcher`** — o "watcher grátis" do documento intercepta o voltar do Android **sem exigir gesto** —, com a entrada-guarda como fallback onde ele não existe. Desarmado fora da lista, para o voltar seguir sendo navegação dentro do app. |

| **v0.59.0** | recurso | **Excluir cifra e escala pela lista:** antes só dava pra excluir entrando no **editor** (ou pela folha Compartilhar, que abria o editor por baixo dos panos). Agora **deslizar o card** revela **Duplicar · Excluir**, com **confirmação em diálogo do app** (diz em quais escalas a cifra está; na escala, que as cifras não vão junto) e **DESFAZER** no toast. O **voltar do celular cancela** (a confirmação é camada da pilha, ao contrário do diálogo de saída). `touch-action:pan-y` preserva a rolagem; **toque e segure** é o caminho sem gesto. Corrige de quebra o cancelar que largava a pessoa dentro do editor. |

| **v0.60.0** | recurso | **A exclusão passa a valer para a equipe:** antes, excluir e sincronizar **trazia a música de volta** (o merge é união pura). Agora a exclusão deixa uma **lápide** enxuta `{id,k,at}` (~40 bytes) que viaja no snapshot — o objeto é **apagado de verdade** do `louvai.json`, sem registro morto. No sync a marca vence por carimbo de tempo (item **editado depois** sobrevive); **importar arquivo/link vence sempre** (gesto explícito). Poda de 180 dias + teto de 500 p/ não inchar o arquivo; o DESFAZER retira a marca junto. |

| **v0.61.0** | recurso+correção | **Tirar a música da ordem do culto deslizando:** dentro da escala, o mesmo gesto da lista — deslizou, **Tirar** —, com confirmação que tranquiliza (*a cifra continua no repertório*) e DESFAZER que devolve na **mesma posição**. Antes era preciso abrir o editor. **Correções achadas no caminho:** o aviso de saída sumia em **notebook com touchscreen** (o app se achava celular por `maxTouchPoints>0` e confiava no CloseWatcher, que no desktop não intercepta o voltar) — agora o sinal é o **ponteiro grosso**; e o deslize morria quando havia **texto selecionado** (o navegador iniciava arrasto nativo e cancelava o ponteiro). |

| **v0.62.0** | correção+recurso | **A Apresentação não se desfaz mais ao voltar do editor:** mexer na cifra pelo ⚙ no meio do culto e voltar matava o contexto da escala — a barra virava a do player comum e o "livro" parava de trocar de música. `playerCtxFor(id)` devolve o contexto do culto no *Cancelar* e no *Salvar* (música nova segue abrindo avulsa). **E o logo virou botão:** leva à lista de cifras, limpando busca e tag — antes só selecionava o texto no celular. |

| **v0.62.1** | correção | **Tela cheia não cai mais ao trocar de música:** no "livro" (última página → próxima música), o app saía do modo imersivo. Trocar de música reabre a MESMA tela, e o `navOpen` tratava isso como *voltar até a tela*, consumindo a camada da tela cheia. Agora reabrir a tela atual não mexe na pilha — e o voltar do celular segue fechando a tela cheia primeiro. |

| **v0.63.0** | recurso | **Topo mais limpo:** o botão de **importar arquivo** saiu — era a MESMA ação da folha Repertório (*Restaurar de um arquivo*), e ainda com ícone contraditório (download no topo × upload na folha). O topo fica com dois botões, um por assunto (aparência e dados), e a folha passa a seguir a frequência de uso: **nuvem primeiro**, importar/restaurar por último. |

| **v0.64.0** | recurso | **Puxar a lista para baixo atualiza:** o líder publica, o membro puxa e recebe — sem menu nenhum (`overscroll-behavior-y:contain` desliga o recarregar nativo do Chrome Android, que roubaria o gesto). E **sincronizar ao abrir passa a nascer ligado** (era opt-in escondido na folha da nuvem; quem desligou de propósito continua desligado). O caminho manual caiu para 2 toques: o 1º item da folha Repertório já baixa. |

| **v0.65.0** | recurso | **"Usar as da nuvem" no conflito de título:** quem sincronizava num aparelho com cifras próprias só podia *manter as minhas* ou *ficar com as duas* — faltava **adotar a da equipe**. A nova saída troca a cifra (id incluso, senão o conflito volta todo sincronismo), **mostra antes** quantas cifras e escalas mudam, remapeia as escalas deste aparelho e oferece **DESFAZER**. Não toca no que só existe aqui e **não cria lápide** (adoção local ≠ exclusão a propagar). |

| **v0.66.0** | recurso | **"Substituir tudo pelo da nuvem":** dois aparelhos da equipe com contagens diferentes (67 × 70) não se resolvem mesclando — mescla soma. O botão (Repertório ▸ Nuvem) faz o aparelho virar **cópia fiel** do snapshot publicado, adotando também as marcas de exclusão. A confirmação é o **diagnóstico**: diz quantas cifras ficam, quantas você tem hoje e **nomeia** o que só existe ali. Não cria lápide (espelhar é decisão local) e tem **DESFAZER**. |

| **v0.67.0** | recurso | **Uma ação, um nome** (*Atualizar repertório* nas três portas: folha, nuvem e gesto) e o app passa a **dizer o que a equipe ainda não tem**. Mesclar é mão única: cifra criada aqui — ou editada depois da última publicação — ficava parada no aparelho. Ao fim do sincronismo **pedido**, o aviso lista o que ficou para trás e oferece **Publicar para a equipe** (com token) ou **Enviar ao líder** (envelope só com o que falta). O automático continua silencioso. |

| **v0.67.1** | correção | **O puxador do gesto aparecia atrás da barra do topo** (`z-index` 29 contra 30, ancorado em `top:0`). Agora nasce **abaixo** da barra — medindo o rodapé dela na hora, porque a altura muda com a área de segurança — e **acima** no empilhamento. Regressão verificada por medição (geometria + camadas). |

| **v0.67.2** | correção | **No celular, o diagrama do acorde fechava no mesmo toque que o abria** (desde a v0.25.0; no computador funcionava). O *click* que o celular gera depois do toque caía no fundo recém-mostrado e o fechava. Agora o fundo só fecha se o toque começou nele. Achado na validação do plano de posições e confirmado no aparelho; regressão com **toque real**, não clique de mouse. |

| **v0.68.0** | recurso | **O diagrama lê a cifra brasileira** (Inc. 1 do `PLANO-posicoes-acorde.md`): `C9` = nona adicionada, `4` = suspenso, `7+` = 7M, `°` = tétrade. Os 566 acordes sem diagrama e os ~245 com o diagrama de outro acorde (o `G4` saía Sol maior) foram resolvidos: **todo acorde do repertório tem pegada**. 504 formas novas conferidas por nota e por regra de tocabilidade; forma aberta achada pelo acorde, não pela grafia. Detecção de tom protegida: só 2 músicas mudam, ambas para melhor. |

| **v0.68.1** | correção | **Voltar morto ao sair da tela cheia pelo sistema** (voltar do Android/Esc com o diagrama aberto): a entrada da tela cheia ficava presa embaixo do diagrama e o 2º voltar não fazia nada; agora ela sai sozinha quando volta ao topo. **Publicação:** o deploy da v0.68.0 falhou no GitHub, e as actions do workflow (em Node 20, descontinuado) foram atualizadas para as versões atuais. `package-lock` alinhado com o app. |

| **v0.69.0** | recurso | **Várias posições por acorde** (Inc. 2 do `PLANO-posicoes-acorde.md`): setas, deslize e teclado no diagrama, com rótulo de cada posição (simplificada de 4 cordas no F/Bm, forma aberta do F7M, outra leitura do A2/C°); folha **"Todas as posições"** com "Usar esta"; e o app **lembra a posição** escolhida (★, ajuste e "Esquecer" no ⚙, só no aparelho). Popover ao lado do acorde na tela deitada, grade com contraste ≥ 3:1. Fundo e botões agem quando o dedo sobe (o click era engolido depois de um deslize rápido). |

| **v0.70.0** | recurso | **O acorde com barra toca o baixo** (Inc. 3, encerra o `PLANO-posicoes-acorde.md`): formas cadastradas dos mais tocados (`E/G# 4x2100`, `A/C# x42220`, `F/A x03211`…) e busca do baixo em volta de cada posição para os demais. Os 47 acordes com barra do repertório (692 ocorrências) tocam o baixo; quando não há forma possível, o diagrama avisa "sem o baixo". |

| **v0.71.0** | recurso | **Prévia da próxima página** (`PLANO-virada-antecipada.md`): no Modo Página, o fim da página mostra os versos que abrem a seguinte, e dá para virar enquanto eles são cantados, sem acertar o instante. Até 2 versos e no máximo 20% da página; tocar na faixa sempre avança; ajuste no ⚙ Leitura (ligado). |

| **v0.72.0** | recurso | **Apagar todo o repertório** (cifras e escalas) pela folha Repertório: baixa um backup completo antes, tem DESFAZER e só sai da equipe quando o líder publica. **Correção junto:** restaurar um backup do que foi excluído agora chega à equipe (a marca de exclusão dos outros celulares barrava). |

> O detalhamento de cada versão está em `CHANGELOG.md`.

---

## 3. Onde o app está hoje (resumo de capacidades)

- **Repertório:** criar/editar cifras e **excluir deslizando o card** (confirmação + desfazer), busca, tags; importar colando do
  Cifra Club; importar/exportar arquivos; backup do repertório inteiro. Importação
  deduplica por `id` e **avisa antes de mesclar** quando o título repete com `id`
  diferente (manter as minhas / cópias / cancelar).
- **Player:** **barra de uma linha** (`← · Título · ☰ · ⚙`) que prioriza a cifra;
  transposição (subir/abaixar, no ⚙ Ajustes) com **grafia fiel ao tom** — preserva o
  que foi escrito e, ao transpor, escolhe ♯/♭ sozinho pelo tom (Bb nunca vira A#),
  capo (a cifra **abre no capotraste salvo** — o capo aparece na exibição, junto de artista/Tom),
  tamanho de fonte (**ajustável por pinça** e lembrado entre sessões), modo escuro/claro, só letra, ocultar tabs, **modos de
  leitura** (rolagem com auto-scroll opcional **ou** página, com **prévia da próxima página**), navegação por
  estrutura (☰), **diagrama de acorde ao tocar no acorde** (pegada no violão, capo-aware)
  e tela sempre acesa (Wake Lock). Cada cifra pode ter **link da versão guia** (YouTube) e
  **observações da música** — ambos **sincronizam** com a equipe (no player; as observações também
  aparecem na Apresentação).
- **Escalas:** montar o culto (músicas + itens), tom por escala, equipe, tempo
  total, **"Culto realizado"** (confirma a escala → alimenta a recência "última vez que
  tocamos" nas cifras), modo Apresentar (música a música no tom do culto, com **barra compacta**
  que dá mais cifra na tela, **virar página como um livro** entre as músicas e **tela cheia** com
  barra fina (Título · Tom · posição)), compartilhar — por arquivo, link ou **como texto pro
  WhatsApp** (a equipe escalada agrupada por função, cabeçalho do culto, momento e observações).
- **Compartilhar:** por **arquivo `.json`** (cifra, escala ou repertório), por **link
  auto-importável** (`…/#imp=…`, sem servidor — a pessoa toca e o app oferece importar) e por
  **"Atualizar do link"** (puxa um snapshot `louvai.json` com cifras + escalas publicado no
  GitHub Pages e mescla — ótimo pra celular novo / refresh da equipe) e por **"Publicar na
  nuvem"** (o líder escreve o `louvai.json` direto do celular, via token fino do GitHub).
- **Ícone próprio:** favicon na aba + ícone na tela inicial (iOS/Android, via `manifest.webmanifest`);
  no app, o logo aparece no cabeçalho da biblioteca. *(Instalável + offline 100% = PWA, próximo passo.)*
- **Offline:** tudo salvo no aparelho (localStorage); funciona sem internet. **Rede de
  segurança do backup:** registra a data do último backup, avisa quando há mudanças não
  salvas (pontinho no ↥ + lembrete ao abrir) e tem "Restaurar de um arquivo" claro.
- **Robustez e acessibilidade:** importação à prova de arquivo malformado (sem XSS,
  sem travar a lista); botões com nome em leitor de tela, toggles com estado, respeito
  ao "Reduzir movimento" e alvos de toque grandes para o palco.

---

## 4. Próximos passos (para as próximas sessões)

Backlog organizado por tema. A **ordem sugerida** está logo abaixo.

### Tema F — Interface
- [x] **Redesign visual moderno** *(entregue nas v0.10.0–v0.13.0, 4 fases — ver
  `PLANO-redesign-ui.md`)*: paleta near-black + acento violeta, Inter na UI,
  bottom nav + FAB único, player de palco com sheet Ajustes, vidro fosco e
  microinterações. **Aprovação visual do dono concluída (2026-06-26)** nas telas reais (celular).
- [x] **Polimento "cara de app pronto"** (`PLANO-ui.md`, em ondas) — **concluído (v0.28.0→v0.36.1)**:
  **Onda 1** (v0.28.0 — tokens, Tom em destaque, toast tipado, vazios, acorde no claro, ícone do
  Backup); **Onda 2** (v0.29.0 — ícones SVG inline unificados via `ICONS`/`icon()`); **Onda 3**
  (M2 seções do ⚙ Ajustes · M4 linguagem de card · M5 `#reposheet` em cartões · M3 arrastar p/
  fechar · M7 entrada da lista · M8 progresso na Apresentação · M6 skeleton de carregamento).
  **Validação visual no celular concluída (2026-06-26)** (palco, dark/light).
- [x] **Botão "voltar" do celular navega dentro do app** (`PLANO-botao-voltar.md`) — **entregue na
  v0.57.0**: fecha a folha aberta → sai da cifra → volta pra lista, saindo do app só na raiz; cobre
  também o diagrama de acorde e a tela cheia. Pilha no `history.state` + `popstate` como fonte única,
  enxertada no funil `openS`/`closeS`. Desenho validado adversarialmente antes de codar (9 falhas).
  **Casa com o PWA** (em standalone o voltar é a única saída).

### Tema A — Segurança dos dados
- [ ] **PWA instalável de verdade** (100% offline inclusive fontes;
  destrava o compartilhar nativo no desktop, e "Abrir com Louvai" pra importar
  arquivo em 1 toque). **Decisão registrada:** a migração para PWA **encerra a regra
  "arquivo único"** — a partir dela o critério passa a ser **qualidade de software e
  organização do repositório** (multi-arquivo ok), mantendo offline-first/vanilla/sem
  build/sem backend. Detalhe no `CLAUDE.md` (seção "Horizonte"). Antes do PWA, seguimos
  refinando em arquivo único.
  *(O **ícone do app** já saiu na v0.46.0 — favicon + tela inicial iOS/Android + `manifest.webmanifest`
  mínimo; falta só o **service worker** pro offline/instalável. Ver `PLANO-pwa.md` (Inc.1).)*
- [x] **Backup com rede de segurança:** data do último backup, "há mudanças desde então",
  lembrete ativo (pontinho no ↥ + toast ao abrir quando atrasado) e "Restaurar de um
  arquivo" claro. *(entregue na v0.23.0 — backup local; nuvem é fase online)*
- [x] **Apagar todo o repertório** de uma vez, com backup baixado antes e DESFAZER. *(entregue na v0.72.0)*
- [ ] **Migrar de localStorage para IndexedDB** (mais espaço e robustez).

### Tema B — Uso ao vivo / palco
- [x] **Wake Lock:** manter a tela acesa durante o player. *(entregue na v0.8.0)*
- [x] **Modos de leitura no player** *(concluído — ver `PLANO-modos-leitura.md`)*:
  - [x] **Auto-scroll opcional** no modo rolagem (oculto por padrão; liga no ⚙
    Ajustes). *(Incremento 1 — entregue na v0.14.0)*
  - [x] **Modo Página** (paginação horizontal: deslizar ou tocar nas laterais),
    fatiamento medido no DOM, unidades atômicas (acorde+letra). *(Incremento 2 —
    entregue na v0.15.0)*
- [x] **Apresentação enxuta:** barra compacta (controles + título num topo fino),
  mais cifra na tela ao vivo. *(entregue nas v0.18.0–v0.18.1; Tom no ⚙ Ajustes)*
- [x] **"Livro" entre músicas:** virar a última página passa pra próxima música;
  voltar retoma a última página da anterior. *(entregue na v0.19.0)*
- [x] **Ajustar a fonte com pinça** (2 dedos sobre a cifra, sem ir ao ⚙ Ajustes) + tamanho da fonte
  **persistido** entre sessões. *(entregue na v0.50.0)*
- [x] **Prévia da próxima página** (`PLANO-virada-antecipada.md`): virar a página sem acertar o instante.
  *(entregue na v0.71.0 — falta a avaliação do ministério tocando)*
- [ ] **Auto-scroll mais esperto:** lembrar velocidade por música; pausar ao tocar a tela.
- [ ] **Tela acompanhar o canto pelo microfone** — **estudado e arquivado (decisão 2026-12-30).** Funciona no
  computador, mas o celular provavelmente não dá conta e a ministração confunde o app. Retomar só depois do
  PWA. O **pedal Bluetooth** também fica de fora por enquanto (distante da realidade do ministério). Números,
  protótipo e propostas inspiradas em outros apps em `ANALISE-escuta-ao-vivo.md` (a prévia da próxima
  página saiu de lá).
- [x] **Modo tela cheia** de apresentação — maximiza a cifra (Fullscreen API) + barra fina
  (Título · Tom · posição). *(entregue na v0.44.0; barra fina na v0.48.1)* — a ☰ estrutura na barra
  compacta **não** foi incluída (fica como evolução, se fizer falta).

### Tema C — Qualidade da cifra
- [x] **Preservar a grafia original** dos acordes (Bb continua Bb até transpor).
  *(entregue na v0.16.0 — correção na fonte da verdade `transposeNote`)*
- [x] **Grafia inteligente ao transpor** (sustenido/bemol conforme o tom de destino).
  *(entregue na v0.17.0 — transposição que preserva o intervalo; botão ♯/♭ removido)*
- [x] **Diagramas de acorde** (pegada) ao tocar no acorde. *(entregue na v0.25.0 — híbrido
  curado + motor de pestanas; capo-aware; validado por notas — ver `PLANO-diagramas-acorde.md`)*
  - [x] *Evoluções:* **posições, leitura e baixo** — `PLANO-posicoes-acorde.md` (validado em
    2026-12-05), **concluído (v0.67.2→v0.70.0)**. ✅ Pré-requisito (v0.67.2): o diagrama fechava no
    mesmo toque no celular. ✅ **Inc. 1 (v0.68.0):** ler a cifra como a cifra brasileira escreve (nona
    adicionada, `4` = sus4, `7+` = 7M…) e desenhar o que faltava — todo acorde do repertório tem pegada.
    ✅ **Inc. 2 (v0.69.0):** várias posições no popover + folha "Todas as posições" + lembrar a escolha.
    ✅ **Inc. 3 (v0.70.0):** o baixo do acorde com barra (os 47 do repertório tocam o baixo).
  - [ ] *Ainda em aberto:* cavaco/ukulele e afinações alternativas.
- [ ] **Resolver o modelo de capotraste** (cifra do Cifra Club já vem nas formas com capo).

### Tema D — Repertório e escalas
- [x] **"Última vez que tocamos"** (derivado das escalas **confirmadas** — "Culto realizado").
  *(entregue na v0.24.0 — recência na lista e no seletor; só conta culto confirmado)*
- [x] **Ordenar por menos tocadas / mais recentes** (usa a recência da v0.24.0). *(entregue na v0.40.0 — folha "Ordenar por", 3 modos)*
- [x] **Duplicar** cifra/escala *(entregue na v0.49.0)*; **modelos de culto** ainda aberto.
- [x] **Dar o tom** (referência sonora da tônica do tom atual, Web Audio) *(entregue na v0.49.0)*.
- [x] **Link da versão guia (YouTube)** por música — sincronizado (`song.ref`). *(entregue na v0.47.0)*
- [x] **Observações da música** (compartilhadas, `song.notes`) — sincroniza; no player e na Apresentação. *(entregue na v0.48.0)*
- [x] **Excluir cifra e escala pela lista** (`PLANO-excluir.md`) — **concluído**. Inc. 1 (v0.59.0):
  deslizar o card revela **Duplicar · Excluir**, confirmação em **diálogo do app** (diz em quantas
  escalas a cifra está), **Desfazer** no toast e o voltar do celular cancelando. Inc. 2 (v0.60.0):
  **lápides** `{id,k,at}` no snapshot — a exclusão **não volta no sincronizar** e **se propaga** para
  a equipe, com o objeto apagado de verdade (poda de 180 dias + teto de 500). Inc. 3 (v0.61.0):
  **tirar a música da ordem do culto** pelo mesmo deslize, dentro da escala.
- [ ] **Campos extras na música:** BPM, tema/categoria, andamento.
- [ ] **Itens não-musicais no modo Apresentar** (mostrar o card de aviso/oração na sequência).

### Tema E — Importar e compartilhar (sem servidor)
- [x] **Compartilhar por link auto-importável** (`…/#imp=…`, dados gzipados no fragmento,
  sem backend; recebe tocando o link, com confirmação). *(entregue na v0.21.0 — ver
  `PLANO-compartilhar-link.md`)*. **Hospedado no GitHub Pages e validado em campo (2026-06-26).**
- [ ] **Transferência por QR Code** entre celulares — **despriorizado (decisão 2026-06-19).**
  Com o app **hospedado + nuvem**, o QR de *link* rende pouco **online** (a nuvem já sincroniza) e ainda
  **exige internet** pra abrir o app na 1ª vez. O valor real seria **offline + broadcast** (vários
  escaneiam de uma vez, sem pareamento, iPhone↔Android), e **só pra a estrutura da escala** (ordem · tom
  por música · momentos) — cifras inteiras **não cabem** no limite do QR (~2–3 KB) e exigem que a equipe
  já tenha o repertório no aparelho. Para "abrir **sem internet**", o investimento certo é o **PWA**, não
  o QR (o `.json` por arquivo e o link `#imp=` já cobrem boa parte da transferência offline). Fica como
  opção futura *targeted*, só se a dor offline aparecer.
- [x] **Repositório já configurado por padrão** (combinado em 2026-06-19) — o app **deriva o `repoUrl`
  do próprio endereço** (`new URL("louvai.json", location.href)`) quando o membro não colou link: abre o
  app hospedado e já puxa/sincroniza **sem colar nada**; link explícito tem prioridade; auto-sync segue
  opt-in; `file://` sem padrão (só teste local). *(entregue na v0.45.0 — `deriveRepoUrl`/`defaultRepoUrl`/
  `effectiveRepoUrl`/`repoUrlFromField`; folha pré-preenchida sem congelar a URL, fork-safe.)*
- [x] **Importar de URL (repertório + escalas)** — `pullRepo`+`importJSON` de um snapshot
  `louvai.json` hospedado (GitHub Pages, CORS ok; o Drive não serve). Mão única (líder publica,
  equipe puxa). *(entregue na v0.26.0 — ver `PLANO-repertorio-link.md`)*
- [x] **Publicar na nuvem do celular** — o líder escreve o `louvai.json` direto via API do
  GitHub (token fino, só no aparelho); 1ª publicação cria o arquivo; **diff +/− cifras com
  confirmação** (e **"ver detalhes"** com os nomes) antes de escrever (rede de segurança).
  *(entregue na v0.27.0–v0.27.2 — ver `PLANO-publicar-nuvem.md`)*
  - [ ] *Evolução (fase online):* sync de duas vias com login/OAuth e merge de conflito real.
- [x] **Compartilhar escala como texto formatado** para WhatsApp (além do `.json`). *(v0.49.0 — Tom ·
  observações · link guia; ampliado na v0.51.0 com a **equipe escalada** agrupada por função, **cabeçalho**
  do culto, **momento** por música, **as duas observações** e a **obs. geral da escala** — ver `PLANO-escala-texto.md`)*
- [ ] **Refinar o colar** com mais exemplos reais; **exportar para ChordPro**.

### Fase futura — Online
- [ ] Sincronização/escala compartilhada, notificações, indisponibilidade da equipe,
  chat — tudo que exige servidor. Planejar só depois de fechar o offline.

---

## 5. Ordem sugerida para a próxima sessão

1. ✅ **Hospedar o app + validar o link em campo** (tarefa do dono) — **concluído (2026-06-26)**:
   app publicado no GitHub Pages e o link validado em campo. Desde a v0.45.0 o membro puxa o
   repertório **sem colar link** (o `repoUrl` é derivado do endereço; é só abrir e tocar "Atualizar").
2. ✅ **Validação visual no celular** (dark e light) — **concluída (2026-06-26)**: o redesign, o
   **Modo Página** e a **barra compacta da Apresentação** conferidos na tela real. O app (v0.49.0)
   está **em teste de uso pelo ministério** (feedback de campo pode pautar ajustes).
3. **PWA instalável** — fecha o **offline 100%** do app hospedado (manifest + service worker; **abre sem
   internet**) e destrava "Abrir com Louvai" pra importar arquivo em 1 toque. **Encerra a regra
   "arquivo único"** (ver `CLAUDE.md`, seção "Horizonte"). **É o investimento certo pro offline** —
   maior ganho que o QR (decisão 2026-06-19).
4. ✅ **Ordenar a lista de cifras** (v0.40.0). O **QR Code** foi **despriorizado** (decisão 2026-06-19):
   rende pouco online; o caso útil é offline e só pra a **estrutura da escala** — opção futura *targeted*
   (ver Tema E).

> ✅ **Modos de leitura no player** (auto-scroll opcional + Modo Página) concluídos
> nas v0.14.0–v0.15.0 — ver `PLANO-modos-leitura.md`.
> ✅ **Grafia dos acordes** (preservar original + grafia fiel ao tom ao transpor)
> concluída nas v0.16.0–v0.17.0.
> ✅ **Apresentação enxuta** (barra compacta + Tom no Ajustes) concluída nas
> v0.18.0–v0.18.1; **"livro"** (virar página troca de música) na v0.19.0.
> ✅ **Compartilhar por link** (auto-importável, sem servidor) concluído na v0.21.0 —
> ver `PLANO-compartilhar-link.md` (resta a tarefa operacional de hospedar). A v0.21.1
> ajustou o **aviso de link longo** (apps de mensagem cortam a URL → mandar o arquivo).
> ✅ **Aviso de título duplicado** ao importar na v0.22.0; **backup com rede de
> segurança** (data, "mudanças desde então", lembrete, restaurar claro) na v0.23.0;
> **"última vez que tocamos"** (recência via escalas confirmadas) na v0.24.0;
> **diagramas de acorde** (pegada ao tocar, híbrido curado+motor) na v0.25.0 — fecha o Tema C;
> **repertório + escalas por link** (pull de um snapshot do GitHub Pages) na v0.26.0;
> **publicar na nuvem** (escrever o snapshot do celular via token do GitHub) na v0.27.0,
> com **diff +/− e confirmação** ao publicar na v0.27.1 (e **"ver detalhes"** com os nomes na v0.27.2);
> **sincronizar ao abrir** (auto-sync habilitável, pull silencioso de cifras+escalas) na v0.37.0,
> estendido para **puxar também ao voltar pro app** (visibilitychange, com throttle) na v0.38.0,
> e o pull passou a ler o **commit atual** (API Contents, sem o atraso do GitHub Pages) na v0.39.0;
> **repositório já configurado por padrão** (o `repoUrl` é **derivado do endereço do app** — membro
> puxa/sincroniza sem colar link) na v0.45.0.
> ✅ **Polimento de UI em ondas** (`PLANO-ui.md`) **concluído** (v0.28.0→v0.36.1): Onda 1 (tokens,
> Tom, toast, vazios, acorde no claro), Onda 2 (ícones SVG inline via `ICONS`/`icon()`) e Onda 3
> (seções do ⚙ Ajustes, linguagem de card unificada, `#reposheet` em cartões, arrastar p/ fechar,
> entrada da lista, progresso na Apresentação, skeleton de carregamento). Auditado planejado×entregue.
> **Falta só a validação visual no celular** (palco, dark/light).

---

## 6. Como retomar na próxima sessão

**No Claude Code (terminal) — recomendado:**
1. Abra a pasta do projeto (o git já vem dentro).
2. `npm install` → `npm run test:install` (baixa o Chromium, uma vez).
3. Rode `claude` na pasta do projeto. Ele lê o `CLAUDE.md`, o `CHANGELOG.md` e
   este roteiro automaticamente.
4. Peça: "vamos continuar do redesign" (ou outro item da seção 4).
5. A cada incremento: `npm test` → atualizar CHANGELOG → subir `APP_VERSION` →
   `git commit` + `git tag`.

**No chat (claude.ai):** reenvie o zip mais recente e diga de onde continuar.

O ritual de versão é o mesmo nos dois: CHANGELOG → `APP_VERSION` → commit + tag →
sincronizar o `index.html` (distribuição pelo GitHub Pages).

*Última atualização deste roteiro: v0.72.0.*
