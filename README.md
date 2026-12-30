# 🎸 Louvai

Cifras e escalas pro **ministério de louvor** — no celular, **offline**, sem conta e sem servidor.

> Até a v0.8.0 o projeto se chamava **Levita**. Arquivos `.json` exportados
> pelo nome antigo continuam importando normalmente.

## O que faz
Organiza o **repertório**, monta a **escala do culto** e mostra a **cifra no palco** —
tudo guardado no próprio aparelho. É um **único arquivo HTML** (`louvai.html`), sem build
e sem backend: abre no navegador do celular/tablet e compartilha por arquivo ou link.

## Principais recursos

- **🎤 No palco** — player numa barra só (prioriza a cifra), transposição com **grafia
  fiel ao tom** (Bb nunca vira A#, mesmo em acorde emprestado), **modo página** (com **prévia
  da próxima página**, para virar sem acertar o instante) ou rolagem com **auto-scroll**, **diagramas de acorde** ao tocar no acorde (mostra a forma com capô e lê a
  cifra brasileira: C9 sem sétima, G4 suspenso, 7+ = 7M — todo acorde do repertório tem diagrama),
  com **várias posições** (setas ou deslize; a simplificada de 4 cordas do F e do Bm, a forma aberta
  do F7M), a folha **"Todas as posições"**, a **posição que você prefere lembrada** no aparelho e
  o **baixo do acorde com barra** no desenho (E/G# `4x2100`, A/C# `x42220`),
  **acordes ~20% maiores** que a letra (mais fáceis de ver, sem desalinhar),
  **3 temas** (escuro, claro e **laranja** p/ pouca luz) com **brilho dos acordes** ajustável,
  **quebra de linha automática** ao ampliar (a cifra não some pro lado; vira mais páginas/linhas),
  navegação pela **estrutura** da música, **ajuste da fonte por pinça** (dois dedos, sem abrir
  menu; o tamanho fica lembrado) e **tela sempre acesa** (Wake Lock).
- **📚 Repertório** — busca e tags, criar/editar/excluir com **escolha ao salvar** (sobrescrever ou
  **salvar como nova** — ex.: a mesma música em outro tom), **importar colando do Cifra Club**,
  **"última vez que tocamos"** e **ordenar** por alfabética / recentes / **menos tocadas**
  (dá vez ao que está esquecido) e **excluir deslizando o card** na lista (com confirmação que diz
  em quais escalas a cifra está — e **Desfazer** logo depois); a exclusão **não volta no sincronizar**
  e some para a equipe quando o líder publica. Para recomeçar, **"Apagar todo o repertório"** baixa um
  backup antes. Importar **avisa antes de duplicar** título repetido — e deixa escolher: manter as minhas, **usar as da nuvem** ou ficar com as duas.
  **Link da versão guia** (YouTube) por música, que **sincroniza** com a equipe.
  E **observações da música** (cues de arranjo: "começa só voz", "tom da guia ≠ o que tocamos") que também sincronizam.
- **📅 Escalas / setlists** — ordem do culto (**deslize a música para tirar da escala**, com desfazer),
  tom por escala, equipe e tempo total;
  **"Culto realizado"** alimenta a recência; **modo Apresentar** com barra compacta,
  **tela cheia** e **virar de página como um livro** entre as músicas. Dá pra **mandar a
  escala como texto no WhatsApp** — com a **equipe escalada**, momentos e observações.
- **☁️ Compartilhar & nuvem** — por **arquivo `.json`**, por **link auto-importável**
  (a pessoa toca o link e o app oferece importar, sem servidor) e por **"Repertório na
  nuvem"**: o líder publica um snapshot e a equipe **puxa de um link** — **puxando a lista para
  baixo** ou com **sincronizar ao abrir** (ligado por padrão), e **sem backend**. Aparelho fora de
  sincronia tem **"substituir tudo pelo da nuvem"**, que mostra antes o que só existe ali. E ao
  atualizar, o app **avisa o que a equipe ainda não tem** — com "publicar" (líder) ou "enviar ao líder".
- **🔒 Confiável** — **100% offline** (dados só no aparelho), **backup com lembrete**,
  conferência opcional do **tom pelos acordes**, importação à prova de arquivo malformado
  (sem XSS) e **acessível** (foco por teclado, contraste no escuro, alvos de toque grandes).

*Detalhe de cada recurso, versão a versão, no [`CHANGELOG.md`](CHANGELOG.md) — versão atual **v0.72.0**.*

## Usar
Abra `louvai.html` no navegador. No celular, use **"Adicionar à Tela de Início"** — desde a
v0.46.0 ele instala com o **ícone do Louvai** (na aba do navegador e na tela inicial).

## Publicar (hospedar)
Hospedar dá uma **URL fixa** ao app, e aí o **link de importação** (`…/#imp=…`) vira
tocável entre celulares. É **hospedagem estática** (o GitHub só entrega o arquivo
quando alguém abre o endereço) — **não é backend**: os dados das pessoas continuam
só no aparelho; o que fica público é o **código** do app (já era compartilhável). O
link é montado no celular e enviado direto (WhatsApp); o servidor nunca vê os dados.

**GitHub Pages via Action (deploy automático):** o código-fonte (`louvai.html`) fica no
repositório e, **a cada push, o GitHub gera o `index.html`** e publica no Pages — não se sobe o
`index.html` à mão.
1. Crie um repositório **público** chamado `louvai` e suba o projeto (a URL vira
   `usuario.github.io/louvai/`).
2. **Settings → Pages → Source = GitHub Actions** (o workflow `.github/workflows/deploy.yml` já
   vem no projeto e cuida do resto: copia `louvai.html`→`index.html` + assets e publica).
3. No celular: abra a URL → **"Adicionar à Tela de Início"**. Ao gerar **"Enviar link"** numa
   escala, o app já produz `…github.io/louvai/#imp=…` (a base vem da própria URL).

**Publicar uma versão:** `npm run deploy` (ou `git push origin main`). A Action gera o `index.html`
a partir do `louvai.html` e atualiza o Pages em ~1–2 min — todos pegam a versão nova ao reabrir.

**Alternativa manual (sem git):** suba o `louvai.html` **renomeado como `index.html`** pela web
(*Add file → Upload files*) com *Pages → Source = Deploy from a branch*; ou arraste o `index.html`
em **Netlify Drop** (<https://app.netlify.com/drop>).

> **Offline (honesto):** sem *service worker*, o 1º acesso (e checar atualização)
> pede internet; depois o navegador costuma cachear. Offline 100% garantido +
> instalável "de verdade" é o **próximo passo** (PWA: manifest + service worker).

O passo a passo detalhado (com a conta do dono) está em `PLANO-compartilhar-link.md`.

### Repertório na nuvem (a equipe puxa de um link)
Depois de hospedar, dá pra ter um **repertório compartilhado** sem backend, **mão única**
(o líder publica, a equipe baixa):

1. **Líder publica:** no app, **Repertório → Repertório na nuvem → "Exportar tudo (pra publicar)"**
   gera um `louvai.json` (cifras **+** escalas). Suba esse arquivo no mesmo repositório do
   app (Add file → Upload files → Commit) — ele vira `https://<seu-site>/louvai.json`.
2. **Equipe abre e atualiza:** **Repertório → Repertório na nuvem → "Atualizar do link"**.
   Como o app e o `louvai.json` ficam no mesmo endereço, o campo do link **já vem preenchido
   sozinho** (derivado do endereço do app) — o membro **não precisa colar nada**, é só tocar
   "Atualizar". (Pra puxar de **outro** repositório, cole o link no campo: link explícito tem
   prioridade.) Baixa o repertório e as escalas e **mescla** no aparelho (cifras/escalas
   repetidas não duplicam; o app avisa se um título bater).
3. **Atualizar depois:** o líder repete o passo 1 (sobe o `louvai.json` novo); a equipe toca
   "Atualizar do link" de novo.

**Publicar do celular (líder):** em vez de subir o `louvai.json` à mão, o líder pode escrever
direto pelo app. Uma vez, crie um **token fino** no GitHub — link direto:
<https://github.com/settings/personal-access-tokens/new> (ou *Settings → Developer settings →
**Fine-grained tokens** → Generate new token*) → **Only select repositories** = o repo do app →
**Permissions → Contents: Read and write** → defina uma validade → Generate → copie. No app:
**Repertório → Repertório na nuvem → cole o token → "Publicar na nuvem"** (a 1ª publicação cria
o `louvai.json`). Use **um token por aparelho** (revogar um não afeta os outros). O token fica
**só no aparelho** e dá pra **revogar/gerenciar** a qualquer momento em
<https://github.com/settings/tokens?type=beta>; a equipe continua só puxando.

> **Mão única:** sincronização de duas vias (todos escreverem) exige login e é a fase futura.
> O arquivo é público — inclui os nomes da equipe das escalas. Apagar uma cifra/escala no
> arquivo **não** a remove dos aparelhos (a mescla só adiciona/atualiza). Detalhes e limites
> em `PLANO-repertorio-link.md`.

## Desenvolver
Requer [Node.js](https://nodejs.org) 18+.

```bash
npm install            # instala o Playwright (dev)
npm run test:install   # baixa o Chromium (uma vez)
npm test               # roda a suíte de validação
```

## Documentos
- `CLAUDE.md` — guia para desenvolver com o Claude Code (padrões e ritual).
- `CHANGELOG.md` — histórico por versão (semver).
- `ROTEIRO-louvai.md` — visão geral e próximos passos.

## Versionamento
Semântico (`vMAIOR.MENOR.CORREÇÃO`). A versão atual aparece dentro do app, ao
lado do nome, e está em `APP_VERSION` no `louvai.html`.
