# Histórico de versões — Louvai 🎸

App de cifras offline-first para ministério de música. Versionamento semântico
(`vMAIOR.MENOR.CORREÇÃO`): CORREÇÃO = conserto, MENOR = recurso novo, MAIOR =
mudança grande/incompatível. A versão atual aparece dentro do app, ao lado do nome.

> O projeto se chamou **Levita** até a v0.8.0 (as notas antigas usam esse nome).

---

## v0.72.0 — Apagar todo o repertório de uma vez, com backup antes
**Recurso.** Recomeçar o repertório exigia excluir música por música. Agora a folha **Repertório** tem, no fim,
**"Apagar todo o repertório…"**, que tira as cifras **e** as escalas do aparelho.
- **Rede de segurança:** a confirmação diz quantas cifras e escalas saem; o app **baixa um backup completo antes
  de apagar**; e o aviso traz **DESFAZER** por 10 segundos. Depois disso, o arquivo baixado restaura tudo em
  *Importar/restaurar de um arquivo*.
- **Para a equipe, só ao publicar:** cada item apagado deixa a marca de exclusão de sempre. O repertório não
  volta ao sincronizar, e sai dos celulares da equipe quando o líder publica. O que só existe no celular de
  alguém, sem nunca ter sido publicado, continua lá.
- **Cifra que o aparelho nunca tinha recebido:** a sincronização automática pula títulos repetidos (no nosso
  repertório, quem só sincroniza recebe 66 das 70). Ao apagar tudo, essas cifras entrariam na sincronização
  seguinte; por isso o app também marca o que está só na nuvem, quando há internet.

**Correção: restaurar um backup agora chega à equipe.** Quem importava de volta algo já excluído via a música no
próprio aparelho, mas a marca de exclusão guardada nos outros celulares a barrava. A importação passa a deixar o
item mais novo que a marca.

- **Testes:** nuvem e dois aparelhos simulados (líder e membro): cancelar, backup, desfazer com a nuvem
  respondendo depois, sem internet, sincronizar de novo, reabrir, publicar e restaurar. **609 verificações**
  (12 novas).

---

## v0.71.0 — A página mostra o começo da próxima: dá para virar sem acertar o instante
**Recurso (`PLANO-virada-antecipada.md`).** No Modo Página, a próxima linha só aparecia depois do toque, e
era preciso virar no instante exato. No repertório, 93% das viradas caem no meio de uma seção, com as mãos no
instrumento. Agora o fim da página traz, numa faixa, **os versos que abrem a página seguinte**: a pessoa segue
lendo ali e vira em qualquer momento enquanto os canta.
- **Até 2 versos** (com os acordes e o título da seção), ocupando no máximo **20% da página**. No celular em pé
  são 4,8 viradas por música em vez de 4,1. Com o celular deitado quase nunca há espaço, e a faixa não aparece:
  sem esse teto, as viradas subiriam até 68%.
- **Tocar na faixa sempre avança**, também do lado esquerdo e em cima de um acorde (no resto da cifra, tocar no
  acorde continua abrindo o diagrama).
- **Ajuste "Prévia da próxima página"** no ⚙ Leitura: ligado, só no Modo Página, lembrado no aparelho.
- **É uma cópia, e o app a trata como tal:** a ☰ Estrutura não repete a seção e o leitor de tela não lê o trecho
  duas vezes.
- **Velocidade:** a primeira versão triplicava o tempo de abrir a cifra, porque media a faixa na tela a cada
  verso. As alturas passaram a ser medidas de uma vez: nas 12 maiores músicas, com o processador 4x mais lento,
  abrir passou de 161 para 230 ms; com o ajuste desligado, nada muda.
- **Testes:** a prévia é igual ao começo da página seguinte, nenhum verso se perde nem se repete, nada fica
  cortado, o teto é respeitado, e os toques, a ☰ e o ajuste são conferidos pelo gesto real. **597 verificações**
  (16 novas).

**Documentação:** registrado o estudo da tela que acompanha o canto pelo microfone
(`ANALISE-escuta-ao-vivo.md`), arquivado. Esta prévia nasceu da comparação com outros apps feita nele.

---

## v0.70.0 — O diagrama do acorde com barra toca o baixo (E/G#, A/C#, F/A…)
**Recurso (Incremento 3, que encerra o `PLANO-posicoes-acorde.md`).** O diagrama de um acorde com
barra mostrava a forma do acorde sem o baixo: o E/G# saía como Mi aberto, com Mi no baixo, e não Sol
sustenido. São **692 ocorrências no repertório (47 acordes diferentes)**, e agora **todas tocam o
baixo**.
- **Formas cadastradas** dos mais tocados, conferidas por nota e com o baixo na corda mais grave:
  `E/G# 4x2100`, `A/C# x42220`, `F/A x03211`, `B/D# x6444x`, `C/Bb x12010`, `D/A x00232`,
  `G/A x00003`, `D9/F# 2x0230`, `A9/C# x42200`, `Gm/Bb x10333` e outros (19 novas, além das 5 que
  já existiam).
- **Os demais ganham o baixo por busca**, em volta de cada posição do acorde-base. O baixo vai numa
  das três cordas graves e as de baixo dele ficam abafadas. Quando o baixo já é a terça ou a sétima,
  a parte de cima pode vir da tríade ou do sus2. A forma só entra se a **nota mais grave for mesmo o
  baixo** (pela altura do som, não pela corda), se tiver as notas que dão nome ao acorde (contando o
  baixo) e se passar na regra de tocabilidade. Exemplos: `G/D xx0003`, `B/A x04442`,
  `C#m7/G# 442100`, `Am/G 302210`.
- **Quando não dá, o diagrama diz.** Se nenhuma forma tocável põe o baixo embaixo (acontece em acordes
  raros como `C7M/Bb`), aparecem as posições do acorde-base com o aviso **"· sem o baixo Bb"**, nunca a
  forma sem o baixo como se estivesse certa.
- **Ajustes de qualidade:**
  - abafar a 1ª corda só quando a forma inteira não cabe na mão: como opção livre, o G/D saía só com
    3 cordas;
  - descartadas as formas com o baixo em corda solta e a mão acima da 7ª casa;
  - o rótulo "Aberta" passou a valer só para forma com corda solta até a 5ª casa.
- **Testes:** todas as formas cadastradas com barra põem o baixo embaixo; os 47 acordes com barra do
  repertório tocam o baixo em **todas** as posições; o E/G# abre em `4x2100`; o aviso "sem o baixo"
  aparece quando não há solução; e o toque no E/G# e no `C7M/Bb` abre o diagrama certo. A foto do
  repertório foi atualizada de propósito nas 42 pegadas com barra que mudaram. **581 verificações**
  (7 novas).

---

## v0.69.0 — Várias posições por acorde, uma folha com todas e o app lembra a sua
**Recurso (Incremento 2 do `PLANO-posicoes-acorde.md`).** O diagrama mostrava uma pegada só. Agora
cada acorde traz as posições que um violonista de igreja usa, e o app lembra a que você prefere.
- **As posições, nesta ordem:** a pegada de sempre (continua sendo a primeira); a forma aberta comum
  que o app trocava por pestana (F7M `xx3210`, Bm7 `x20202`…); a **simplificada de 4 cordas** do
  acorde com pestana (F `xx3211`, Bm `xx4432`); as outras pestanas no braço; e, nos símbolos sem
  consenso, a outra leitura com rótulo ("Com terça (add9)" no `A2`, "Tríade" no `C°`). As sétimas não
  ganham simplificada, porque nas 4 cordas perderiam a raiz ou poriam a sétima no baixo.
- **No diagrama:** setas dos lados (alvos grandes), deslizar o dedo para o lado ou ←/→ no teclado
  trocam a posição. Cada posição diz em palavras o que é ("Pestana · 2ª casa", "Simplificada · 4
  cordas"), e as bolinhas mostram em qual você está. O popover não muda de tamanho nem de lugar ao
  trocar. Acorde com uma forma só continua igual a antes.
- **"Ver todas"** abre uma folha com todas as posições lado a lado, cada uma com **"Usar esta"**. O
  voltar do celular fecha a folha e mantém a cifra, inclusive na tela cheia da Apresentação.
- **Lembrar a posição** (desenho guiado por pesquisa de usabilidade, registrado no plano): se você
  troca de posição e fecha o diagrama, ele reabre nela, com uma **★**. A escolha feita em "Usar esta"
  só muda por outro "Usar esta", e não se perde porque você espiou a pegada de sempre. No ⚙ Leitura
  há o ajuste **"Lembrar a posição do acorde"** (ligado) e **"Esquecer"**, que mostra quantas estão
  lembradas. A escolha fica só neste aparelho: cada violonista tem a sua mão.
- **Palco e acessibilidade:** com a tela deitada o popover abre ao lado do acorde, sem cobrir o dedo;
  girar a tela fecha o diagrama sem gravar nada. A grade do desenho ganhou cor própria, porque o
  contraste era de 1,31:1 e agora passa de 3:1 nos 3 temas (medido em teste). O desenho tem descrição
  para leitor de tela, e Esc fecha o diagrama.
- **Achado na execução:** logo depois de um deslize rápido, o navegador engolia o *click* do toque
  seguinte e o primeiro toque fora não fechava o diagrama. O fundo e os botões agora agem quando o
  dedo sobe, sem depender desse *click*.
- **Testes com toque real** (eventos de toque do Chromium): o motor (a 1ª posição dos 126 acordes do
  repertório é a de sempre; toda posição soa as notas certas e é tocável); as setas, o deslize sem o
  navegador cancelar o gesto, o teclado no Modo Página sem virar a página, as 6 regras da memória, a
  folha (inclusive na tela cheia e com a tela deitada), o toque fora em cima do ⚙ que não atravessa e
  o contraste nos 3 temas. **574 verificações** (34 novas).

---

## v0.68.1 — Correção: voltar morto ao sair da tela cheia pelo sistema; publicação atualizada
**Correção (achado da validação do `PLANO-posicoes-acorde.md`, existia desde a tela cheia).**
- **O voltar que não fazia nada.** Na Apresentação em tela cheia, com o diagrama de um acorde aberto,
  sair da tela cheia **pelo sistema** (voltar do Android, Esc no computador) deixava uma entrada morta
  na pilha do voltar. O 1º voltar fechava o diagrama, e o 2º não fazia nada.
  - **Causa:** a tela cheia é uma camada da pilha do voltar, e o diagrama fica por cima dela. O sistema
    sai da tela cheia sem avisar a pilha, e o app não conseguia tirar a entrada da tela cheia, que
    estava embaixo do diagrama.
  - **Correção:** quando essa entrada volta ao topo com a tela cheia já desligada, ela sai sozinha. O
    1º voltar fecha o diagrama, e o 2º sai da Apresentação. Vale também para folhas abertas por cima.
  - **Regressão:** teste com tela cheia de verdade, saindo dela pelo sistema e voltando duas vezes.
    Falhava antes da correção.
- **Publicação.** O deploy da v0.68.0 falhou no último passo (`No artifacts named "github-pages"`),
  e as 4 actions do workflow rodavam em Node 20, já descontinuado. Elas foram atualizadas para as
  versões atuais (`checkout` v7, `configure-pages` v6, `upload-pages-artifact` v5 e `deploy-pages` v5).
  As notas de versão foram conferidas: nenhuma mudança afeta o site publicado.
- **Arrumação:** o `package-lock.json` estava parado na versão 0.28.0. Agora acompanha o app.
- **540 verificações** (2 novas).

---

## v0.68.0 — O diagrama lê a cifra brasileira — e todo acorde do repertório tem pegada
**Recurso + correção (Incremento 1 do `PLANO-posicoes-acorde.md`).** Medido no repertório da equipe
(70 músicas, 6.014 acordes): **566 ocorrências não tinham diagrama** (quase todas `C9`, `D9`, `A9`…)
e **~245 mostravam o diagrama de outro acorde** (o `G4` aparecia como Sol maior, o `A2` como Lá maior).
Agora **os 126 acordes do repertório têm pegada**, e a pegada certa.
- **O símbolo é lido como a cifra brasileira escreve** (tabela pesquisada e registrada no plano):
  - **nona sem sétima escrita é nona adicionada:** `C9` = `Cadd9`. A equipe escreve `7(9)` quando quer
    a sétima (25 músicas com `X9`, 2 com `7(9)`);
  - **`4` é suspenso** (`G4` → `3x0013`, `D4` → `xx0233`), `7(4)` é sétima suspensa, `2` é `sus2`;
  - **`7+` é sétima maior** (o "+" eleva o número ao lado; `Bb7+` é o IV em Fá), `m(7+)` também;
  - **`°`/`dim` é a tétrade diminuta**, `5` é quinta sem terça, `6(9)` não tem sétima, `7(b9)` e
    `7(#9)` têm a nona certa, `7(11)` soa como `7(4)`;
  - `C-7` é `Cm7` e `C+7` é aumentado com sétima: o sinal logo depois da nota é a qualidade da tríade.
- **Formas novas:** nona adicionada, sétima suspensa, sexta, nona com sétima, diminuto, meio-diminuto,
  aumentado, quinta e outros, com raiz na 6ª, 5ª ou 4ª corda. São **504 formas** nas 12 raízes, todas
  conferidas pelas notas e por uma **regra de tocabilidade**: vão de até 3 casas, até 4 dedos e nenhuma
  corda abafada no meio. Formas abertas do repertório foram curadas: `A9 x02420`, `D9 x54230`,
  `F9 xx3213`, `G9 320203`, `G2 300033`, `G5(7M) 3x4033`…
- **A forma aberta é achada pelo acorde, não pela grafia:** `D4` encontra o `Dsus4` já cadastrado, e
  `C9` o `Cadd9`. Acorde com barra sem forma própria mostra a forma aberta do acorde-base (o `G/A`
  mostra o Sol aberto, não mais a pestana). Tocar o **baixo** fica para o Incremento 3.
- **A detecção de tom não piorou.** Ela usa a mesma leitura, e a validação do plano mostrou que, lidos
  como "coringa", os 261 acordes suspensos do repertório pioravam o tom de 4 músicas sem a suíte
  perceber. Agora a suspensão escrita à brasileira conta como maior e a terça maior é testada antes
  da menor. Medido nas 70 músicas, contra o tom da cifra escrita: **só 2 mudam, as duas para melhor**
  (some o alarme falso do Santo Espírito; o Ruja o Leão passa a apontar Ré menor).
- **Testes que travam isso:** a tabela de leitura; as 504 formas pelas notas e pela tocabilidade; uma
  **foto dos 126 acordes do repertório** (nenhum perde o diagrama nem muda de pegada sem querer);
  progressões **reais** do Galileu e do Jesus Em Tua Presença (que pioravam com o coringa); e o toque no
  `C9` abrindo o diagrama. **538 verificações** (14 novas).

---

## v0.67.2 — Correção: no celular, o diagrama do acorde fechava no mesmo toque que o abria
**Correção (reporte de campo, existia desde a v0.25.0).** No computador, clicar num acorde mostrava a
pegada e ela ficava na tela. No celular, o diagrama **não aparecia**: abria e fechava no mesmo toque,
rápido demais para ser visto.
- **Causa:** o diagrama abre quando o dedo sai da tela (`pointerup`), e nesse momento aparece o fundo
  que fecha o diagrama ao ser tocado. Depois do `pointerup`, o celular ainda gera um *click* para o
  mesmo toque, e esse *click* caía no fundo recém-mostrado. Com o mouse isso não acontece, porque o
  *click* vai para onde o botão foi apertado (o acorde).
- **Correção:** o fundo só fecha o diagrama se o toque **começou nele**, depois da abertura. Tocar de
  verdade fora do diagrama continua fechando.
- **Por que a suíte não pegava:** o teste abria o acorde com clique de mouse e fechava chamando o
  `click()` por dentro, sem gesto. Agora há um teste com **toque real** (eventos de toque do Chromium)
  que falharia com o bug: o diagrama tem de continuar aberto 400 ms depois do toque. O teste antigo de
  "tocar fora fecha" passou a usar um clique de verdade.
- Achado pela validação adversarial do `PLANO-posicoes-acorde.md` e confirmado no aparelho pelo dono.
- **524 verificações** (2 novas).

---

## v0.67.1 — Correção: o puxador aparecia escondido atrás da barra do topo
**Correção (reporte de campo).** Ao puxar a lista para baixo, a pílula *"Puxe para atualizar o
repertório"* surgia **por trás** da barra do topo — o gesto funcionava, mas sem o aviso visível não
dá para saber que vai acontecer alguma coisa.
- **Causa:** o puxador estava em `z-index:29` e a barra em `30`, ancorado no topo absoluto da tela
  (`top:0`) — ou seja, nascia exatamente atrás dela.
- **Correção:** ele passa a nascer **abaixo** da barra (o rodapé dela é medido na hora, porque a
  altura muda com a área de segurança do aparelho) e fica **acima** no empilhamento, para nunca mais
  sumir por trás de nada. Também acompanha o dedo com um deslocamento mais suave.
- **Regressão medida, não presumida:** o teste compara a geometria do puxador com a da barra
  (topo em 116px × rodapé da barra em 77px) e o empilhamento das duas camadas — falharia com o bug.
- **522 verificações** (1 nova).

---

## v0.67.0 — Uma ação, um nome — e o app passa a dizer o que a equipe ainda não tem
**Ajuste + recurso (pedido do dono).** Havia três portas para a mesma coisa, cada uma com um nome:
*"Atualizar do repertório"* na folha, *"Atualizar do link"* na nuvem e *"Puxe para atualizar"* no
gesto. Agora as três chamam a ação pelo mesmo nome: **Atualizar repertório**.

**E o mais importante: mesclar é mão única.** As cifras que você criou — e as que editou depois da
última publicação — ficavam paradas no seu aparelho e a equipe nunca recebia. Ninguém era avisado
disso. Agora, **ao terminar um sincronismo que você pediu**, o app conta o que ficou para trás:
- *"1 cifra sua não está na nuvem: Minha nova."* · *"2 cifras você editou depois da última
  publicação: Santo · Aleluia."* · e o mesmo para escalas.
- **Com token (líder):** o botão é **"Publicar para a equipe"** — cai na publicação de sempre, com o
  diff e a confirmação.
- **Sem token (a maior parte da equipe):** **"Enviar ao líder"** — monta um envelope **só com o que
  falta ou mudou** (não o repertório inteiro) e manda por link ou arquivo. O líder importa e publica.
- **"Agora não"** fecha sem mexer em nada. O botão não é vermelho: enviar não destrói nada.
- **Só no sincronismo pedido** (botão ou gesto). O automático de abertura **nunca** abre o aviso —
  domingo de manhã não é hora de folha na tela.
- **Silêncio quando está tudo em ordem:** sem divergência, nenhum aviso.
- **521 verificações** (11 novas): o nome igual nas três portas (e o puxador cabendo na tela), o
  aviso com os nomes certos separando *novo* de *editado*, as duas saídas conforme o token, o
  envelope levando só o que falta, e as duas garantias de silêncio.

---

## v0.66.0 — "Substituir tudo pelo da nuvem" (quando os aparelhos da equipe divergem)
**Recurso (reporte de campo).** Dois aparelhos na mesma versão mostrando **67 e 70 cifras**. Mesclar
não resolve divergência — mescla soma. Faltava o botão que **zera a dúvida**: o aparelho passa a ser
uma cópia fiel do que o líder publicou.
- **Onde:** folha **Repertório → Nuvem**, logo abaixo de *Atualizar do link* — é onde quem está fora
  de sincronia vai procurar.
- **A confirmação é o diagnóstico.** Antes de mexer em qualquer coisa, o app baixa o snapshot e diz:
  *"Este aparelho fica igual à nuvem: 67 cifras e 4 escalas (hoje você tem 70). 3 cifras que só
  existem aqui vão embora: Fulano, Beltrano, Sicrano."* **É essa lista que explica a diferença** —
  dá para abrir o aviso nos dois aparelhos, comparar e cancelar sem aplicar nada.
- **Adota também as marcas de exclusão** da equipe, para a divergência não voltar no sincronismo
  seguinte.
- **Não cria lápide do que apagou aqui** — apagar no seu aparelho não pode apagar a cifra da equipe
  quando você publicar. Espelhar é decisão local.
- **DESFAZER** devolve o repertório inteiro (cifras, escalas e marcas) se você se arrepender.
- **510 verificações** (12 novas): o botão na folha, o aviso com o depois e o antes, os nomes do que
  se perde, nada tocado antes de confirmar, cancelar preservando tudo, o espelhamento (inclusive o
  conteúdo da cifra e as lápides adotadas) e o desfazer completo.

---

## v0.65.0 — "Usar as da nuvem": a saída que faltava quando o título repete
**Recurso (reporte de campo).** Ao sincronizar num aparelho que já tinha as suas próprias cifras, o
app avisava do título repetido e oferecia só duas saídas: **manter as minhas** ou **ficar com as
duas**. Faltava justamente a que o membro queria — **adotar a versão da equipe**.
- **Nova opção:** *"Usar as da nuvem (substituir as minhas)"*. A cifra da equipe toma o lugar da
  local — **inclusive o id**, de propósito: sem isso o mesmo conflito voltaria a cada sincronismo.
- **O tamanho da troca aparece antes** (escolha do dono): *"Suas versões de 2 cifras saem e entram as
  da nuvem. 1 escala deste aparelho passa a usar a versão da nuvem: Culto daqui."* Só depois de
  confirmar é que algo muda — e ainda vem **DESFAZER** logo em seguida, que devolve cifras **e**
  escalas.
- **As escalas daqui acompanham:** os itens que apontavam para a sua versão passam a apontar para a
  adotada; a ordem do culto não fica com item órfão.
- **Substituir ≠ espelhar tudo:** o que só existe neste aparelho (cifra que a equipe não tem) **não
  é tocado**. E adotar **não cria lápide** — é decisão local, não uma exclusão para propagar: ninguém
  perde cifra porque você adotou a versão da equipe.
- *"Ficar com as duas"* continua ali, intacta, e o que vem da nuvem entra sem alteração.
- **498 verificações** (9 novas): a folha com as quatro saídas, o aviso com os números certos, nada
  mexido antes de confirmar, a troca (id incluso), a escala local remapeada, a cifra exclusiva
  preservada, o desfazer e a ausência de lápide.

---

## v0.64.0 — Puxar a lista para baixo atualiza · sincronizar ao abrir agora vem ligado
**Recurso (pedido do dono).** O líder publica uma cifra; o membro **puxa a lista para baixo** e
recebe. Sem menu, sem folha, sem procurar link — o gesto que todo aplicativo tem.
- **Três estados claros:** *"Puxe para atualizar"* → *"Solte para atualizar"* (passando do limiar) →
  *"Atualizando…"* girando. O resultado vem no toast de sempre (*"Sincronizado: +2 músicas"* ou
  *"Já está tudo sincronizado"*).
- **Sem brigar com o navegador:** `overscroll-behavior-y:contain` desliga o "recarregar a página"
  nativo do Chrome Android — que roubaria o gesto e ainda faria o app perder o estado da tela.
- **Só onde faz sentido:** na lista, no topo dela, e havendo link configurado. Dentro da cifra puxar
  continua sendo rolagem.
- **Armadilha achada e corrigida:** o gesto termina em `click` — e **abria a cifra que estava sob o
  dedo**. A mesma supressão do deslize lateral resolveu (e morre no toque seguinte, não por relógio).

**Sincronizar ao abrir passa a nascer LIGADO.** Existia desde a v0.37.0, mas como opt-in escondido
dentro da folha da nuvem: quem não fuçou nunca soube que existia. Agora o app já abre atualizado.
- **Quem desligou de propósito continua desligado** — só `false` explícito conta como "não".
- Em `file://` (sem link derivado) nada muda: não há o que buscar.
- Com as lápides da v0.60.0, as **exclusões** do líder também chegam sozinhas — que é o esperado.

**E o caminho manual encurtou:** na folha Repertório, o primeiro item passou a ser *"Atualizar do
repertório"*, que **já baixa** (2 toques em vez de 3); configurar/publicar virou um item próprio.
- **489 verificações** (12 novas): o gesto medido pela geometria do puxador, puxão curto que não
  busca nada **nem abre a cifra**, puxão longo trazendo a cifra publicada, o gesto inexistente dentro
  da cifra, o caso sem link, e o padrão do auto-sync nos três estados (novo, desligado, ligado).

---

## v0.63.0 — Um botão a menos no topo (o de importar era a mesma ação, em dois lugares)
**Ajuste de UI (provocação do dono, confirmada no código).** O topo tinha três ícones e dois deles
falavam da mesma coisa: o botão de **importar arquivo** fazia `$("#fileInput").click()` — exatamente
o que a folha **Repertório** já oferecia em *"Restaurar de um arquivo"*. Pior: o do topo usava o
ícone de **download** e o da folha, o de **upload**. O mesmo gesto, desenhado de duas formas
contrárias — sinal de que aquele botão nunca teve semântica firme.
- **O topo ficou com dois botões, um por assunto:** aparência (tema) e dados (Repertório). Sem
  mudança de cor — a limpeza já é o ganho (decisão do dono).
- **A folha passou a seguir a frequência de uso:** *Repertório na nuvem* (o dia a dia da equipe)
  primeiro, depois exportar e enviar link, e **importar/restaurar de arquivo** por último — raro,
  mas agora com rótulo em **texto**, mais descobrível do que um ícone ambíguo no topo.
- **Nada se perdeu:** o caminho de importar continua inteiro, a um toque a mais; o item ganhou o
  nome "Importar/restaurar de um arquivo (.json)" e o botão que ficou anuncia no leitor de tela que
  também importa.
- **477 verificações** (5 novas): o topo com exatamente dois botões, a nova ordem da folha, e o
  caminho de importar exercitado de ponta a ponta (o seletor de arquivo abre e a folha se fecha).

---

## v0.62.1 — Correção: o "livro" em tela cheia saía da tela cheia ao trocar de música
**Correção (reporte de campo).** Na Apresentação em **tela cheia**, virar da **última página de uma
música para a primeira da próxima** tirava da tela cheia. Dentro da mesma música as páginas viravam
sem problema — o tranco era exatamente na troca.
- **Causa:** trocar de música reabre a **mesma tela** (o player) e o `navOpen` tratava isso como
  *"voltar até a tela player"* — o que **consome a camada da tela cheia** empilhada por cima. O
  `popstate` então via uma pilha sem `full` e desligava o modo imersivo, fazendo o certo com a
  informação errada.
- **Correção:** reabrir a tela que **já é a atual** não mexe mais na pilha. As camadas acima (tela
  cheia, diagrama de acorde) são daquela tela e continuam de pé; o voltar do celular segue fechando
  a tela cheia primeiro, como antes.
- **471 verificações** (6 novas, com o gesto real de dedo): tela cheia ligada no Modo Página, virar
  páginas dentro da música, o toque decisivo da última página para a próxima música (que falhava
  antes desta correção — foi escrito primeiro e visto vermelho), e o voltar do celular ainda saindo
  da tela cheia sem perder a Apresentação.

---

## v0.62.0 — A Apresentação não se desfaz mais ao voltar do editor · o logo leva para casa
**Correção (reporte de campo — atrapalhava no culto).** No modo Apresentação, mexer na cifra pelo
⚙ e voltar **matava o contexto da escala**: a música seguia aberta, mas a barra virava a do player
comum — sem o *"2 de 5"*, sem as setas ‹ ›, e o **"livro" parava de trocar de música** ao virar a
última página. Como o Tom mora no ⚙ justamente na Apresentação, era fácil cair nisso no meio do culto.
- **Causa:** o `escalaCtx` continua vivo durante a edição — quem o zerava era o `openPlayer(id)`
  **sem contexto** do *Cancelar* e do *Salvar*. Agora os dois voltam por `playerCtxFor(id)`, que
  devolve o contexto do culto quando a música está naquela escala (e ajusta a posição).
- **Música nova continua fora:** *salvar como nova* cria uma cifra que **não** está na ordem do
  culto, então ela abre como cifra avulsa — deliberado, não regressão.
- **Achado com varredura, não com sorte:** sete fluxos foram exercitados com toque real
  (toque duplo, tela cheia, 8 toques seguidos passando de música, diagrama de acorde, tela girada);
  só os dois do editor perdiam a Apresentação, e são exatamente esses que agora têm teste.

**Recurso — o logo volta para casa.** Tocar no "Louvai" no topo não fazia nada: no celular só
aparecia a **seleção azul** do texto. Agora ele é um botão de verdade: leva à **lista de cifras**,
limpando busca e tag e voltando ao topo — de qualquer aba. Com `role="button"`, rótulo para leitor
de tela, resposta ao toque e `user-select:none` (fim da área selecionada).

- **465 verificações** (10 novas): Apresentação preservada ao cancelar **e** ao salvar, com a prova
  funcional de que trocar de música volta a funcionar; cifra fora da escala abrindo avulsa; e o logo
  levando à home com busca/tag limpas.

---

## v0.61.0 — Tirar a música da ordem do culto deslizando (e duas correções que apareceram no caminho)
**Recurso (pedido do dono).** Dentro da escala, tirar uma música exigia abrir o **editor**, achar a
linha e tocar no ✕. Agora o mesmo gesto da lista vale na **ordem do culto**: deslizou, **Tirar**.
- **Onde faz sentido:** a faixa vive na tela de **detalhe** da escala, que salva na hora (como o
  "Culto realizado") — o editor continua sendo o lugar de **montar** a ordem (com as setas ↑↓).
- **Confirmação com a preocupação certa:** *"Tirar “Segunda” da escala? A cifra continua no
  repertório."* Quem tira uma música da ordem quer saber exatamente isso. Vale também para item não
  musical (Avisos, Oração), com o texto ajustado.
- **DESFAZER devolve na MESMA posição** da ordem — não no fim da lista.

**Correção 1 — o aviso de saída sumia em notebook com touchscreen.** A proteção da v0.58.3 escolhe
entre `CloseWatcher` (celular) e entrada-guarda (desktop) por `maxTouchPoints > 0`. Só que **notebook
Windows com tela sensível ao toque** reporta toque **com ponteiro fino**: o app se achava celular,
largava a guarda e confiava no CloseWatcher — que no desktop **não** intercepta o botão voltar do
navegador. Resultado: **nenhum aviso**. Agora o sinal é o **ponteiro grosso**; `maxTouchPoints` só
reforça quando não há ponteiro fino. *(Achado ao investigar um teste intermitente: o valor de
`maxTouchPoints` **varia entre execuções** do mesmo Chromium — sinal instável não serve de decisão.)*

**Correção 2 — o deslize morria quando havia texto selecionado.** Arrastar o card com uma seleção
ativa na página fazia o navegador iniciar o **arrasto nativo** (drag&drop), que dispara
`pointercancel` e mata o gesto no meio — dava para reproduzir tocando em qualquer botão antes.
`user-select:none` na faixa + `dragstart` barrado. De quebra, some a seleção acidental no
"toque e segure" do celular.

- **455 verificações** (12 novas): a faixa na ordem do culto medida pela geometria, o texto da
  confirmação, cancelar sem mexer na ordem, tirar salvando na hora, desfazer devolvendo na posição
  certa, item não musical, o toque na linha ainda abrindo a Apresentação, e a regra de celular ×
  desktop testada com o ambiente forjado (não mais refém do `maxTouchPoints` do runner).

---

## v0.60.0 — A exclusão agora vale para a equipe (e não ressuscita no sincronizar)
**Recurso — a outra metade do excluir.** A v0.59.0 deu o gesto; faltava a verdade. O merge do sync
era **união pura**: quem excluísse uma cifra aqui e depois tocasse em *Atualizar do link* **via a
música voltar**, porque a nuvem ainda a tinha. Uma exclusão que se desfaz sozinha não é exclusão.
- **Lápides (marcas de exclusão):** excluir passa a registrar `{id, k, at}` — **~40 bytes**, sem
  corpo, sem título, sem tags. O **objeto é apagado de verdade** do `louvai.json`: o arquivo não
  acumula registro morto (pedido explícito do dono ao aprovar o plano).
- **A marca viaja no snapshot:** o líder publica e, no próximo sincronizar da equipe, a cifra
  excluída **some do celular de todo mundo** — é a exclusão se propagando, que antes não existia.
- **Quem ganha de quem** (regra em uma frase: *lápide vence por carimbo de tempo; gesto explícito
  vence sempre*): no **sync**, o que chega igual ou mais velho que a marca não ressuscita; quem foi
  **editado depois** da exclusão sobrevive e derruba a marca (não se apaga trabalho recente de
  ninguém); **importar um arquivo ou link** — gesto explícito, confirmado pela pessoa — vence a
  marca e a apaga.
- **Não floodar:** `purgeTombstones()` roda ao abrir e antes de publicar — descarta marca com mais
  de **180 dias** (a equipe sincroniza toda semana; seis meses é folga larga) e mantém no máximo
  **500**, as mais recentes. Marca podada não ressuscita nada: a essa altura todo aparelho já
  sincronizou a ausência.
- **DESFAZER retira a lápide** junto — senão a cifra restaurada ficaria banida do sync para sempre.
- **A confirmação conta a verdade nova:** *"Não volta ao sincronizar. Publique na nuvem para sumir
  também para a equipe."*
- **Armadilha corrigida no caminho:** o `opts` (silencioso/sync) se perdia na folha de "título
  repetido" — um pull manual que caísse nesse aviso voltaria a ignorar as lápides.
- **Compatibilidade:** app antigo ignora o campo `deleted` e, como o objeto já saiu de `songs`,
  simplesmente não recebe a música. Nada quebra; o snapshot continua legível pelas versões anteriores.
- **443 verificações** (11 novas): o caminho real (excluir pelo gesto → tocar *Atualizar do link*
  com a nuvem ainda trazendo a cifra), lápide que chega removendo daqui, item editado depois
  sobrevivendo, importação explícita vencendo, o snapshot levando só a marca, as duas podas e o
  desfazer limpando a marca.

---

## v0.59.0 — Excluir cifra e escala pela lista (deslizar → confirmar → desfazer)
**Recurso (pedido do dono).** Tirar uma música ou uma escala do app exigia entrar no **editor** —
ou passar pela folha Compartilhar, que abria o editor por baixo dos panos só para clicar no botão
de excluir. Agora a ação está onde a pessoa já está: **na lista**.
- **Deslize revela as ações:** arrastar o card para a esquerda mostra **⧉ Duplicar · 🗑 Excluir**
  (alvos de 72px). Um card aberto por vez; rolar, tocar fora ou trocar de tela recolhe. **Toque e
  segure** abre a mesma faixa — caminho sem gesto, para o desktop e para quem não descobre o
  deslize. Na primeira vez, o primeiro card **espia** a faixa e volta, senão ninguém descobriria.
- **A rolagem continua intocada:** `touch-action:pan-y` no wrapper entrega só o eixo horizontal ao
  JS; um arrasto vertical é rolagem, como sempre foi.
- **Confirmação com cara de Louvai:** saiu o `confirm()` cinza do navegador, entrou o mesmo cartão
  central do *"Sair do Louvai?"* — com **o contexto que importa**: *"Está em 2 escalas: Culto 12/07
  · Ensaio. O item sai da ordem do culto."* Na escala, a linha que tira o medo: *"Excluir a escala
  não apaga as cifras."* Foco inicial no **Cancelar** — ação destrutiva não recebe foco.
- **O voltar do celular CANCELA.** Ao contrário do diálogo de saída (que de propósito não empilha),
  este entra na pilha de navegação. Se não entrasse, na lista o voltar consumiria a guarda de saída
  e abriria *"Sair do Louvai?"* **por cima** da confirmação.
- **DESFAZER:** o toast que segue a exclusão traz a cifra (ou a escala) de volta inteira por ~6s.
  Confirmação evita o engano; o desfazer conserta o engano que passou.
- **Um caminho só:** `deleteSong`/`deleteEscala` viraram a fonte única por trás do deslize, da folha
  Compartilhar e do editor. **Regressão corrigida de quebra:** cancelar pela folha Compartilhar
  largava a pessoa **dentro do editor** da música que ela decidiu não excluir.
- **Armadilha do wrapper:** o `.swipewrap` entrou entre a lista e o card e **matou a animação de
  entrada** (o `staggerIn` procurava `.songcard` entre os filhos diretos) — o teste da v0.34.0 pegou
  e a classe passou a ir no wrapper. E o clique que **nasce do gesto** (soltar o deslize dispara
  `click`) recolhia na hora o card que o próprio gesto acabara de abrir: agora ele é só suprimido,
  e a supressão morre no toque seguinte, não por relógio.
- **432 verificações** (26 novas): deslize medido pela **geometria** do card, arraste curto, arrasto
  vertical, toque e segure, um-aberto-por-vez, texto da confirmação, voltar cancelando, exclusão em
  memória/armazenamento/tela, desfazer, a regressão do editor e o fluxo da escala.

---

## v0.58.3 — Correção: abrir o app e voltar na hora agora também avisa
**Correção (reporte de campo, validada com Playwright).** Faltava o caso mais simples: **carregar o
site e apertar voltar sem tocar em nada** fechava o app sem confirmação.
- **Causa:** a proteção era uma entrada de histórico, e o Chrome **ignora entrada criada sem
  interação do usuário** — por isso ela só era armada no primeiro toque. Sem toque, não havia proteção.
  Não era um descuido: era o limite da técnica.
- **Correção — `CloseWatcher`:** todo documento tem direito a **um "close watcher" grátis**, que
  intercepta o voltar do Android **mesmo sem gesto nenhum** (é o mecanismo que faz o `<dialog>` fechar
  com o voltar). Medido antes de adotar: o `close` dispara sem interação prévia e continua funcionando
  depois de consumido/recriado. Agora, **onde há CloseWatcher (celular), ele é o caminho** e a proteção
  vale **desde o carregamento**; onde não há (desktop/Safari), fica a entrada-guarda como antes.
- **Sem atrapalhar a navegação:** o watcher é **desarmado ao sair da lista** — dentro de uma cifra ou
  com uma folha aberta, o voltar continua pertencendo à navegação (fecha a camada), não à saída. Ao
  voltar para a lista ele rearma sozinho.
- **407 verificações** (5 novas, incluindo a regressão exata: app recém-carregado, **zero interação**,
  o voltar tem de avisar; e o contrário — dentro da cifra o aviso **não** pode aparecer).

---

## v0.58.2 — O aviso de saída virou diálogo (sair do app merece destaque)
**Ajuste de UI (pedido do dono).** O aviso da v0.58.0/0.58.1 era um **toast discreto** — pouco para
uma ação que **fecha o aplicativo**. Agora o primeiro voltar na lista abre um **diálogo central**,
com o fundo escurecido: ícone, **"Sair do Louvai?"**, a instrução *"Toque **voltar** de novo para sair
do aplicativo"* e o botão **"Continuar no app"**.
- **Uma saída clara para quem apertou sem querer:** "Continuar no app" fecha o diálogo — e o toque no
  botão **rearma a proteção com gesto real**, que é justamente o que o Chrome exige para respeitar a
  entrada de histórico (mais robusto que o rearme silencioso).
- **Não atrapalha quem quer sair mesmo:** o diálogo **não empilha histórico** (se empilhasse, o
  "voltar de novo" fecharia o diálogo em vez de sair). O segundo voltar sai normalmente.
- **Some sozinho** depois de ~7s se a pessoa não decidir nada, e **não sobrevive a uma navegação**
  (`navRender` o fecha) — nada de resto de diálogo na tela.
- **Acessível e no tema:** `role="dialog"`, `aria-modal`, foco no botão ao abrir; cores por token
  (funciona nos 3 temas — conferido por captura no escuro, claro e laranja) e o ícone `power` entra
  pela fonte única `ICONS`.
- **402 verificações** (5 novas: abertura pelo caminho real, semântica/foco, "Continuar no app"
  rearmando a guarda, proteção viva depois disso e o diálogo não vazando para outra tela).

---

## v0.58.1 — Correção: o aviso de saída sumia depois de abrir uma cifra
**Correção (reporte de campo, validada com Playwright).** Testando no celular: ao **voltar de uma
cifra para a lista**, o voltar seguinte **fechava o app sem avisar** — a confirmação da v0.58.0 só
funcionava se a pessoa ficasse na lista o tempo todo.
- **Causa (achada revalidando a implementação, não pelo teste — que passava):** a entrada-guarda
  nascia do **toque real** do usuário (válida), mas ao abrir a cifra ela **cedia o lugar** para a
  cifra; ao voltar, o app **recriava a guarda dentro do `popstate`** — ou seja, **sem gesto nenhum**.
  O Chrome **ignora entradas criadas sem interação** (*history manipulation intervention*), então a
  guarda recriada era pulada e o voltar saía direto. Em Chromium headless essa intervenção **não
  existe**, por isso a suíte da v0.58.0 ficou verde e o bug só apareceu no aparelho.
- **Correção:** a guarda **não cede mais o lugar** — as camadas empilham **por cima** dela
  (`lista > guarda > cifra`), preservando a entrada que nasceu do toque. Ela deixa de ser recriada no
  `popstate`. Continua **não custando um voltar a mais**: sair da cifra para a lista é um toque só.
- **Mesma armadilha na seta do app:** voltar pela seta ← (ex.: escala → lista) calculava quantas
  entradas recuar **ignorando a guarda** e a consumia em silêncio. Agora o cálculo **para na guarda**
  quando ela está logo acima da tela de destino.
- **397 verificações** (4 novas, incluindo a regressão exata do reporte: cifra → voltar → voltar
  **sem tocar na tela** tem de avisar, não sair).

---

## v0.58.0 — Confirmação antes de sair: "toque voltar de novo para sair"
**Recurso (uso ao vivo, validado com Playwright).** Complemento da v0.57.0: com o voltar navegando
dentro do app, faltava a última rede de segurança — **na lista, um voltar distraído ainda fechava o
Louvai**. Agora o primeiro voltar na lista **não sai**: avisa **"Toque voltar de novo para sair"**
(padrão Android). O segundo voltar sai normalmente.
- **Não prende ninguém:** o segundo toque sai de verdade (medido no teste, que confirma a saída do
  documento). Nada de diálogo que trava.
- **Não gasta um passo a mais:** abrir uma cifra com o aviso armado **não** cria um voltar extra — a
  entrada-guarda cede o lugar para a cifra (`replace`).
- **Rearma sozinho:** ao voltar da cifra pra lista, ou no toque seguinte do usuário, a proteção volta
  a valer.
- **Por que não um diálogo "Sair? [Sim/Não]":** nenhuma API deixa a página fechar a própria aba/app —
  quem sai é o gesto de voltar. Um botão "Sair" simplesmente não sairia. Por isso a confirmação é a
  nativa: o primeiro voltar avisa, o segundo executa.
- **Por dentro:** `navArmExit()` empilha uma entrada `{t:"guard"}` **só na raiz** e **só depois de um
  gesto** do usuário (`pointerdown`/`keydown`) — o Chrome ignora entradas criadas sem interação
  (*history manipulation intervention*), e sem nenhum toque sair não atrapalha ninguém. O `popstate`
  detecta a guarda consumida e mostra o toast; `navOpen` faz a guarda **ceder o lugar** para a camada
  que abrir. A guarda não conta como camada do app.
- **Limitação:** voltar da cifra e apertar voltar **de novo na sequência, sem tocar na tela**, pode
  sair sem o aviso (o navegador ignora a guarda rearmada sem gesto no meio). Qualquer toque restaura
  a proteção.
- **393 verificações** (5 novas), zero erro de JS.

---

## v0.57.0 — O botão voltar do celular anda dentro do app
**Recurso (uso ao vivo, validado com Playwright).** Reporte de campo: apertar **voltar** no celular
**fechava o app**. Se a pessoa estava com o ⚙ Ajustes aberto no meio da Apresentação, o gesto reflexo
do Android tirava o Louvai da tela — e era preciso reabrir e reencontrar a música. Agora o voltar
significa **"voltar uma camada"**: fecha a folha aberta → sai da cifra → volta pra lista, e **só sai do
app quando já está na lista** (como qualquer app nativo).
- **Vale para todas as camadas:** as 5 folhas (⚙ Ajustes, Compartilhar, Repertório na nuvem, seletor de
  música, colar cifra), o **diagrama de acorde** e o **modo tela cheia** — sair da tela cheia com o
  voltar **não** encerra a Apresentação.
- **Sem efeito colateral na navegação do app:** virar página, trocar de música no "livro" e trocar de
  aba **não** viram histórico (o voltar não vira "desfazer página"). Sair da Apresentação volta pra
  escala **desempilhando**, então o voltar seguinte continua saindo.
- **iPhone ganha junto:** o swipe da borda usa o mesmo histórico.
- **Por dentro:** o `history.state` carrega a **pilha inteira** (`navStack`) e o `popstate` é a **única
  fonte da verdade** do voltar — ele **renderiza a pilha de destino** (idempotente), em vez de adivinhar
  o delta. `navOpen`/`navCloseTop`/`navRender`/`navSync` + `navInit` no boot; o enxerto acontece no funil
  único `openS`/`closeS` (as 38 chamadas de `closeSheet` não precisaram mudar) e no `show(v)`.
- **Armadilhas resolvidas (achadas medindo, não teorizando — ver `PLANO-botao-voltar.md`):**
  **(1)** sem carimbar a raiz no boot, o 1º empilhamento degenera e o voltar sai do app; **(2)** fechar e
  abrir no mesmo toque (o ⚙ recolhe antes de *Editar*/*Enviar*, v0.51.2) sobrepunha as duas folhas e
  deixava o item **inclicável** — resolvido reaproveitando a entrada em vez de `back`+`push`;
  **(3)** `exitPlayer`→`openEscala` e `#e-cancel`→`openPlayer` são *voltares escritos como aberturas*
  (empilhariam ao voltar) — resolvido com "tela que já está na pilha = voltar até ela"; **(4)** o
  `clearImpHash()` do link `#imp=` apagava o `history.state` inteiro (agora preserva).
- **Limitação conhecida:** a folha de confirmação do link `#imp=` abre **sem gesto** do usuário (no
  boot) — o Chrome ignora entradas criadas sem interação, então essa folha não entra na pilha e com ela
  aberta o voltar ainda sai do app. Também: depois de **recarregar** a página no meio da navegação, as
  entradas antigas viram "fantasmas" (um voltar sem efeito visível) antes de sair.
- **388 verificações** (17 novas: clique real do controle + medição do render — inclusive
  `elementFromPoint` provando que o item da folha ficou clicável), zero erro de JS.

---

## v0.56.0 — Quebra de linha automática: a cifra não some pro lado ao ampliar
**Recurso (uso ao vivo, validado com Playwright).** Ao ampliar a cifra com a pinça, quando a linha
passava da largura da tela, **letra e acordes sumiam pro lado** (só dava pra ver rolando na horizontal).
Agora a linha longa **quebra em blocos** que cabem na tela — e isso reflete na leitura: no **Modo Página**
gera mais páginas; em **rolagem**, mais linhas. Nada fica escondido.
- **Mantém o visual de colunas:** cada bloco preserva os acordes alinhados por cima da letra (estilo
  Cifra Club) — a linha só é partida em pedaços que cabem. **Acorde nunca é cortado** no meio.
- **Interruptor "Quebrar linhas"** no ⚙ (Leitura), **ligado por padrão**. Desligado, volta ao
  comportamento antigo (rola pro lado). Persiste (`settings.wrapLines`).
- **Reflete na paginação/rolagem sozinho:** medido no Playwright — fonte 26 em rolagem **não transborda**
  (overflowX 0px); no Modo Página, ampliar a fonte foi de **2 → 5 páginas**.
- **Por dentro:** função PURA `rewrapBody(texto, cols)` roda ANTES do `renderCifra` (que **não muda** —
  regra nº3): parte o par (acorde, letra) nos MESMOS limites de coluna, priorizando não cortar acorde e
  preferindo fim de palavra. `wrapCols()` mede quantas colunas cabem (mede o font real; reserva colunas
  p/ o acorde `scale(1.2)`). Reusa `transposeBody` (transpõe em 1 etapa → saída idêntica quando nada é
  partido). O `resize` passou a re-renderizar também em rolagem quando ligado.
- **371 verificações** (8 novas: `rewrapBody` puro + medição real de transbordo/páginas + clique real do
  interruptor), zero erro de JS.

---

## v0.55.0 — Correção: acordes empilhados não se sobrepõem + interruptor tira o chip
**Correção (uso ao vivo, validada com Playwright).** Reporte de campo: o interruptor **"Brilho dos
acordes"** (v0.54.0) "não removia o brilho" e a **sobreposição** entre acordes continuava. Medindo com
o Playwright, a causa real apareceu — **não era o halo, era o chip de fundo do acorde**. O
`display:inline-block` adotado na v0.52.0 (p/ o acorde 20% maior) fez o chip **herdar o `line-height`
da cifra** (1.85 → ~33px de altura), então os chips de acordes **um embaixo do outro** se encostavam
(gap vertical medido: **−5,5px**).
- **Chip encolhido:** `line-height:1.1` no `.chord` deixa o chip justo ao texto (~20px). Acordes
  empilhados voltam a ter folga — gap **+11,7px** (medido), sem sobreposição.
- **Interruptor agora remove tudo:** "Brilho dos acordes" desligado passa a tirar **o brilho E o chip**
  (`text-shadow:none; background:none`) → vira texto colorido puro, como se esperava.
- **Honestidade sobre o teste:** o interruptor sempre removeu o `text-shadow`; o que continuava visível
  era o chip. O teste da v0.54.0 não pegou isso porque mexia em `settings` direto — agora ele **clica o
  botão real** e **mede a geometria** dos acordes empilhados (gap > 0).
- **363 verificações** (2 novas), zero erro de JS.

---

## v0.54.0 — Tema Laranja (palco) + brilho dos acordes ajustável
**Recursos + correção (uso ao vivo).** Feedback de campo: (a) o **brilho (halo)** dos acordes **vazava**
— com dois acordes um em cima do outro os halos se sobrepunham (piorou com o acorde 20% maior da
v0.52.0); (b) faltava um tema **fácil de ler no palco com pouca luz**.
- **Halo menor + desligável:** o raio do brilho caiu de **14px → 6px** (não vaza mais entre acordes
  empilhados) e há um novo interruptor **"Brilho dos acordes"** no ⚙ (seção *Leitura*) para **desligar**
  de vez. Persiste entre sessões (`settings.chordHalo`).
- **Tema Laranja:** além de *Escuro* e *Claro*, agora há **Laranja** — fundo escuro com acento e acordes
  **laranja**, alto contraste e leitura fácil no modo Apresentação / pouca luz. O botão de tema virou um
  **seletor** (folha "Tema" com as 3 opções, atual com ✓) — escalável para novos temas depois.
- **Por dentro:** `.orange` (classe no `body`; herda o escuro do `:root` e troca só acento/acorde/seção);
  `applyTheme`/`openThemeSheet`/`THEME_LABEL`/`THEME_META`; halo via `--chord-halo-r` (6px) +
  `.cifra.no-halo .chord{text-shadow:none}` (toggle `#halo-toggle`, estado no `drawPlayer`). Ícone
  `sun-moon` novo no `ICONS`.
- **Teste de regressão:** o tema laranja aplica a classe e muda `--accent` (#fb923c); a folha de tema
  abre com 3 opções; halo ligado tem text-shadow ~6px e desligar remove (`#p-body.no-halo`).
  **361 verificações** (7 novas), zero erro de JS.

---

## v0.53.0 — Salvar edição com escolha (sobrescrever ou nova) + salvar o tom transposto
**Recurso (uso ao vivo).** Pedido de campo do ministério: ao editar uma cifra e mudar algo, faltava
escolher entre **sobrescrever** a música ou **guardar uma nova** — e, principalmente, ao **transpor**
no player ("precisei mudar o tom") não havia como **salvar** aquilo (a transposição era sempre
temporária). Agora dá para as duas coisas, sem sair do fluxo.
- **No editor (lápis):** ao salvar uma música existente **com alterações**, aparece a folha
  **Sobrescrever esta música** / **Salvar como nova música**. "Salvar como nova" desambigua o título
  sozinho: **"(Tom D)"** quando você mudou a tonalidade, **"(cópia)"** caso contrário. Sem alteração
  (ou cifra nova) salva direto, como antes. (Fiel ao "nada salvo no escuro".)
- **No player, ao transpor:** surge **"Salvar tom/capo"** no ⚙ (seção *Esta música*) assim que você
  **transpõe** ou **muda o capo**. Toca e escolhe **Sobrescrever** (grava o tom novo na própria música)
  ou **Salvar como nova** (ex.: "Oceanos (Tom D)", mantendo a original). O tom transposto é **gravado
  no corpo** da cifra — reabrir já mostra o tom novo.
- **Honesto (o que a confirmação avisa):** *Sobrescrever* regrava os acordes na música e, por tabela,
  muda o tom em **toda escala que herda o tom** daquela música (item de escala sem tom próprio) —
  igual ao que trocar a tonalidade no editor sempre fez. Com **capô**, a **grafia** de um acorde pode
  ser reescolhida (ex.: `Bb`↔`A#`) — é enarmônico, **mesmo som, mesma forma** (com capo 0 a grafia é
  idêntica). Por isso *Salvar como nova* (que preserva a original) é o caminho mais conservador.
- **Só no player normal:** durante a **Apresentação** o botão não aparece — ali o tom é do **item da
  escala** (evita mudar a música no meio do culto). *Salvar o tom **na escala** fica como próximo passo.*
- **Por dentro:** `transposeBody(body,semis,ctx)` (gêmea do `renderCifra` — mesmos ramos e o **mesmo
  regex** `/(\S+)/g`, preserva os espaços; reusa `isChord`/`transposeChord`, regra nº3); `songChanged`
  (comparação **simétrica** dos 8 campos); `cloneSong` (fonte única de clone — `dupSong` passou a usá-la,
  não esquece `ref`/`notes`); folha via `openSheet`; `#p-savekey` + toggle no `drawPlayer`
  (`capo!==current.capo`, não `!==0`, senão reapareceria o bug do capo da v0.51.3).
- **Validado adversarialmente** (3 lentes céticas, com força bruta na grafia e medição em Chromium):
  derrubou a promessa ingênua de "sem salto visual com capô" (2968 divergências enarmônicas) → virou
  garantia honesta por **pitch**; pegou o risco de `transposeBody` colapsar espaços e de transpor um
  token de acorde "pelado" na letra (`"[G] E aí"` mantém o "E").
- **Teste de regressão:** `transposeBody` **===** `renderCifra` sem os `<span>` (cobre todos os ramos);
  `songChanged` simétrico; folha real (editor e player) via cliques; capo salvo → botão escondido ao
  abrir (âncora v0.51.3); *Sobrescrever* com capo 0 sem salto; "conferir tom" coerente após assar.
  **354 verificações** (22 novas), zero erro de JS.

---

## v0.52.0 — Acordes ~20% maiores que a letra (mais fáceis de ver no palco)
**Recurso (uso ao vivo).** Pedido de campo do ministério: o acorde tinha o **mesmo tamanho** da letra
e "sumia" no meio do texto. Agora ele é renderizado **~20% maior** — destaque para a informação que o
instrumentista mais olha —, **sem desalinhar** a cifra.
- **O que muda:** só a aparência. O acorde continua caindo exatamente sobre a sílaba certa; o Modo
  Página, a pinça/tamanho da fonte e o toque no acorde (diagrama) seguem iguais.
- **Por que assim (e não "fonte maior"):** a cifra é monoespaçada e a linha de acordes fica **alinhada
  coluna a coluna** por cima da letra. Aumentar o `font-size` do acorde alargaria cada caractere e
  **quebraria** esse alinhamento. A solução é uma **escala visual** (`transform:scale`): o acorde
  cresce na tela mas a caixa de layout continua do tamanho de sempre → colunas e paginação intactas.
  Ancorada em `left bottom` (fixa a coluna à esquerda; cresce só p/ cima — não recorta na página).
- **Ajustável:** a proporção é a variável CSS `--chord-scale` (padrão `1.2`) — afina rápido se precisar.
- **Por dentro:** `.cifra .chord` ganhou `display:inline-block;transform:scale(var(--chord-scale,1.2))`.
  Validado adversarialmente (3 lentes céticas, com **medição empírica** em Chromium headless: as bordas
  esquerdas dos acordes ficam **byte-idênticas** com/sem a regra; `scrollHeight`/paginação inalterados).
- **Teste de regressão:** o acorde tem `inline-block` + `transform` scale ~1.2; mudar `--chord-scale`
  para 2.6× **não** altera a contagem de páginas (prova que o layout não muda). **332 verificações**
  (3 novas), zero erro de JS.

---

## v0.51.3 — A cifra abre no capotraste salvo (o capo agora aparece ao exibir)
**Correção (uso ao vivo).** Uma música com **capotraste** salvo abria no player **como se fosse capo 0**:
o capo só valia quando a música era aberta pela **Escala**; no uso normal ele ficava zerado e só
aparecia **entrando na edição**. Agora o player **abre no capotraste da própria música** — como já
fazia com o artista e o tom.
- **O que muda:** ao abrir a cifra, o capo salvo é aplicado. Aparece **"Capo 2 (forma em F)"** na
  linha de info (junto de artista · Tom), o **⚙ Ajustes já vem no capo certo**, e os acordes mostram
  as **formas com o capô** — o que se toca de fato (comportamento tipo Cifra Club). Você continua
  podendo mudar o capo no ⚙ a qualquer momento.
- **A Escala não muda:** lá o capo continua vindo do **item da escala** (o líder define por música);
  só o player fora da Escala passou a respeitar o capo salvo.
- **Por dentro:** `openPlayer` inicializa `capo = current.capo||0` (antes era fixo `0`). A infra de
  exibir o capo (`#p-sub`, `shapeShift`) já existia — faltava o player carregar o valor. Uma linha.
- **Teste de regressão:** abre uma música com capo 2 fora da Escala e confere que o ⚙ mostra 2, a
  linha de info traz "Capo 2" e o 1º acorde vira a forma com o capô (G soando → forma em F).
  **329 verificações** (3 novas), zero erro de JS.

---

## v0.51.2 — "Editar" recolhe o painel de Ajustes (não fica mais por cima da cifra)
**Correção (uso ao vivo).** No ⚙ **Ajustes da cifra**, tocar **Editar** abria o editor **com o painel
de Ajustes ainda por cima**: como o painel é fixo na tela (`position:fixed`), ele continuava
sobrepondo o formulário e **não dava pra ver o que estava sendo editado**. Faltava recolher o painel
antes de trocar de tela — o mesmo cuidado que o menu de contexto da lista (⋯ → Editar) já tomava.
- **O que muda:** ao tocar **Editar** (ou **Enviar**), o painel de Ajustes **se recolhe** e só então
  abre o editor / o sheet de compartilhar.
- **Bug irmão corrigido de quebra:** **Enviar** abria o sheet de compartilhar **atrás** do painel de
  Ajustes (ambos são `z-index:51`, e o painel vem depois no DOM, ganhando a sobreposição) — as opções
  de compartilhamento ficavam escondidas. Recolher o painel antes resolve os dois de uma vez.
- **Por dentro:** `#p-edit`/`#p-share` passaram a chamar `closePlayerSheet()` antes de
  `openEditor(current.id)` / `shareSheet(current)`. Nenhuma mudança de storage, markup ou CSS.
- **Teste de regressão:** confere que, após **Editar**, o `#playersheet` está recolhido e o editor
  visível; e que após **Enviar**, o painel recolhe e o sheet de compartilhar aparece à mostra.
  **326 verificações** (2 novas), zero erro de JS.

---

## v0.51.1 — O painel de Ajustes da cifra não cobre mais a tela toda
**Correção (uso ao vivo).** No celular, abrir o **⚙ Ajustes da cifra** (`#playersheet`) em telas
mais baixas (barra do navegador à mostra, ou fonte grande) fazia o painel **crescer até cobrir a
tela inteira**: o "puxador" e o título saíam por cima da viewport, o fundo (backdrop) sumia e **não
havia como rolar até as últimas opções nem tocar fora pra voltar à música**. O painel de Ajustes é o
que mais tem opções (Afinação · Leitura · Esta música + ações), então era onde o problema aparecia.
- **O que muda:** o `#playersheet` passou a ter **teto de altura** (`max-height:86dvh`) e a lista de
  controles (`.sheetctrls`) **rola por dentro**, com o puxador e o título **fixos no topo**. Sempre
  sobra uma faixa do backdrop no topo pra **tocar e fechar**. É exatamente o tratamento que o menu
  genérico (`#sheet`) já tinha desde o polimento de UI — agora estendido ao Ajustes.
- **Por dentro:** só CSS — a regra de `#sheet` (teto + corpo rolável) passou a valer também pro
  `#playersheet`/`.sheetctrls`. Nenhuma mudança de JS, storage ou markup.
- **Teste de regressão:** com a tela reduzida a 412×560, o teste confere que o painel **cabe na
  viewport** (sobra backdrop no topo) e que os controles **rolam** quando não cabem — falharia com o
  bug (painel `visible`, estourando a tela). **324 verificações** (2 novas), zero erro de JS.

---

## v0.51.0 — Escala como texto p/ WhatsApp: agora com a equipe escalada
**Recurso (compartilhar).** O "Copiar como texto (WhatsApp)" da escala (entregue na v0.49.0)
passou a montar a **mensagem completa do culto** pra colar no grupo — não só a ordem das
músicas. O pedido de campo era **incluir quem está escalado**; de quebra entraram os dados da
escala que ajudam o grupo. **Nenhum campo novo, nenhum storage, nenhuma migração** — tudo já
existia na escala/música; só o texto gerado mudou.
- **👥 Equipe agrupada por função:** uma linha por função (`Vocal: Beltrana, Cicrana`), na ordem
  de `FUNCOES` (Ministrante primeiro). Pessoas sem nome são ignoradas.
- **📅 Cabeçalho do culto:** data · hora · tipo no topo (cada parte só aparece se preenchida).
- **Por música:** Tom (do culto, `it.key` vence o tom da cifra) + **momento inline** (`· _Adoração_`);
  abaixo, o **link guia** (▶️), a **observação daquela música no culto** (📝 `it.note`) e a
  **observação fixa da música** (💬 `s.notes`) — as três só quando existem.
- **📌 Observação geral da escala** no rodapé (`e.notes`).
- **Itens não-musicais** (oração, ceia, aviso) entram na numeração com momento e observação.
- **Sem rótulo órfão:** toda seção/linha some quando vazia — uma escala só com título + 1 música
  vira uma mensagem enxuta, sem cabeçalhos vazios.
- **Estilo:** emojis **só nos títulos de seção** (🎵 📅 👥 🎶 📌) — sem emoji por função, que
  colidiria (🎸 em Violão/Guitarra/Baixo); usa a formatação do WhatsApp (`*negrito*` / `_itálico_`).
- **Por dentro:** `escalaToText(id)` reescrita + helper `teamByRole(team)` (agrupa e ordena por
  `FUNCOES`); reusa `fmtDate`, `safeUrl`, `songById`. Texto puro (sem DOM) — sem risco de XSS.
- **322 verificações** (9 novas: cabeçalho, equipe agrupada/ordenada sem emoji, Tom+momento, as
  duas observações + link, item não-musical, música sem extras sem órfão, rodapé, e o caso enxuto),
  zero erro de JS.

---

## v0.50.0 — Pinça ajusta a fonte da cifra (e o tamanho passa a ser lembrado)
**Recurso (uso ao vivo).** Dá pra **aumentar/diminuir a fonte da cifra com o gesto de pinça** (dois
dedos) direto sobre a cifra — sem abrir o ⚙ Ajustes. No palco, com pouca luz, é o jeito natural de
acertar o tamanho na hora. Afasta os dedos = maior; aproxima = menor (mesmo limite e resultado dos
botões **A−/A＋**, clamp **10–28px**).
- **Convive com os gestos de 1 dedo:** rolagem, deslize de página, virar-página por toque e o
  diagrama de acorde ficam intactos. A pinça só entra com **2 dedos**; ao soltá-la, não vira página
  nem abre diagrama (rastreio de ponteiros num `Map` + flag `pinchWasActive`).
- **De quebra, o tamanho da fonte agora persiste:** antes ele resetava pra 15px a cada recarga (valia
  pros botões também); agora **pinça e botões gravam em `settings.fontSize`** e o app **lembra ao
  reabrir**. Fonte única do ajuste: `clampFont`/`pinchFontSize` (razão da pinça → passo inteiro de px)
  e `setFontSize` (clampa, salva, redesenha) — usada pelos botões e pelo gesto.
- **No Modo Página, re-pagina** a cada passo inteiro de px (mesmo caminho dos botões), sem recalcular
  a cada frame.
- **Por dentro:** `#p-body` ganhou `touch-action:pan-x pan-y` (desliga o pinch-zoom **nativo** só na
  cifra, mantendo rolagem/deslize) + `pointermove`/`pointercancel` no corpo da cifra; no **iOS Safari**,
  `gesturestart`/`gesturechange`/`gestureend` recebem `preventDefault` (cinto e suspensório contra o
  zoom de página — esses eventos não disparam em Android/desktop). **A hospedagem não muda** (segue
  GitHub Pages); é JS+CSS no arquivo único, sem PWA.
- **313 verificações** (8 novas: `pinchFontSize` cresce/clampa min/clampa max/razão-1, `touch-action`
  na cifra, gesto real de 2 ponteiros abrindo/fechando, e a persistência ao recarregar), zero erro de JS.
- ⚠️ **A validar no aparelho:** o comportamento de `touch-action`/pinça difere um pouco entre Android
  Chrome e iOS Safari — daí o fallback de `gesturestart`. É o ponto a conferir em campo.

---

## v0.49.0 — Dar o tom, escala como texto e duplicar (bundle)
**Recurso (3 melhorias de uso ao vivo num só release; ordem 3→1→2, ver `PLANO-incrementos-ao-vivo.md`).**
- **🎵 Dar o tom:** botão "Tocar a nota" no ⚙ "Esta música" toca a **tônica do tom atual** via Web Audio
  — referência pra equipe achar a nota no palco. `noteFreq`/`playTone` (temperamento igual, A4=440); offline.
- **📲 Compartilhar escala como texto:** no compartilhar da escala, **"Copiar como texto (WhatsApp)"** —
  ordem do culto com **Tom · observações · link guia** por música (`escalaToText`/`shareText`).
- **📋 Duplicar cifra/escala:** item **"Duplicar"** nos menus — clona com id novo + "(cópia)"
  (`dupSong`/`dupEscala`; a escala volta a "não realizada"). Ícone `copy` novo no `ICONS`.
- **305 verificações** (4 novas: duplicar cifra/escala, `noteFreq`, escala-como-texto).

---

## v0.48.1 — Tela cheia mantém uma barra fininha (Tom + posição)
**Ajuste (Apresentação ao vivo).** A tela cheia da v0.44.0 escondia tudo e o palco perdia o "onde
estamos". Agora ela mantém uma **barra ultra-fina** no topo — **Título · Tom · 2/5 + barra de
progresso** —, **sem os botões** (← ‹ › ⚙), caindo de ~70px para ~34px. Navegar segue por
virar-página + o botão flutuante de sair.
- O **Tom** (que vivia na `.songhead` separada) foi **consolidado na barra** (em destaque, no acento)
  e a `.songhead` é escondida em tela cheia — fica **uma linha só**.
- `refreshPresentPos()` formata a posição: "X de Y" no normal, "Tom X · n/total" em tela cheia.
- Desenho definido com apoio do **design** (mockup comparando os 3 estados).
- **301 verificações** (o teste da v0.44.0 foi atualizado: barra fina visível + botões/songhead
  escondidos + Tom na barra + altura reduzida).

---

## v0.48.0 — Observações da música (compartilhadas com a equipe)
**Recurso (repertório).** Campo de **observações por música** pro que o ministério inteiro precisa saber —
ex.: *"começa só voz", "repete o refrão 2x", "o tom da guia é Ré, mas tocamos em Dó"*. Como mora **na
própria música** (`song.notes`), **sincroniza junto** (publicar/puxar/compartilhar/backup), então a
anotação chega igual pra todo mundo (zero plumbing — viaja no objeto da música, como o link guia).
- **Editor:** campo "Observações da música (a equipe toda vê)".
- **Player:** aparece como uma **linha discreta abaixo do título** (borda de acento) e **também na
  Apresentação ao vivo** — um cue de arranjo é justamente o que se quer ver no palco. Vazio = nada aparece.
- **Segurança:** renderizada via `textContent` (à prova de XSS por construção — HTML no texto vira literal).
- **298 verificações** (7 novas: salvar/repor no editor, mostrar/esconder no player, visível na
  Apresentação, sem XSS, e a nota viajando no snapshot).

---

## v0.47.0 — Link da versão guia (YouTube) por música, sincronizado
**Recurso (repertório).** Some a dúvida recorrente do ministério — *"qual vídeo a gente segue pra
música X?"*: agora dá pra guardar um **link de referência (versão guia)** em cada cifra, no editor.
Como ele mora **na própria música** (`song.ref`), **sincroniza junto com tudo** — publicar/puxar na
nuvem, compartilhar e backup levam o link automaticamente (mesma mesclagem por `id`/`updatedAt`), então
a equipe inteira vê a mesma referência. (Zero plumbing de sync: viaja porque está no objeto da música.)
- **Editor:** campo "Versão guia (link do YouTube)".
- **Player:** botão **"▶ Versão guia"** no ⚙ Ajustes → "Esta música" (aparece só quando há link; abre
  em nova aba). Fica no ⚙ (aberto de propósito) — sem risco de toque acidental durante a Apresentação.
- **Segurança:** `safeUrl()` normaliza (prepende `https://` num link "pelado") e **só aceita http(s)** —
  `javascript:`/`data:`/lixo viram vazio (fecha XSS por href, inclusive vindo de um `.json` importado).
- **291 verificações** (9 novas: `safeUrl`, salvar/repor no editor, mostrar/esconder no player incl.
  link perigoso, e o link viajando no snapshot).

---

## v0.46.1 — Logo do app também no cabeçalho (dentro do app)
**Ajuste (identidade visual).** A v0.46.0 colocou o ícone na **aba** e na **tela inicial**, mas
**dentro do app** o cabeçalho ainda mostrava só um pontinho dourado + o nome. Agora o **logo**
(monograma "L" + nota musical, violeta) aparece como um **selo arredondado** ao lado do wordmark
"Louvai", na biblioteca.
- **SVG inline** (não `<img>`): nítido em qualquer tela, **funciona offline** e **não depende** do
  arquivo em `louvai-icons/` (o app não quebra se a pasta não estiver hospedada).
- Substitui o `.dot` pelo `.brandlogo` no cabeçalho da biblioteca; as telas de editor seguem com o
  título contextual ("Nova cifra"/"Nova escala").
- **282 verificações** (1 nova: logo presente no cabeçalho).

---

## v0.46.0 — Ícone do app (favicon + tela inicial), sem service worker
**Recurso (identidade visual).** O app ganhou **ícone próprio**: na **aba** do navegador (favicon
SVG + PNG), na **tela inicial do iOS** (`apple-touch-icon`) e na **tela inicial do Android** (via um
`manifest.webmanifest` mínimo). Antes, "Adicionar à Tela de Início" pegava um print genérico.
- Ícone gerado a partir da **identidade real** (monograma "L" serifado + nota musical, violeta sobre
  near-black `#121212`) — prompt em `PROMPT-icone.md`. Arquivos em `louvai-icons/` (PNG 192/512 normal
  + maskable 192/512, apple-touch-180, + SVG-fonte), destravados no `.gitignore` (`!louvai-icons/*.png`).
- `manifest.webmanifest` **mínimo e fork-safe**: `start_url`/`scope`/`id` = `"./"` (funciona sob
  `/louvai/` e em qualquer fork, sem URL cravada); cores `#121212`; ícones com variante `maskable`.
- **Sem service worker** de propósito — esta versão entrega só a **identidade visual**; o
  **instalável + offline 100%** é o **Incremento 1** do `PLANO-pwa.md` (próxima frente).
- **281 verificações** (7 novas: links no head, manifest válido/relativo/maskable, ausência de SW).

---

## v0.45.0 — Repositório já configurado por padrão (membro não cola link)
**Recurso (repertório na nuvem).** O app agora **deriva sozinho o `repoUrl`** do próprio endereço, então
o membro **abre o app hospedado e já puxa/sincroniza sem colar nada**. Antes, mesmo com a equipe partindo
do mesmo GitHub Pages, cada um precisava colar a URL do `louvai.json` à mão — atrito bobo que travava o
"baixar tudo de um link" pra quem só queria as cifras no domingo.
- **`defaultRepoUrl()`** = `new URL("louvai.json", location.href)`: aberto em `usuario.github.io/louvai/`
  vira `usuario.github.io/louvai/louvai.json`. **Sem URL cravada no código** — funciona em qualquer fork.
  A derivação (`deriveRepoUrl(href)`) é **função pura**, ignora `?query`/`#hash` (o `#imp=` de um link
  compartilhado não atrapalha) e devolve **vazio** em `file://` (teste local não tem padrão derivável).
- **`effectiveRepoUrl()`** = link colado explicitamente **tem prioridade**; sem link, cai no padrão
  derivado. Usado em `pullRepo`, `maybeAutoPull` (auto-sync) e `publishRepo` (o líder publica sem colar a
  URL — o token continua obrigatório). **Auto-sync segue opt-in** (desligado por padrão): nada de
  rede-surpresa, só ficou fácil ligar sem colar nada.
- **Folha "Repertório na nuvem"** pré-preenche o campo com o padrão (transparência: o membro vê de onde
  puxa). Campo **igual ao padrão = "sem override"** (`repoUrlFromField`): toca *Atualizar* sem mexer e o
  `settings.repoUrl` **fica vazio**, mantendo a derivação — fork-safe pra sempre (o endereço nunca congela
  no código). Colar um link diferente vira override explícito normalmente.
- **11 novas verificações** (deriva projeto/barra final/drop hash+query/`file://`; prioridade do link
  colado; pré-preenchimento + `repoUrlFromField`; integração auto-sync sem link via padrão derivado).
  **274 verificações**, zero erro de JS.

---

## v0.44.2 — Índice de seções no `<script>` (navegação)
**Organização (sem mudança de comportamento).** Adicionado um **índice de seções** no topo do `<script>`
(`ÍNDICE DO SCRIPT`) que lista, na ordem, os grandes blocos do arquivo único — basta dar Ctrl+F no nome
da seção para pular até ela. Espelha o "Anatomia do louvai.html" do `CLAUDE.md`. Só comentário: nenhuma
lógica ou nome mudou; **263 verificações**, zero erro de JS. *(Fatia segura de uma frente maior de
organização — o refactor completo, com nomes/agrupamento, fica para uma sessão dedicada; ver `ROTEIRO`.)*

---

## v0.44.1 — Correções: data do culto realizado + título/autor na importação
**Correção.**
- **"Culto realizado" usa a DATA da escala**, não o dia do clique. Como a confirmação pode ser feita
  **dias depois** do culto, a recência ("tocada há…") reflete o **dia do culto** (campo Data). Quando a
  escala **não tem data**, usa o dia em que se sinalizou (hoje) como execução — *decisão do dono
  (2026-06-19)*. (A recência já vinha de `buildLastPlayed`/`e.date`; mantido o fallback de hoje só p/
  escala sem data.)
- **Importar "Intro: <acordes>" não vira mais título/autor.** Uma linha de **rótulo de seção seguida de
  acordes** na mesma linha (ex.: `Intro: Em C D Em - Em C D Em`) era capturada como título — e o ` - ` do
  meio ainda virava "Título - Autor". Novo `sectionChordLead` reconhece "rótulo + acordes" (`[Sec]`,
  `Sec:` ou palavra de seção) como **estrutura** — **só** quando o resto é linha de acordes (um título
  real como "Solo na Montanha" não casa) — e encerra o cabeçalho; o traço solto (`-`/`–`/`—`) passou a
  ser **neutro** em linha de acordes. Resultado: título/autor ficam **vazios** pro usuário preencher e a
  linha segue no corpo.
- **263 verificações** (4 novas), zero erro de JS.

---

## v0.44.0 — Modo tela cheia na Apresentação
**Recurso (Apresentação ao vivo).** Botão de **tela cheia** na barra compacta da Apresentação: **maximiza
a cifra** na tela do palco — esconde a barra e a linha de info (cabeçalho) e ainda **pede o Fullscreen do
navegador** (recupera a barra do navegador no Android/desktop; iOS, que não suporta, degrada sem erro).
- Navegar entre músicas segue por **virar-página / ‹ ›**; sair pelo **botão flutuante** no canto — fora da
  zona de toque de virar-página, sem conflito. O Wake Lock mantém a tela acesa.
- Sair do player **ou** sair do fullscreen pelo sistema (Esc/gesto) volta o layout automaticamente.
- `#pv-full` (alterna `maximize`/`minimize`), `#pv-exitfull` flutuante; `setImmersive`/`toggleImmersive`
  (classe `.immersive` em `#view-player`) + Fullscreen API com prefixo `webkit` e `try/catch`.
- **259 verificações** (4 novas: botão presente, esconde barra + mostra sair, pede Fullscreen, sair volta),
  zero erro de JS.

---

## v0.43.2 — Acessibilidade: foco por teclado, alvo de toque e contraste
**Ajuste (acessibilidade).** Fecha os três itens de acessibilidade que sobraram da análise de UI:
- **Foco visível por teclado** (`:focus-visible`): botões, chips, links e os **cards** (lista de cifras/
  escalas e seletor) ganham um anel de foco com o acento — só no foco **por teclado**, não no toque/clique.
  Os cards passaram a ser **acessíveis por teclado** (foco + **Enter/Espaço** ativam), via helper
  `clickable` (`role="button"`/`tabindex=0`).
- **Alvo de toque da tagbar ≥44px:** as `.chip` de tag agora têm `min-height:44px` (eram ~30px) — mais
  fáceis de acertar no palco, com pouca luz.
- **Contraste no escuro:** `--muted` subiu de `#b3b3b3` para `#c4c4c4`, deixando o texto secundário
  (artista, recência, contagens) mais legível sobre o fundo escuro.
- **255 verificações** (4 novas: card focável/role, alvo da chip ≥44px, `--muted`, Enter abre o player),
  zero erro de JS.

---

## v0.43.1 — Tom volta pro tile à esquerda (menor)
**Ajuste (UI/lista).** Refinamento da v0.43.0 a pedido: o tom **não muda de lado** — volta ao **tile à
esquerda do nome** da música (a forma de antes, que o líder preferia), só **menor**: de 46×46px para
**38×38px** (mono, gradiente, acento, como era). Sai o chip `.keypill` à direita que a v0.43.0 tinha
introduzido. O resto da compactação **fica**: card em 2 linhas (título / linha cinza com
artista · recência · tags), `padding`/margem enxutos, `min-height` 56px; altura ~58px (cabem mais
músicas). Helper `songCardInner` volta a montar o `.keytag` à esquerda. **251 verificações**, zero erro
de JS.

---

## v0.43.0 — Lista de músicas mais compacta (tom discreto)
**Recurso (UI/lista).** A tela inicial passa a caber mais músicas: o card de cifra ficou em **duas
linhas enxutas** e o tom deixou de ser um tile grande.
- **Base de pesquisa** (Spotify/Apple Music; OnSong/Planning Center; Material 3): linha de lista de
  duas linhas compacta fica em ~56–60px — **comprime o espaço, não a fonte**; o tom é metadado pequeno
  (rótulo/chip cinza), nunca um elemento volumoso; o **alvo de toque é a linha inteira** (≥44px).
- **Tom:** o tile dourado de **46×46px** virou um **chip discreto `.keypill`** (mono, à direita da
  linha do título) — bem menor, ainda legível e identificável.
- **Card em 2 linhas:** título (+ tom à direita) · uma **linha cinza** com **artista · recência · tags**
  (antes: título / artista / faixa de pílulas empilhada). A recência ("tocada há…" / "nunca tocada") e o
  realce "dar vez" da v0.24.0 ficam **inline** na linha cinza (`<span class="played">`/`.never`).
- **Espaço comprimido:** padding vertical 12→8px, margem entre cards 12→8px, `min-height: 56px`
  garantindo o toque. A altura do card caiu de **~74–100px para ~61px** — cabem ~1–3 músicas a mais por
  tela, sem perder legibilidade.
- O `.keytag` saiu; `playedPill` deu lugar a `songSub`/`songCardInner` — **helper único** usado pela
  lista inicial **e** pelo seletor de músicas da escala (ambos ganharam a forma compacta). O `.escard`
  mantém sua gramática `.c-ttl`/`.c-sub`/`.c-meta .pill`.
- **250 verificações** (5 novas: chip do tom, metadados na `.c-sub`, recência inline, altura ≤70px; o
  teste M4 reescrito p/ o card compacto), zero erro de JS.

---

## v0.42.2 — Conferir tom: valida o tom informado por inteiro
**Correção (detecção de tom).** Pequeno endurecimento surfaçado na re-validação: o `compareKey` só
rejeitava tom informado **vazio** ou que **não começasse** com nota; uma string-lixo que por acaso
começa com letra de nota (ex.: `"Gibberish"` → lia como `G`) ainda era comparada e podia acusar
divergência. Agora o guard valida o **token inteiro** como tom (`^[A-G](#/b)?(m)?$`) — qualquer coisa
fora desse formato vira `lowconf` (não opina), em vez de assumir a nota inicial. Só deixa o recurso
**mais conservador** (nunca cria alarme); na prática o `song.key` vem do seletor controlado, então é
blindagem de borda. **245 verificações** (1 nova), zero erro de JS.

---

## v0.42.1 — Correções pós-validação (alarme falso de tom · sync idempotente)
**Correção.** Uma rodada de validação adversarial (3 validadores) pegou dois defeitos reais nas
entregas v0.41.0/v0.42.0, além de dois ajustes finos:
- **Alarme falso de tom (grave) — cifra terminando no IV ou no V.** A v0.42.0 dava o bônus de
  cadência ao acorde final como se ele fosse a tônica. Na folha de louvor mais comum (I–V–vi–IV
  escrita uma vez, ex.: `C G Am F`), o **IV** (F) ganhava o bônus e era eleito tônica → o recurso
  acusava "Tom informado: C · provável: F" numa cifra de **tom certo** (taxa medida ~13% dos casos;
  pior nas músicas mais tocadas no domingo). **Causa:** acorde de fora do diatônico tinha peso 0; o
  tom verdadeiro (que encaixa **todos** os acordes) não se distinguia do IV-como-tônica (que "erra"
  um acorde). **Correção:** pequena **penalidade** para acorde fora do diatônico (`KW_OFF`) + bônus
  do **1º acorde** equiparado ao do último (`KB_FIRST` 1→2). Agora a tonalidade que encaixa tudo
  vence, e os loops ambíguos caem em `lowconf` (sem alarme). Bateria de regressão com as 6 progressões
  I–V–vi–IV / vi–IV–I–V mais comuns + guarda de que o **mismatch genuíno** continua sinalizando.
- **Sync "criava" novidade falsa (médio).** `mergeSongs`/`mergeEscala` contavam como "atualizada"
  qualquer item com `updatedAt ≥` o local — então **re-puxar o mesmo snapshot** (timestamps iguais)
  contava atualização e o **auto-sync silencioso** soltava um toast a **cada reabertura** do app,
  contrariando a promessa da v0.41.0. **Correção:** sobrescreve no empate (nuvem ganha), mas só
  **conta** quando é **estritamente mais novo**. Re-pull idêntico → "Já está tudo sincronizado"
  (manual) e **silêncio** (auto-sync). Teste: dois pulls do mesmo snapshot.
- **`compareKey` com tom informado vazio/inválido** assumia "C" (podia mascarar um mismatch real) →
  agora retorna `lowconf` (não opina).
- **Contraste do aviso de tom no tema claro:** o `#keycheck` em âmbar herdava a cor de fundo escuro;
  no claro usa um âmbar mais escuro (legível com sol no palco), sem mexer no `--warn` do toast.
- **244 verificações** (6 novas), zero erro de JS. Detalhe da calibragem em `PLANO-validacao-tom.md`.

---

## v0.42.0 — Conferir o tom pelos acordes (recurso opcional)
**Recurso (música/teoria).** Confere se o **tom informado** da música (`song.key`) condiz com os
**acordes escritos** na cifra e, quando não condiz, avisa de forma discreta **qual o informado e
qual o provável** ("Tom informado: G · provável pelos acordes: D"). É **ligável/desligável** em
**⚙ Ajustes da cifra → Afinação → "Conferir tom pelos acordes"** (`settings.checkKey`, **off por
padrão**, como o auto-sync). É só **sugestão** — não altera o tom ("nada salvo no escuro"); o músico
decide.
- **Como detecta (teoria pesquisada):** `detectKey(chords)` pontua as **24 tonalidades** (12 maiores
  + 12 menores) por **pertencimento diatônico ponderado**. Tabelas de graus diatônicos `DIA_MAJ`
  (I ii iii IV V vi vii°) e `DIA_MIN` = **união menor natural ∪ harmônica** (aceita o **V maior/V7** e
  o **vii°** da harmônica, além do v/VII naturais — senão músicas menores com V7→i cairiam "fora do
  tom"). A **qualidade tem que casar com a função** (um "Em" é vi de G; um "E" maior não é). **Tônica
  e dominante pesam mais**; o **1º e (sobretudo) o último acorde** dão bônus de cadência — é o que
  separa uma tonalidade da sua **relativa** (mesmas notas, só muda quem é a tônica). Acorde de fora
  (emprestado/secundário) **não pontua mas não penaliza**, então uma ponte cromática não derruba a
  detecção. Reusa `parseChord`/`chordIntervals` (fonte da verdade, regra nº3).
- **Comparação tolerante:** `compareKey(informed, detectado)` → `ok` | `relative` | `mismatch` |
  `lowconf`. **Relativa** (C × Am) e **baixa confiança** (poucos acordes ou progressão ambígua)
  **nunca** viram alarme — honestidade acima de falso-positivo. Só `mismatch` (divergência clara, com
  confiança) acende o aviso.
- **Onde sinaliza:** linha discreta `#keycheck` no ⚙ Ajustes (sob o Tom), cor de **aviso** suave (não
  vermelho — é sugestão). Vale também na importação: ao colar com o recurso ligado, se o "Tom:" do
  texto destoa dos acordes, o toast avisa ("Tom G? os acordes sugerem D").
- **De quebra:** o **palpite de tom da importação** (quando o texto não traz "Tom:") deixou de ser o
  ingênuo "primeiro acorde = tom" e passou a usar `detectKey` (último acorde + função pesam) — com
  fallback pro 1º acorde se a detecção for incerta.
- **Limites assumidos:** sem duração de acorde nem modulação seção-a-seção (centro tonal único, como
  as ferramentas pop); modulação real vira confiança baixa → sem alarme. Os pesos
  (`KW_TONIC`/`KW_DOM`/`KW_DIA`/`KB_FIRST`/`KB_LAST`) são heurísticos e **ajustáveis** — os testes
  travam o **comportamento**, não os números. Ver `PLANO-validacao-tom.md` (teoria + fontes).
- **238 verificações** (17 novas: maior/menor/relativa-por-cadência/sus-add/emprestado/secundário/
  grafia-bemol; `ok`/`relative`/`mismatch`/`lowconf`; `songChords`; toggle off/on/persistência/tom-
  certo; e o palpite da importação), zero erro de JS.

---

## v0.41.0 — Sincronizar diz quantas músicas e escalas vieram/foram
**Recurso (nuvem).** Ao sincronizar, o app agora informa **a contagem** — tanto no **download**
("Atualizar do link" / auto-sync) quanto no **upload** ("Publicar na nuvem"). Antes o pull dizia
"Atualizado: N cifra(s)" e o publish só "Publicado na nuvem"; faltava clareza de quanto rolou.
- **Download (pull):** com novidade, `toast` **"Sincronizado: +2 músicas, +1 escala"** (ordem:
  músicas novas → músicas atualizadas → escalas novas → escalas atualizadas). Sem nada novo, o pull
  **manual** diz **"Já está tudo sincronizado"** (antes mostrava "Atualizado: 0 cifra(s)", confuso);
  o **auto-sync silencioso** continua **calado** quando não há novidade (só fala quando há).
- **Upload (publish):** no sucesso, `toast` **"Publicado: 12 músicas e 3 escalas"** (o total que foi
  pra nuvem — responde "quantas foram") + um **delta opcional** entre parênteses quando há entradas/
  saídas: **"(cifras +1 · escalas −1)"**.
- **Plural pt-BR** correto via helper `pl(n,sing,plur)` ("1 música" vs "3 músicas", "1 escala" vs
  "2 escalas").
- **Como:** as contagens já existiam — `mergeSongs` devolve `{added, updated}`, `diffRepo` conta
  cifras/escalas +/− por id. Faltava (a) contar **escalas atualizadas**: `mergeEscala` passa a
  devolver `"add"|"upd"|""` (em vez de booleano) e o `doImport` soma `escUpd`; e (b) surfaçar tudo
  nos toasts via `pl()` e o novo `pubLabel(d)`.
- **Assimetria honesta:** o **upload não reporta "atualizadas"** — o `diffRepo` compara presença de
  `id` (entrou/saiu), não conteúdo; então o publish fala "total enviado + novas/removidas", e só o
  download distingue "atualizadas". (Não é bug; é o que o diff sabe.)
- **221 verificações** (12 novas: download com novidade/singular/atualizadas/escala-atualizada/sem-
  novidade/silencioso-com-e-sem-novidade; upload 1ª-vez/singular/delta/remoção/só-atualização),
  zero erro de JS.

---

## v0.40.1 — "Intro" não vira mais o artista na importação
**Correção (importar colando).** Ao colar uma cifra, o cabeçalho do `parseImport` junta até
duas linhas (título e artista) e só parava ao encontrar uma linha de acordes, uma seção
(`isSectionLine`) ou um `[...]`. Como o `isSectionLine` só reconhece seção com **colchetes**
(`[Intro]`) ou **dois-pontos** (`Intro:`), um rótulo de seção **"pelado"** — sem nenhum dos dois,
como `Intro`, `Introd.` ou `Verso 1` — não interrompia o cabeçalho e era capturado como **artista**.
- **Causa-raiz:** confirmado que `Introd.:` (com dois-pontos) **já** funcionava; o que escapava era a
  forma sem dois-pontos/colchetes (`Intro`, `Introd.`, `Introdução`, `Verso 1`, `Solo`, `Refrão`…).
- **Correção cirúrgica:** nova lista curada `SECTION_WORDS_RE` (rótulos pt-BR comuns, com abreviação,
  acento e número opcionais) usada **só no cabeçalho do `parseImport`**, com guarda `leading.length>=1`
  — encerra o cabeçalho num rótulo pelado **a partir da 2ª linha** (assim a 2ª linha "Intro" não vira
  artista), mas **preserva** um título que por acaso seja uma palavra de seção (ex.: música chamada
  "Introdução").
- **`isSectionLine` fica intacta** (continua exigindo `[ ]` ou `:`): a exibição (`renderCifra`) e o
  corretor (`lintCifra`) não mudam, então uma palavra solta da **letra** nunca passa a ser destacada
  como seção no player. Parser de importação é generoso; render é conservador.
- **Regressão coberta:** 8 verificações novas (Intro solta, `Introd.`, `Introd.:`, `Verso 1`, título
  "Introdução" preservado, artista legítimo intacto, "Solo Deo" ainda é artista, `isSectionLine`
  inalterada). **209 verificações**, zero erro de JS.

---

## v0.40.0 — Ordenar a lista de cifras (alfabética · recência · menos tocadas)
**Recurso (biblioteca).** Um seletor de ordem na lista de cifras, usando a recência da v0.24.0
("última vez que tocamos", derivada das escalas confirmadas).
- Botão **`#sortBtn`** no cabeçalho da lista (ao lado da contagem) abre a folha **"Ordenar por"**
  com três modos (o atual marcado com ✓):
  - **Alfabética (A–Z)** — padrão.
  - **Tocadas recentemente** — as tocadas há menos tempo no topo; nunca tocadas por último.
  - **Menos tocadas (dar vez)** — nunca tocadas no topo, depois da mais antiga para a mais recente.
- A preferência **persiste** (`settings.sortMode`); o botão mostra o modo atual com ícone `arrow-up-down`.
- Reusa `buildLastPlayed()`; nada de dado novo. Degrada bem sem escalas confirmadas (recência vira A–Z).
- **201 verificações** (6 novas: os 3 modos, rótulo do botão, folha com 3 opções, persistência), zero erro de JS.

---

## v0.39.0 — Pull lê o commit atual (sem atraso do GitHub Pages)
**Recurso/correção (nuvem).** Resolve o "sincronizei e veio o arquivo velho". O pull lia o **link do
GitHub Pages**, que é servido por CDN **e** depende de um *rebuild* do site após cada commit — logo
após "Publicar", o Pages ainda entrega a versão anterior por um tempo, mesmo com fura-cache. (Não
era cache do navegador: o fetch do app já usa `cache:"no-store"` + `?t=` único.)
- **`getRepoText(url)`:** quando a URL é do GitHub, o pull lê o **conteúdo do commit atual** pela
  **API Contents** (`api.github.com`, reusa `ghRepoFromUrl`/`ghGetCurrent`) — reflete a publicação
  **na hora**, sem esperar o rebuild do Pages. Usa o token se houver (líder; evita o limite de 60/h).
- **Fallback preservado:** em rate-limit (403), erro, arquivo inexistente (404) ou host **não-GitHub**,
  cai para o `fetch` do link como antes — nunca fica pior que hoje.
- **Indicador de versão/idade:** "Publicar" carimba `publishedAt` no snapshot; ao puxar, o app guarda
  `repoCloudApp`/`repoCloudAt` e o status mostra **"nuvem vX · publicada há Y"** — confiança visual de
  que veio o atual.
- Vale para o pull manual **e** para o auto-sync (boot + voltar pro app).
- **195 verificações** (3 novas: lê pelo commit, guarda versão/idade, fallback não-GitHub), zero erro
  de JS. (Stubs dos testes M6/auto/voltar passaram a usar host não-GitHub, já que o caminho GitHub
  agora fala com a Contents API — coberto pelo teste próprio.)

---

## v0.38.0 — Auto-sync também ao voltar pro app
**Recurso (nuvem).** Estende o "Sincronizar ao abrir" (v0.37.0): além do boot, o pull silencioso
também roda **ao voltar para o app** (quando a aba/janela fica visível de novo), no
`visibilitychange` que já reacendia a tela no player.
- Pendurado no handler de `visibilitychange` existente: ao ficar visível, `maybeAutoPull({throttle:true})`.
- **Throttle de 1 min** (`AUTO_SYNC_COOLDOWN`/`lastAutoSync`): alternar de app rapidinho **não**
  fica martelando o GitHub — só busca de novo passado o intervalo. O boot continua sem throttle.
- Mesmo comportamento silencioso/idempotente/mão-única e a mesma prioridade do `#imp=`.
- **192 verificações** (2 novas: puxa ao voltar, throttle bloqueia reabertura imediata). Também
  estabilizei um teste flaky do auto-sync (baseline de sheet fechado — era estado global de outro
  teste, não do recurso), confirmado em 6 execuções limpas.

---

## v0.37.0 — Sincronizar ao abrir (auto-sync do repertório, habilitável)
**Recurso (nuvem).** Opção para **puxar o repertório da nuvem automaticamente ao abrir o app** —
assim a equipe pega as novidades (cifras **e escalas**) sem precisar lembrar de "Atualizar do link".
- **Toggle "Sincronizar ao abrir o app"** no cartão *Baixar* do Repertório na nuvem
  (`settings.autoPull`, **desligado por padrão**).
- No boot, se ligado e houver link salvo, roda um **pull silencioso** (`maybeAutoPull` →
  `pullRepo({silent:true})`): **sem skeleton**, **sem folha de conflito**, **sem erro barulhento**
  se estiver offline; toast discreto **só quando há novidade** ("Sincronizado: +2 cifras, +1 escala").
- **Não-interativo e idempotente:** usa a política "manter as minhas" (não duplica cifras de título
  repetido, remapeia a referência da escala) — abrir o app várias vezes não cria cópias.
- **Mão única** preservada (puxa, nunca escreve sozinho). Um link `#imp=` em importação tem
  prioridade (o auto-sync não atropela).
- **Por que também ajuda no "publiquei e a escala não apareceu":** o snapshot da nuvem **sempre**
  trouxe cifras + escalas (`fullEnvelope`/`louvai-full`); o que costuma falhar é **operacional** —
  esquecer de puxar, ou cancelar a folha de conflito de título no "Atualizar do link". O pull
  automático e não-interativo remove essas duas armadilhas.
- **190 verificações** (4 novas: traz escala, silencioso/sem duplicar, idempotente, toggle persiste),
  zero erro de JS.

---

## v0.36.1 — Limpeza pós-auditoria (coerência da fonte única de ícones)
**Correção (interface/coerência).** Auditoria das Ondas 1–3 (planejado × entregue) não achou gaps
funcionais; apontou só um resíduo cosmético: os dois `<span class="mag">` ainda traziam o emoji `🔍`
literal no HTML (sobrescrito por `paintIcons()` no boot). Para fechar 100% o princípio da **fonte
única de ícones** (Onda 2), os spans agora nascem vazios e são pintados só pelo `icon("search")` —
como todos os outros botões. Sem mudança visual (o SVG já era o que aparecia). 186 verificações.

---

## v0.36.0 — Skeleton de carregamento no "Atualizar do link" (Onda 3 · M6)
**Recurso (interface).** Sétimo e último item da Onda 3 (M6 de `ANALISE-ui.md`). **Percepção de
velocidade** onde existe espera de verdade: ao puxar o repertório de um link (rede).
- **Placeholders pulsantes** (`.skel`/`.skel-card`) na lista enquanto o `pullRepo` busca a rede;
  somem quando o repertório chega (e a lista é restaurada se a busca falha).
- **Decisão honesta sobre o "ao abrir o player":** a abertura do player é **síncrona** (sem espera),
  então um skeleton ali só piscaria 0 frames e arriscaria a **medição do Modo Página** — o aviso do
  próprio plano. Por isso o skeleton fica no caminho que realmente espera (o pull), não no player.
- **Respeita `prefers-reduced-motion`** (a pulsação some sob "reduzir movimento"; o placeholder
  estático permanece).
- **186 verificações** (2 novas: skeleton ao buscar, some ao chegar), zero erro de JS.
- **Fecha a Onda 3** do `PLANO-ui.md` (M2·M4·M5·M3·M7·M8·M6) → encerra o polimento de UI em ondas
  (1·2·3). Falta a validação visual no celular (palco, dark/light).

---

## v0.35.0 — Progresso do culto na Apresentação (Onda 3 · M8)
**Recurso (interface).** Sexto item da Onda 3 (M8 de `ANALISE-ui.md`). No modo Apresentar dava pra
saber a posição só lendo "2 de 5". Agora uma **barra fininha de progresso** no topo da `#presentbar`
mostra **onde estamos no culto** de relance, sem ler número.
- Faixa de 3px (`.pb-progress`) com preenchimento em acento; largura = (música atual / total).
- Enche conforme avança pelas músicas da escala; cheia na última.
- Atualizada no `updatePresentBar` (junto do "X de Y") — `aria-hidden` (o número já anuncia ao leitor).
- **184 verificações** (2 novas: cheio na última, ~50% na 1ª de 2), zero erro de JS.

---

## v0.34.0 — Entrada da lista com stagger (Onda 3 · M7)
**Recurso (interface).** Quinto item da Onda 3 (M7 de `ANALISE-ui.md`). Os cards apareciam "secos",
todos de uma vez. Agora a lista **entra com um stagger sutil** (opacidade + leve subida), dando a
sensação de "lista viva" que sinaliza app pronto.
- **Só na primeira pintura** de cada lista (cifras e escalas): re-render por busca/filtro **não**
  re-anima (evita o pisca-pisca a cada tecla). Controlado por um flag (`staggered`) + helper
  `staggerIn`.
- Escalonamento de ~28ms por card (limitado aos primeiros), `@keyframes cardIn` em ~260ms.
- **Respeita `prefers-reduced-motion`:** a duração some sob "reduzir movimento" (regra global).
- **182 verificações** (2 novas: anima na 1ª pintura, não re-anima no filtro), zero erro de JS.

---

## v0.33.0 — Arrastar para fechar sheets (Onda 3 · M3)
**Recurso (interface).** Quarto item da Onda 3 (M3 de `ANALISE-ui.md`). O `.grip` (a alcinha no topo
de cada sheet) sugeria que dava pra arrastar, mas o sheet só fechava pelo fundo escuro — uma
promessa de affordance não cumprida.
- **Gesto de arrastar para fechar** em todos os sheets (Ajustes, Compartilhar, Repertório, seletor,
  colar): segura no **grip** ou no **cabeçalho** e puxa pra baixo. Segue o dedo 1:1.
- **Limiar de ~90px:** passou disso, fecha; soltou antes, **volta com mola**.
- Pega só no grip/cabeçalho — **nunca** sequestra a rolagem do corpo do sheet nem os campos/botões.
- A volta/fechamento usam a transição do CSS, então **respeitam `prefers-reduced-motion`**
  (sob "reduzir movimento" o gesto continua funcionando, sem animação).
- **180 verificações** (2 novas: arraste longo fecha, arraste curto volta), zero erro de JS.

---

## v0.32.0 — Repertório na nuvem reorganizado (Onda 3 · M5)
**Recurso (interface).** Terceiro item da Onda 3 (M5 de `ANALISE-ui.md`). O `#reposheet` era o sheet
mais longo e denso do app: link, exportar, token e publicar empilhados num scroll só, sem hierarquia
— intimidante pra equipe que só quer **baixar**.
- **Dois cartões claros:** **"Baixar do link (equipe)"** (link + status + "Atualizar do link") e
  **"Publicar (líder)"**.
- **Publicar recolhido por padrão** (`<details>` nativo, acessível por teclado): a maioria da equipe
  só baixa e não vê o fluxo de token. Abre **sozinho** quando já existe um token salvo (líder).
- Dentro de Publicar: "Exportar tudo (arquivo .json)", o token e "Publicar na nuvem"/"Remover token".
- Sem mudança de lógica — IDs e handlers preservados; só estrutura/hierarquia visual.
- **178 verificações** (3 novas: cartões, recolhido sem token, aberto com token), zero erro de JS.

---

## v0.31.0 — Linguagem de card unificada (Onda 3 · M4)
**Recurso (interface).** Segundo item da Onda 3 (M4 de `ANALISE-ui.md`). A lista de cifras
(`.songcard`) e a de escalas (`.escard`) eram **telas irmãs com gramáticas visuais diferentes**:
a de escalas já usava pílulas de metadado; a de cifras empilhava tags e recência como texto solto
em níveis muito próximos (16,5/13,5/11,5/11,5px), deixando o card "denso e sem ritmo".
- **Mesma gramática nas duas telas:** **título → subtítulo → faixa de metadados em pílulas**
  (`.c-ttl` / `.c-sub` / `.c-meta` + `.pill`). Dois níveis de leitura, não quatro.
- **Cifra:** tags viram **pílulas** (`.pill.tag`) e "tocada há…/nunca tocada" vira uma pílula
  (`.pill.never` com acento, pra "dar vez" às nunca tocadas) — tudo numa faixa só.
- **Escala:** nº de músicas, duração e equipe usam a **mesma** `.pill` (some o `.estag` próprio).
- **Respiro 8pt:** padding/margens dos cards em múltiplos de 8 (`--sp-*`), raios e tipografia em
  tokens (`--fs-*`, `--r-sm`/`--r-pill`) — fim dos `11/13,5/15px` soltos. Interno ≤ externo.
- **175 verificações** (2 novas: songcard e escard na mesma gramática), zero erro de JS.

---

## v0.30.0 — ⚙ Ajustes em seções (Onda 3 · M2)
**Recurso (interface).** Primeiro item da Onda 3 do `PLANO-ui.md` (M2 de `ANALISE-ui.md`). O sheet
"Ajustes da cifra" era uma lista vertical de 8 linhas com o mesmo peso visual — afinação, leitura e
ações misturadas. Por que importa: no palco, na penumbra, achar o controle certo de relance fica
mais rápido quando eles estão agrupados.
- **Três seções com subtítulo:** **Afinação** (Tom · Capo · Tamanho da fonte), **Leitura** (Modo de
  leitura · Só letra · Tablaturas · Barra de auto-scroll) e **Esta música** (Editar · Enviar).
- Subtítulos discretos (`.sheetsec`, caixa-alta, acento suave, divisória fina no topo de cada grupo).
- **Editar/Enviar** viram uma **linha de ações** que ocupa a largura (`.ctrl.actions`), em vez do
  rótulo redundante "Música".
- **IDs e handlers preservados** (só reordenação + subtítulos) — nada de comportamento mudou.
- **173 verificações** (3 novas: 3 seções, IDs preservados, linha de ações), zero erro de JS.

---

## v0.29.0 — Ícones SVG inline unificados, Onda 2 (cara de app pronto)
**Recurso (interface).** Segunda onda do `PLANO-ui.md` (item M1 de `ANALISE-icones.md`): o
maior salto "protótipo → produto". Por que: o app misturava **emoji coloridos** (`🔗 ☁ 🗑 🎵 🔍`,
que mudam de desenho entre Android/iOS/Windows e fogem da paleta) com **glifos monocromáticos**
e uma **família de setas quase idênticas** (`↥ ↧ ↗ ↑ ↓`) usadas para coisas diferentes — a maior
fonte de ambiguidade no palco com pouca luz.
- **Fonte única de ícones:** objeto `ICONS` (paths Lucide, MIT) + helper `icon(name[,cls])` que
  devolve um `<svg class="ic-svg" stroke="currentColor">` — assim como `parseChord` é a fonte
  única dos acordes. `currentColor` faz o ícone **herdar o tema** nos dois modos, sem emoji fora
  de paleta. `paintIcons()` pinta os botões estáticos no boot.
- **Conjunto coeso (traço 2px):** voltar `arrow-left`, estrutura `list-music` (não confunde com
  "menu"), ajustes `sliders`, compartilhar `share-2` (some o `↗` de "abrir externo"), enviar
  arquivo `file-down`, link `link`, nuvem `cloud`/`cloud-upload`, editar `pencil`, apresentar/
  rolar `play`/`pause`, tema `sun`↔`moon`, excluir `trash-2`, buscar `search`, copiar `copy`,
  mover `chevron-up`/`down`, importar `download`/restaurar `upload`, abas `music`/`calendar-days`.
- **Ambíguos resolvidos:** `𝄞` (só-letra) → `type` (texto), `≣` (tabs) → linhas de tablatura;
  `↗` vs `🔗` nos sheets viram `file-down` (arquivo) vs `link` (link), distintos.
- **Exceções deliberadas (língua do músico, ficam texto):** `♯`/`♭` (tom), `A−`/`A＋` (fonte),
  `−`/`＋` (capo) e o `＋` de "Novo".
- **Acessibilidade:** `aria-hidden` no `<svg>`, `aria-label` no `<button>`; toggles seguem com
  `aria-pressed`; alvo de toque ≥48px preservado (o SVG menor não reduz a área).
- **Teste:** o smoke valida `icon()`/`ICONS`, botões só-ícone sem glifo de texto, botões
  ícone+rótulo (`.ic-tx`) com texto preservado, abas/lupa/itens de sheet em SVG e o ícone do
  estado vazio (`.eic`). **170 verificações**, zero erro de JS.

---

## v0.28.0 — Polimento de UI, Onda 1 (cara de app pronto)
**Recurso (interface).** Primeira onda do `PLANO-ui.md` (insumo: `ANALISE-ui.md`/`ANALISE-icones.md`).
- **Fundação de tokens:** escala tipográfica (`--fs-*`), grade 8pt (`--sp-*`) e raios
  (`--r-sm`/`--r-pill`) — aplicados nos componentes tocados (a cifra mono fica fora).
- **Tom em destaque (G4):** na linha do player, o "Tom: X" vira mono + acento (`.tomhi`) — a
  info mais olhada no palco para de se esconder no cinza.
- **Toast tipado e acessível (G6):** `toast(msg, tipo)` com faixa de cor (sucesso/erro/aviso),
  erro dura mais, `role="status"`/`aria-live`; principais toasts (nuvem/import/salvar) tipados,
  sem depender de emoji.
- **Estados vazios certos (G7/G8):** busca sem resultado tem mensagem própria + "Limpar busca";
  vazios de cifras/escalas têm ícone próprio e **botão de ação embutido**.
- **Acorde legível no claro (G9):** chip/halo violeta translúcido no `.light` — não some com sol
  no palco de manhã.
- **Ícone de Backup (1ª onda de ícones):** `↥` → **`archive` (SVG)** e a entrada renomeada para
  **"Repertório"**; `↧` → `download` (SVG). Some a confusão do par de setas. (Migração total pra
  SVG é a Onda 2.)
- **163 verificações**, zero erro de JS.

---

## v0.27.3 — Correção: folha de publicar empilhava e o "publicado" não aparecia
**Bugfix (nuvem/UI).** Ao tocar "Publicar na nuvem", a confirmação (e os detalhes) abriam
**atrás** da folha "Repertório na nuvem" — porque a folha **não era fechada** antes. Como o
`#reposheet` vem depois do `#sheet` no HTML (mesmo `z-index`), ele **pintava por cima** da
confirmação; e a folha aberta deixava o **toast "Publicado ✓"** passar despercebido.
- **Correção:** `publishRepo` agora **fecha a folha da nuvem** (`closeRepoSheet`) **antes** de
  abrir a confirmação — sem empilhamento. O toast de sucesso ficou explícito: **"Publicado na
  nuvem ✓ (+N −M cifras)"**, agora visível.
- **Regressão:** teste cobre o fluxo real (abrir a folha → tocar Publicar) e verifica que a folha
  **fecha** ao abrir a confirmação e que o **toast de envio** aparece após confirmar.
  **157 verificações**, zero erro de JS.

---

## v0.27.2 — "Ver detalhes" no diff de publicação (nomes que entram/saem)
**Recurso (nuvem).** A confirmação de publicar (v0.27.1) mostrava só **contagens**. Agora tem
**"Ver detalhes (nomes)"**: uma folha rolável listando os **títulos** das cifras/escalas que vão
**entrar (+)** e **sair (−, em vermelho)** — dá pra conferir item a item antes de gravar (e
publicar dali mesmo). Reforça a rede de segurança: você vê exatamente *quais* músicas sairiam da
nuvem se publicasse de um aparelho desatualizado.
- **Por dentro:** `diffRepo` agora devolve os **nomes** (`sAddN`/`sRemN`/`eAddN`/`eRemN`, não só
  contagens); `showPublishDetails` monta a folha (cap de 60 por lista; removidas com `.danger`).
- **Testes:** confirmação oferece "Ver detalhes"; a folha lista o nome que entra e o que sai.
  **155 verificações**, zero erro de JS.

---

## v0.27.1 — Diff ao publicar (quantas cifras +/− e confirmação)
**Recurso/segurança (nuvem).** Publicar agora **mostra o que vai mudar** antes de escrever — e
isso é também uma **rede de segurança**.
- **Antes de escrever:** o app busca o arquivo atual da nuvem (o mesmo GET que pega o `sha` traz
  o **conteúdo**) e **compara por `id`** com o que vai enviar. Abre uma **confirmação** com o diff:
  *"Publicar na nuvem? **(+3 −1 cifras)**"* + nota *"Cifras: +3 / −1 · Escalas: +1 / −0"*.
- **Proteção real:** se você publicar de um aparelho **desatualizado** (esqueceu de "Atualizar do
  link"), o diff mostra **"−40 cifras"** e o aviso **"vai REMOVER itens da nuvem — você atualizou
  antes?"** → dá pra **cancelar** antes de sobrescrever o repertório da nuvem com menos do que ele
  tinha. "Nada salvo no escuro" aplicado à publicação.
- **1ª publicação:** "Publicar pela 1ª vez? (N cifras, M escalas)". Sucesso → toast
  *"Publicado ✓ (+3 −1 cifras)"*.
- **Por dentro:** `ghGetCurrent` (lê `{sha, data}` decodificando o base64 do GitHub), `diffRepo`
  (conta +/− de cifras e escalas por `id`), `diffLabel`/`diffNote`, e `doPublish` (PUT + retry no
  409) separado da confirmação. Erros de token/rede seguem tratados.
- **Testes:** confirmação aparece **antes** de escrever; diff +1/−1 e o aviso de remoção; nada é
  publicado sem confirmar; confirmar dispara o PUT com `Authorization` + snapshot. **153 verificações**.

---

## v0.27.0 — Publicar na nuvem (editar no celular → escrever no louvai.json)
**Recurso (compartilhar, sem backend nosso).** Fecha o ciclo da nuvem: a v0.26.0 **puxava**;
agora o líder **publica** o `louvai.json` **direto do aparelho**, via **API do GitHub** (que
aceita escrita do navegador). O fluxo do líder vira **editar → Publicar**; a equipe segue puxando.
- **Token fino, só no aparelho:** o líder cria um *fine-grained token* (escopo: o repo do app,
  **Contents: escrever**) e cola no app. Fica no `localStorage` **do aparelho**, **nunca no
  código** (que é público) — só conversa **direto com o GitHub** (HTTPS) ao publicar. Há
  **"Remover token deste aparelho"**; e dá pra **revogar** no GitHub a qualquer momento.
- **Publicar:** `publishRepo()` deriva `owner/repo/path` da própria URL de pull (`ghRepoFromUrl`),
  pega o `sha` atual (GET) e escreve (PUT) o snapshot `louvai-full` em **base64 padrão**
  (`bytesToB64`). A **1ª publicação cria** o arquivo (404 → cria), sem upload manual.
- **Conflito tratado:** se o `sha` estiver velho (mudou na nuvem), rebusca e tenta de novo;
  persistindo → "Mudou na nuvem — atualize e tente de novo". Sem internet / token inválido /
  URL não-GitHub → toasts honestos, sem quebrar.
- **Folha "Repertório na nuvem"** ganhou o bloco **Publicar (líder)**: campo do token (oculto),
  "Publicar na nuvem", "Remover token", e a linha de status mostra *baixou…/publicou…*.
- **Limites (MVP):** *last-write-wins* (com retry no 409); sem OAuth (é o PAT, simples pro caso
  de **um** líder); a equipe **não** publica (só pull). Ver `PLANO-publicar-nuvem.md`.
- **Segurança:** token **fino + single-repo + Contents only + com validade + revogável** — pior
  caso se vazar: escrever naquele único repo (reversível). O app já escapa saída (`esc()`, v0.13.2).
- **Testes (sem rede real):** `ghRepoFromUrl`, `bytesToB64`, e `publishRepo` com `fetch`
  **stubado** (confere GET sha → PUT com `Authorization` + `content` base64), além de sem-token /
  URL não-GitHub / remover token. **149 verificações**, zero erro de JS.

---

## v0.26.0 — Repertório + escalas por link (pull do GitHub Pages)
**Recurso (importar/compartilhar, sem backend).** Um **retrato completo** do ministério —
cifras **e** escalas — publicado num arquivo só, que a equipe **puxa** por um link. Celular
novo pega tudo de uma vez; a equipe atualiza de tempos em tempos. **Mão única:** o líder
**publica**, a equipe **baixa** (escrever de volta exige login → fase online).
- **Snapshot único `louvai.json`:** novo **"Exportar tudo (pra publicar)"** gera o envelope
  `louvai-full` = `{songs, escalas}` (cifras uma vez; escalas referenciam por `id` → arquivo
  compacto). O líder sobe esse arquivo no GitHub Pages (ao lado do `index.html`); o git
  **versiona** o repertório de graça.
- **"Atualizar do link":** nova folha **"Repertório na nuvem"** (no Backup) com o campo da URL,
  "Atualizar agora" e "Exportar tudo". `pullRepo()` faz `fetch` com **fura-cache** (CDN não
  serve versão velha) e joga no `importJSON` — que agora entende `louvai-full` e **mescla cifras
  E escalas** (dedup por `id`/`updatedAt`, com o aviso de título duplicado da v0.22.0).
- **Sinergia:** como o `done` ("Culto realizado") e a equipe (`team`) viajam no snapshot, a
  recência **"última vez que tocamos"** (v0.24.0) fica igual pra equipe quando o líder publica.
- **GitHub, não Drive:** o GitHub Pages serve com CORS liberado (o navegador lê); o Drive
  bloqueia por CORS na leitura e exige OAuth pra escrever — por isso não serve pro pull.
- **Complementar ao link de WhatsApp (v0.21.0):** aquele empurra *a escala de hoje agora*;
  este puxa *o retrato completo* (novo aparelho / refresh).
- **Erros honestos:** sem internet → "Não consegui buscar — sem internet?"; conteúdo que não é
  repertório → "O link não tem um repertório válido". Nada quebra.
- **Limites (MVP):** mão única (pull); publicar é manual; **apagar não propaga** (mescla só
  adiciona/atualiza); arquivo público **com os nomes da equipe** (escolha do dono); funciona
  melhor se a equipe **partir do snapshot do líder** (ids alinhados). Ver `PLANO-repertorio-link.md`.
- **Por dentro:** `fullEnvelope`/`exportFull`, `pullRepo` (+`settings.repoUrl`/`repoPulledAt`),
  `openRepoSheet`, `mergeEscala` (extraído) e o ramo `louvai-full` no `importJSON`/`doImport`.
  **138 verificações**, zero erro de JS.

---

## v0.25.0 — Diagramas de acorde (pegada ao tocar no acorde)
**Recurso (qualidade da cifra).** Tocar num acorde no player abre um **popover com a pegada**
no violão — fecha o Tema C. Aliado ao princípio "uma pegada errada é pior que nenhuma".
- **Híbrido (decisão do dono):** formas abertas **curadas e verificadas à mão** (C, A, G, E, D,
  Am, Em, Dm, os 7/m7/7M/sus comuns e slashes como C/E, D/F#, G/B) + um **motor de templates
  móveis** (pestanas E-shape/A-shape) que cobre maj/m/7/m7/maj7/sus4/sus2 nos 12 tons. O que o
  motor não voiceia com segurança → **"sem diagrama"** honesto.
- **Reusa a fonte da verdade:** `parseChord` (raiz/qualidade/baixo) e `NOTE_IDX`. No player o
  texto do acorde já é a **forma com capô** (`ctxShape`), então o diagrama mostra a pegada que
  a pessoa **realmente faz** — sem recalcular capô.
- **`7M` = sétima maior (pt-BR):** o `chordIntervals` trata `7M`/`M7`/`maj7` como sétima maior
  e `7` sozinho como dominante.
- **Render SVG** tema-aware (claro/escuro): grade 6×5, bolinhas, `x`/`o`, **pestana** e número
  da casa-base. **Toque no acorde** abre o popover (na rolagem e na página, sem virar página);
  tocar fora fecha.
- **Validação por NOTAS (o teste forte):** o teste **calcula as notas que cada forma gera** e
  confere que são só notas do acorde e contêm a raiz — para as 12 raízes × qualidades **e para
  todas as formas curadas**. Pegada com nota errada **não passa no CI**.
- **Limites honestos (MVP):** uma posição por acorde; `dim`/`aug`/`m7b5`/`6` só quando há forma
  curada (senão "sem diagrama"); slash exótico mostra a forma base; só violão padrão. Outras
  posições, cavaco/ukulele e afinações ficam pra incrementos futuros (ver `PLANO-diagramas-acorde.md`).
- **Por dentro:** `OPEN`, `chordIntervals`, `qualityFamily`, `TPL_E`/`TPL_A`, `placeTemplate`,
  `fingering`, `chordSvg`, `showChordDiagram`. **132 verificações**, zero erro de JS.

---

## v0.24.0 — "Última vez que tocamos" (derivado das escalas confirmadas)
**Recurso (repertório / uso ao vivo).** Mostra, em cada cifra, **quando foi tocada pela
última vez** — pra não repetir a mesma música todo domingo e dar vez às esquecidas.
- **A sutileza que faz a diferença (apontada pelo dono):** a **escala é um plano, não um
  registro**. O ministro monta pro ensaio; se uma música não engata, troca por outra. Contar
  "tocou" só porque estava na escala **inflaria** a recência. Então só conta como tocada a
  música que está numa escala marcada **"Culto realizado"** — porque os ajustes acontecem no
  ensaio e o que permanece na escala é o que vai ao culto.
- **Confirmar:** botão **"Marcar culto como realizado"** no detalhe da escala (vira
  "✓ Culto realizado"); guarda `e.done`. Só escalas confirmadas com data entram na conta.
- **Onde aparece:** na **lista de cifras** e no **seletor ao montar a escala** (onde "evitar
  repetir" mais ajuda): "tocada hoje / há 3 dias / há 2 semanas / há 4 meses…" ou
  **"nunca tocada"** (com leve destaque). "Nunca tocada" só aparece quando **já existe alguma
  escala confirmada** — sem isso, não polui.
- **100% derivado, sem migração:** a fonte é escala + data + `done`. `e.done` viaja no
  exportar/importar (escala antiga sem o campo = não confirmada, não conta até você marcar).
- **Fora de escopo (próximo):** **ordenar** por menos tocadas (Tema D) — aqui é só mostrar.
- **Por dentro:** `buildLastPlayed()` (mapa songId→data, só `done`), `fmtPlayed`, `playedLine`,
  `todayISO`; botão `#es-done`.
- **Testes:** escala não confirmada não conta; confirmar faz contar (data da escala); música
  fora não conta; card mostra "tocada há…"/"nunca tocada"; botão alterna o estado. **123
  verificações**, zero erro de JS.

---

## v0.23.0 — Backup com rede de segurança
**Recurso (segurança dos dados).** O Louvai guarda tudo **só no aparelho** — se você troca,
perde ou limpa o celular sem ter exportado, o repertório vai junto. O backup já existia, mas
era passivo: o app não lembrava de fazer nem mostrava quando foi a última vez. Agora há uma
rede de segurança em volta do backup **local** (sem nuvem — isso é fase online, com backend).
- **Data do último backup:** "Exportar TODO o repertório (.json)" passa a **registrar** a data
  (`settings.lastBackup`). Só o **arquivo** conta como backup — um link copiado não é backup salvo.
- **"Há mudanças desde então":** criar/editar/excluir cifra ou escala marca um flag
  (`dirtySinceBackup`, engatado no `saveSongs`/`saveEscalas`), limpo ao exportar.
- **Lembrete ativo (escolha do dono):** um **pontinho** no botão **↥** quando o backup está
  devido — **nunca feito** (com conteúdo real) **ou** há mudanças e já faz **≥ 7 dias** — e um
  **toast leve ao abrir o app** nesse caso. Não atropela uma importação por link (mesmo toast).
  Repertório mínimo (só a cifra de exemplo) **não** cutuca.
- **Restaurar claro:** o "Importar arquivo" do Backup virou **"Restaurar de um arquivo (.json)"**,
  e o sheet ganhou uma **linha de status** no topo ("Último backup: há 3 dias · há mudanças
  desde então"). Restaurar reusa o `importJSON` — já protegido pelo **aviso de título duplicado**
  (v0.22.0). Sem "apagar tudo e substituir" destrutivo.
- **Por dentro:** `backupDue`/`hasRealContent`/`markDirty`/`recordBackup`/`fmtAgo`/`backupNote`;
  `openSheet` aceita uma **nota** opcional; pontinho via classe `.due` no `#backupBtn`.
- **Testes:** devido sem backup (pontinho on); exportar grava data e limpa o flag; lembrete some
  após backup; editar remarca; repertório mínimo não cutuca; rótulo "Restaurar" + linha de status
  no sheet; abrir com backup atrasado mostra o toast. **116 verificações**, zero erro de JS.

---

## v0.22.0 — Aviso de cifra com título repetido antes de importar
**Recurso (importação).** A deduplicação na importação sempre foi por **`id`**: reimportar
a mesma cifra/escala atualiza no lugar, sem empilhar. Mas quando **a mesma música nasce em
aparelhos diferentes** (ids distintos — um integrante digitou no celular dele, você no seu),
importar a escala dele criava uma **segunda cópia** com o mesmo título, em silêncio.
- **A mudança:** ao importar (arquivo **ou** link), se alguma cifra que chega tem **título
  igual ao de uma já existente, mas `id` diferente**, o app **avisa antes de mesclar** —
  "Você já tem: …" — com três opções:
  - **Manter as minhas (não duplicar):** descarta a versão que chegou e, **numa escala,
    remapeia a referência** pra sua cifra (a escala continua íntegra, apontando pra música
    que você já tinha — sem deixar item "órfão").
  - **Importar como cópias (ficar com as duas):** comportamento anterior, pra quando você
    quer comparar arranjos.
  - **Cancelar importação.**
- **Sem conflito = sem atrito:** título inédito (ou mesmo `id`, que é a mesma música) importa
  **direto**, como sempre. O aviso só aparece quando há de fato risco de duplicar.
- **Como funciona:** `collidingTitles()` detecta o choque (título normalizado, `id` diferente)
  **antes de tocar nos dados**; `mergeSongs(arr, policy)` agora aceita `"mine"`/`"both"` e
  devolve um **remap** de ids; `doImport()` aplica a política e remapeia `escala.items`.
- **Testes:** aviso aparece e nada é salvo antes da escolha; "cópias" gera duas cifras e a
  escala aponta pra importada; "minhas" não duplica e remapeia a escala pra cifra local;
  título inédito entra direto. **108 verificações**, zero erro de JS.

---

## v0.21.1 — Aviso de link longo (apps de mensagem cortam a URL)
**Correção (descoberta em campo).** Logo após a v0.21.0, o dono gerou um link do
**repertório inteiro** (~10 KB) e mandou no WhatsApp: no celular deu **"Link inválido"**.
- **A causa real:** o app **decodifica** o link sem problema (o mesmo link abria no PC) —
  o **WhatsApp cortou a URL longa** no caminho. O celular recebeu meio payload de gzip
  e não teve como abrir. Dois agravantes no código: **(1)** o aviso de tamanho só existia
  acima de **~30 KB** (alto demais — os ~10 KB passaram sem aviso); e **(2)** o aviso só
  aparecia no caminho do *copiar pro clipboard* — no celular, o **Web Share nativo**
  (`navigator.share`) era usado e **pulava o aviso**, então o dono nunca foi alertado.
- **A correção:** o aviso agora acontece **antes de compartilhar** (vale pro Web Share e
  pro clipboard) e com um limite realista (`LINK_MAX = 4000` chars). Link longo abre uma
  **folha** com **"Enviar como arquivo (recomendado)"** — que não sofre o corte —, "Enviar
  link mesmo assim" e "Cancelar". Uma cifra ou escala pequena segue indo **direto**, sem
  atrito. O envio em si virou `sendLink`; as 3 folhas passam o `fileFn` pro plano B.
- **Por quê arquivo:** o `.json` vai como anexo/documento e **não tem o limite de tamanho
  da URL** — é o caminho certo pro repertório e pra escalas grandes (o link brilha na
  **escala do culto**, curtinha, no grupo do WhatsApp).
- **Testes de regressão:** link longo dispara a folha de aviso (e "arquivo" é a 1ª opção e
  realmente chama o envio por arquivo); link curto **não** dispara o aviso e vai direto.
  **100 verificações**, zero erro de JS.

---

## v0.21.0 — Compartilhar por link auto-importável (sem servidor)
**Recurso (importar/compartilhar).** Receber uma escala ou cifra era trabalhoso:
baixar o `.json` e caçar o "importar". Agora dá pra mandar um **link** que a outra
pessoa só **toca** — e o app abre já oferecendo importar.
- **Como funciona:** o mesmo envelope JSON de hoje (`louvai-song` / `louvai-escala`
  / `louvai-library`) vai **comprimido (gzip) e em base64url no fragmento `#`** da
  URL — `…/#imp=…`. O `#` **nunca vai ao servidor**, cabe payload grande e
  **decodifica 100% no aparelho** (offline ao receber). Sem backend, sem upload:
  o link é montado no celular e enviado direto (WhatsApp). Fallback sem compressão
  quando o navegador não tiver `CompressionStream`.
- **Enviar:** nova ação **"Enviar link"** nas três folhas — cifra (`shareSheet`),
  **escala + cifras** (`shareEscalaSheet`, o caso principal) e repertório (Backup).
  Usa o Web Share nativo `{url}` e cai no **copiar pra área de transferência** se
  não houver (mesmo espírito à prova de falha do `shareFile`). O repertório inteiro
  costuma ser grande: avisa quando o link passa de ~30 KB (o **arquivo** segue como
  caminho primário do repertório).
- **Receber (nada salvo no escuro):** ao abrir um link `#imp=` (no boot **ou** com o
  app já aberto, via `hashchange`), o app decodifica e mostra uma **confirmação**
  ("Importar Escala 'X' (N cifras)" / "Cifra 'Y'" / "Repertório (N)") **antes** de
  mesclar — dado vindo de link é não-confiável. Confirmar reusa todo o `importJSON`
  (dedup por `id`, resolução por `updatedAt`, compatível com `levita-*`). O hash é
  **limpo na hora** (um refresh não reimporta) e link corrompido só mostra
  "Link inválido 😕", sem quebrar o boot.
- **Hosting-ready:** o código já roda em qualquer URL (boot lê o hash; o link usa a
  base da `location`). Próximo passo do dono é **hospedar** (GitHub Pages — passo a
  passo no `README` e no `PLANO-compartilhar-link.md`). **Honesto:** sem service
  worker, o 1º acesso pede internet; PWA offline/instalável fica para depois.
- **Testes:** round-trip dos helpers (gzip e fallback), geração do link, fluxo de
  **receber + confirmar** (escala + cifra entram, hash limpo), **cancelar** (nada
  entra) e **link inválido** (toast, sem exceção). **96 verificações**, zero erro de JS.

---

---

---

---

---

---

---

---

## v0.20.1 — Apresentação mostra o tom no topo (consistência com a visualização)
**Ajuste (uso ao vivo).**
- **O incômodo:** no player normal, a linha fininha (artista · Tom atual · capo)
  mostra o tom logo abaixo da barra; na Apresentação essa linha estava **escondida**,
  então o tom só aparecia abrindo o ⚙ Ajustes.
- **A mudança:** a Apresentação agora **mostra a mesma linha fininha** do tom no topo,
  igual à visualização normal — só deixei a `.songhead` (que o `drawPlayer` já
  preenche) visível no modo `.present`. A barra grande (`.controls`) segue oculta.
- **Guarda de regressão:** teste atualizado — em Apresentação, a `.songhead` fica
  visível e o `#p-sub` traz "Tom: A" (tom da escala).
- Validado: **87 verificações**, zero erro de JS.

---

## v0.20.0 — Player normal em barra de uma linha (cifra em primeiro lugar)
**Recurso (interface / leitura).** Leva a compactação da Apresentação para o
player comum (visualizar uma cifra).
- **A ideia:** o player de cifra avulsa empilhava duas linhas de controle
  (← ☰ ✎ ↗ / Tom ⚙) + um título grande de 24px — muito cromo pra quem só quer ler.
  Agora é **uma linha só**: `← · Título · ☰ · ⚙`, priorizando a cifra.
- **O que mudou:**
  - **Título** vira uma linha pequena na própria barra (era um bloco grande).
  - **Editar (✎), Compartilhar (↗) e o Tom** saíram da barra e foram pro **⚙ Ajustes**
    (o Tom já morava lá desde a v0.18.1).
  - **Estrutura (☰)** continua na barra (ajuda a navegar a música).
  - Abaixo da barra, uma **linha fininha** mantém *artista · Tom atual · capo* à vista
    (vê o tom de relance sem abrir o ⚙).
- **Reuso:** sem duplicar lógica — Editar/Compartilhar mantêm os IDs `#p-edit`/`#p-share`
  (só mudaram de lugar) e o Tom usa o `transposeBy` já existente.
- **Guarda de regressão:** testes atualizados — título na barra; Tom/auto-scroll fora
  dela; transpor e Editar/Compartilhar pelo ⚙ Ajustes; tom visível na linha fininha.
- Validado: **86 verificações**, zero erro de JS.

---

## v0.19.0 — "Livro": virar a página troca de música na Apresentação
**Recurso (uso ao vivo).**
- **A ideia:** no modo Apresentar + Página, ao chegar na **última página** da música
  e virar pra frente, o app já **passa pra próxima música** (na 1ª página) — sem
  precisar tocar no botão de música. Virar pra trás na **1ª página** volta pra música
  anterior e **retoma a última página dela** (comportamento de livro contínuo).
- **Mantido:** as setas ‹ › de música continuam funcionando como antes (vão pro
  começo da música anterior/seguinte). O "livro" é só o virar-página nos extremos.
- **Como:** `goPage` (o virar-página por toque) detecta o limite e, em
  `escalaCtx` + modo Página, chama `presentGo(±1)`; voltar passa `atLast` para o
  `openPlayer` abrir a música anterior na última página. Fora da Apresentação ou do
  modo Página, nada muda (vira a página clampado, como sempre).
- **Guarda de regressão:** novo teste — música longa (várias páginas) numa escala:
  virar além da última avança de música (1ª pág); voltar da 1ª retoma a última pág
  da anterior.
- Validado: **84 verificações**, zero erro de JS.

---

## v0.18.1 — Apresentação: Tom vai pro ⚙ Ajustes (barra de uma linha só)
**Correção/ajuste (uso ao vivo).** Refina a v0.18.0.
- **O incômodo:** na v0.18.0 a barra compacta tinha **duas fileiras** — a 2ª só
  pro Tom. Misturar a mudança de tom com o título e as setas ocupava espaço à toa:
  transpor ao vivo é eventual, não precisa estar à vista o tempo todo.
- **A mudança:** a fileira do Tom **saiu da barra**. A barra compacta agora é **uma
  linha só** (← ‹ título·2/5 › ⚙) e o controle de **Tom passou pro ⚙ Ajustes** (que
  o próprio ⚙ da barra já abre). Mais cifra na tela: o topo cai de ~100px para ~66px.
- **Bônus:** o Tom no ⚙ Ajustes vale também pro player normal (um segundo caminho,
  ao lado do Tom da barra de cima). Reusa `transposeBy` — sem duplicar lógica.
- **Guarda de regressão:** testes atualizados — o Tom **não** está mais na barra
  (`#pv-tkey` removido); o ⚙ abre o Ajustes; o Tom (A) aparece e transpõe lá dentro;
  a cifra começa ainda mais alto (`#p-body` acima de 140px).
- Validado: **81 verificações**, zero erro de JS.

---

## v0.18.0 — Barra compacta no Modo Apresentação (mais cifra no palco)
**Recurso (uso ao vivo).**
- **O incômodo:** no modo Apresentar de uma escala, o topo empilhava **três blocos**
  (controles + barra de navegação + título grande) — ~245px de cromo, ~30% de um
  celular comidos justo na hora de tocar ao vivo, sobrando pouca cifra.
- **A mudança:** só na Apresentação, os blocos grandes (`.controls` e `.songhead`)
  somem e a navegação vira uma **barra compacta de duas fileiras finas** (~100px):
  - **Fileira 1:** ← voltar · ‹ anterior · **título + posição (2/5)** · próxima › · ⚙ Ajustes.
  - **Fileira 2:** ♭ · **Tom** · ♯ (transpõe ao vivo).
  - As **setas de navegação** continuam em destaque (a prioridade do dono).
- **Como:** classe `.present` em `#view-player` (ligada quando há `escalaCtx`); o
  `#presentbar` virou a barra compacta. Os botões novos **reusam as mesmas funções**
  dos controles normais (`transposeBy`, `exitPlayer`, `openPlayerSheet`) — sem
  duplicar lógica nem mover nós no DOM. O **player de cifra avulsa não muda**.
  A paginação (Modo Página) se ajusta sozinha: mede a posição real do `#p-body`.
- **Fora do compacto (de propósito):** estrutura (☰), editar (✎) e compartilhar (↗)
  não entram na barra ao vivo — ficam no player normal.
- **Guarda de regressão:** novos testes — `.present` liga; `.controls`/`.songhead`
  escondidos; título/posição/tom na barra; transpor e navegar (‹ ›) pela barra;
  cifra começa no topo (`#p-body` acima de 180px); ← volta pra escala e desliga o
  `.present`.
- Validado: **79 verificações**, zero erro de JS.

---

## v0.17.0 — Grafia fiel ao tom ao transpor (fim do botão ♯/♭ manual)
**Recurso (qualidade da cifra).** Continuação da v0.16.0.
- **O incômodo:** ao transpor, a grafia saía de um **botão manual ♯/♭** que valia
  pra tudo, ignorando o tom de destino. Resultado: transpor pro tom de Fá podia
  mostrar `A#` onde o certo é `Bb`. O dono pediu que o app **represente fielmente o
  tom** e propôs tirar o botão, deixando só **subir/abaixar**.
- **A correção:** a grafia agora vem do **tom**, não de um botão. A transposição
  **preserva o intervalo** (a letra do acorde anda junto com o tom), então uma
  cifra escrita certo continua certa — `Bb` sobe pra `C`, vai pra `Eb` no tom de
  Fá, e **nunca vira `A#`**. Isso vale até pra **acordes emprestados** (o clássico
  `Bb` no tom de Dó), que uma regra simples de "tom usa ♯ ou ♭" erraria.
  - Novas peças na fonte da verdade: `noteParts`, `transposeKeyName` (escolhe o
    nome de tom legível, ex.: Dó#+2 → **Mib**), `spellCtx` (deriva `letterStep` do
    par tom-origem→tom-destino) e `transposeNote` reescrito (anda a letra, ajusta o
    acidente; se o resultado ficar ilegível — dobrado, `Cb`/`Fb`/`B#`/`E#` — cai no
    enarmônico simples do lado do tom).
  - Cabeçalho "Tom:" e corpo da cifra podem usar grafias diferentes com **capo**
    (tom que soa × tom da forma) — cada um deriva seu contexto.
  - **A escala manda na grafia:** se o culto fixa o tom em `Bb`, aparece em bemol;
    a escolha do usuário vence a tabela automática.
- **Removido:** o toggle "Sustenido / bemol" do ⚙ Ajustes (e `acc()`/`soundingKey()`).
- **Mantido (v0.16.0):** sem transposição, a cifra aparece **como foi escrita**.
- **Guarda de regressão:** novos testes puros — emprestado `Bb`→`C`; tom de Fá
  `F`→`Eb`; tom de Rém `C`→`Bb` (o A# some); menor bemol `F`→`Ab`/`G`→`Bb`;
  origem bemol e `C#` resgatadas; escala com grafia explícita; e a preservação em
  zero/oitava da v0.16.0 continuando válida.
- Validado: **70 verificações**, zero erro de JS.

---

## v0.16.0 — Preservar a grafia original dos acordes (Bb continua Bb até transpor)
**Recurso (qualidade da cifra).**
- **O incômodo:** uma cifra escrita com bemóis (`Bb`, `Eb`, `Gb`…) aparecia com
  sustenidos (`A#`, `D#`, `F#`) **sem ter transposto nada** — só porque a
  preferência padrão de exibição é ♯. O contrário também: quem ligava ♭ via os
  sustenidos do autor virarem bemóis. A grafia que o ministério escreveu/importou
  se perdia na tela, no cabeçalho "Tom:" e na linha "forma em" do capo.
- **A correção:** `transposeNote` — a função única por onde passam exibição,
  cabeçalho e capo — agora **devolve a nota como foi escrita quando não há
  transposição** (`semis % 12 === 0`, o que inclui mover por oitavas). A
  preferência ♯/♭ só re-soletra os acordes **ao transpor de verdade**. Bate com a
  intenção: *"Bb continua Bb até transpor"*. Voltar ao tom original (ex.: +2 e −2)
  restaura a grafia do autor de graça.
- **Por que na fonte da verdade:** a mudança vive numa só função; `transposeChord`,
  `soundingKey` e a forma do capo herdam o comportamento sem duplicar regra.
- **Guarda de regressão:** novos testes puros — `Bb`/`F#`/`D/Bb` preservados sem
  transpor (com preferência oposta), oitava (12) não re-soletra, e ao transpor +2
  a preferência volta a valer (`Bb`→`C`).
- Validado: **64 verificações** (6 novas), zero erro de JS.
- *Próximo da mesma família (backlog):* grafia inteligente **ao** transpor
  (sustenido/bemol conforme o tom de destino).

---

## v0.15.1 — Correção do Modo Página no celular (paginação fragmentada)
**Correção (crítica do Modo Página).** Pega na validação em dispositivo real.
- **Bug:** em vários celulares, uma cifra no Modo Página quebrava em **uma linha por
  página** — uma música chegou a virar ~148 páginas. Causa: a altura útil da página
  (`avail`) é fracionária (ex.: 560,8px), mas o `scrollHeight`/`clientHeight` que o
  navegador devolve são **inteiros**; o arredondamento (561) passava de 560,8 e o app
  achava que a página tinha estourado **antes de caber qualquer conteúdo**, quebrando
  a página a cada unidade. Dependia da fração de pixels do aparelho — por isso passava
  no teste (viewport 412×915) e falhava no celular (390×844 → 560,8125px).
- **Correção:** o teste de estouro agora compara `scrollHeight` com `clientHeight`
  (ambos inteiros e do **mesmo** elemento) — o teste canônico de overflow, imune a
  sub-pixel. As páginas voltam a empacotar ~15-20 linhas, como esperado.
- **Guarda de regressão:** novo teste num viewport de celular (390×844, o que
  reproduzia o bug) exige que a paginação empacote várias linhas por página.
- Validado: **58 verificações** (nova: empacotamento por página no celular), zero
  erro de JS.

## v0.15.0 — Modo Página (modos de leitura, parte 2)
**Recurso novo (UX de palco).** Segundo e último incremento dos modos de leitura
(ver `PLANO-modos-leitura.md`) — fecha o tema.
- **Novo modo "Página":** em vez de rolar, a cifra vira **páginas horizontais**
  estilo livro. Vira a página **deslizando** (scroll-snap nativo) ou **tocando** na
  metade direita (avança) / esquerda (volta). Indicador discreto "p / N".
- **Seletor "Rolagem | Página"** no sheet ⚙ Ajustes (preferência salva em
  `settings.readMode`). No modo página, a barra de auto-scroll some (não faz sentido).
- **Fatiamento inteligente:** as páginas são montadas medindo a altura **real** no
  DOM (lida com qualquer fonte/tela) a partir da saída do `renderCifra` (fonte única,
  não reimplementada). **Unidades atômicas** garantem que um acorde nunca se separa
  da sua letra e que um cabeçalho de seção nunca termina a página sozinho.
- A navegação por **estrutura (☰)** salta para a página da seção; mudar a fonte e os
  toggles **recalculam** a paginação; girar o aparelho re-fatia.
- **Robustez (revisão adversarial):** seções instrumentais sem linha em branco não
  colapsam mais numa página única; o fatiamento respeita o indicador e a safe-area
  (nada some abaixo da dobra em paisagem); um toque parado mais demorado ainda vira a
  página; ao sair do player o estado de página é limpo.
- *Limitações conhecidas (v1):* uma unidade isolada mais alta que a tela pode cortar;
  linhas muito longas são cortadas na horizontal (sem rolagem dentro do slide).
- Validado: **57 verificações** (novas: paginação ≥2, toque avança/volta, anti-órfã,
  voltar pra rolagem, fonte recalcula, instrumental não colapsa), zero erro de JS.

## v0.14.0 — Auto-scroll opcional (modos de leitura, parte 1)
**Recurso novo (UX de palco).** Primeiro dos dois incrementos dos modos de leitura
(ver `PLANO-modos-leitura.md`).
- A **barra de auto-scroll** (▶ + velocidade) deixou de ficar sempre na tela: agora
  é **opcional e oculta por padrão**. Quem rola a cifra na mão ganha mais tela; quem
  gosta do auto-scroll liga num toque.
- Novo interruptor **"Mostrar barra de auto-scroll"** no sheet ⚙ Ajustes (mesmo
  padrão dos outros toggles). A preferência fica salva no aparelho
  (`settings.showScrollbar`).
- Ao desligar a barra, a rolagem em curso **para sozinha** e o respiro inferior da
  cifra encolhe — sem mexer no alinhamento monoespaçado acorde/letra.
- Próximo incremento (v0.15.0): **Modo Página** (virar páginas em vez de rolar).
- Validado: **48 verificações** (novas: barra oculta por padrão; ligar no ⚙ Ajustes
  faz a barra aparecer), zero erro de JS.

## v0.13.2 — Robustez, segurança e acessibilidade
**Correção (blindagem antes de distribuir).** Faxina de qualidade guiada por uma
revisão multi-dimensional do código (correção, robustez, qualidade e acessibilidade),
sem novos recursos — os modos de leitura (v0.14.0+) seguem reservados.
- **Segurança — XSS por arquivo:** `esc()` passou a escapar também aspas (`"`/`'`).
  Antes, uma escala recebida do grupo (`.json`) com aspas no nome de alguém da equipe
  ou nas observações de um item podia fechar o atributo `value="…"` e injetar
  HTML/script ao abrir o editor daquela escala. Agora `esc()` é a fonte única de
  escape para texto **e** atributos.
- **Robustez — arquivo malformado não derruba o app:** `esc()` tolera valores
  não-string e a importação normaliza os tipos (ex.: título numérico). Um `.json`
  estranho não trava mais a lista de cifras; a ordenação por título também ficou
  à prova de dados antigos.
- **Re-importar escala não duplica:** importar a mesma escala (ou uma versão
  corrigida) agora **atualiza** a existente por `id` — como já acontecia com as
  cifras — em vez de empilhar cópias. As cifras que vêm junto aparecem na aba Cifras
  na hora (antes só depois de buscar/recarregar).
- **Corretor mais esperto:** o aviso "não reconheci como acorde" parou de acusar
  palavras da letra começadas por nota (Deus, Glória, Cristo, Amor…). Só alerta o que
  **tem forma de acorde** e não é um (ex.: `Cg`) — fiel à gramática generosa.
- **Exemplo não ressuscita:** depois de esvaziar o repertório de propósito, a cifra
  de exemplo não volta a cada abertura (semeada só numa instalação nunca inicializada).
- **Importar à prova de erro de leitura:** falha do `FileReader` agora avisa e libera
  re-selecionar o mesmo arquivo (antes era um erro silencioso).
- **Acessibilidade:** botões só-ícone ganharam nome acessível (`aria-label`); os
  toggles (só-letra, tablaturas, ♯/♭) expõem o estado ligado/desligado (`aria-pressed`);
  o app respeita o "Reduzir movimento" do sistema; e os alvos de toque pequenos da
  ordem do culto (↑/↓/✕) e o slider de velocidade cresceram para o padrão de palco.
- **Casa arrumada:** a coreografia de abrir/fechar dos painéis (sheets) foi
  centralizada num par de funções; o comentário de cabeçalho que ainda dizia "LEVITA"
  foi corrigido para "Louvai".
- Validado: **47 verificações** (8 novas: escape de aspas, tolerância a não-string,
  dedup de escala, lint poupando a letra, exemplo não ressuscita, nome acessível +
  `aria-pressed`, "Reduzir movimento"), zero erro de JS.

## v0.13.1 — Contraste da cifra no modo escuro
**Correção (legibilidade no palco).**
- **Problema:** no dark, acorde (violeta-claro) e letra (branco) tinham
  luminosidade parecida — de longe se confundiam, atrapalhando a execução
  durante o culto. No claro estava bom.
- Agora o acorde fala mais alto em três camadas: **violeta mais vivo**, um
  **chip de fundo sutil** atrás do acorde e um **halo de brilho** (pensado para
  palco escuro); a letra desceu um tom do branco puro (84%) — continua com
  contraste altíssimo com o fundo, mas não compete com o acorde.
- O chip não tem padding lateral de propósito: o alinhamento monoespaçado
  acorde-sobre-letra não se move um pixel.
- O modo claro ficou como estava (chip e halo desligados por token).
- Validado: 39 verificações (nova: acorde ≠ letra em cor e com chip no dark),
  zero erro de JS.

## v0.13.0 — Redesign, Fase 4: escalas, editor e polimento (fim do redesign)
**Recurso novo (visual/UX).** Última fase do redesign (ver `PLANO-redesign-ui.md`).
- **Formulários com foco violeta:** inputs/selects/textarea ganham borda de
  acento + anel suave ao focar (editor de cifra e de escala).
- **Vidro fosco** nos sheets e no toast (blur denso, translúcido) — coerente
  com a topbar e a bottom nav.
- **Fluidez entre telas:** cada view entra com fade curto (220ms, só opacidade
  — não desloca elementos fixos).
- **Empty states com personalidade:** nota musical violeta com brilho quando a
  lista está vazia.
- Microinterações padronizadas no token `--dur` (200ms); cantos dos sheets no
  raio maior (`--r-lg`).
- Validado: 38 verificações (nova: sheets com backdrop blur), zero erro de JS.

## v0.12.0 — Redesign, Fase 3: player focado no palco
**Recurso novo (visual/UX).** Terceira fase do redesign (ver `PLANO-redesign-ui.md`).
- **Barra do player enxuta:** ao vivo, só o que importa fica à vista — **Tom**
  (♭ / tom / ♯) e o auto-scroll na base. A barra ficou mais baixa, sobrando mais
  tela para a cifra.
- **Sheet "⚙ Ajustes":** Capo, tamanho da fonte, só-letra, tablaturas e ♯/♭
  agora moram num painel que sobe da base — são ajustes que você define antes
  de tocar, não durante. Os controles mantêm os mesmos IDs e funções (~10
  linhas de JS aditivas, só para abrir/fechar o painel).
- A navegação por estrutura (☰) se adapta sozinha à barra mais baixa (o offset
  do scroll é medido em tempo real).
- Validado: 37 verificações (novas: Tom/auto-scroll à vista, capo dentro do
  sheet funcionando, abre/fecha do painel), zero erro de JS.

## v0.11.0 — Redesign, Fase 2: navegação repensada
**Recurso novo (visual/UX).** Segunda fase do redesign (ver `PLANO-redesign-ui.md`).
- **Bottom nav fixa** estilo Spotify: as abas **Cifras | Escalas** saíram do meio
  da tela e viraram uma barra de navegação na base, com vidro fosco (blur),
  ícone + rótulo e área segura (notch/home indicator). Some sozinha nas telas
  de detalhe.
- **Botão "+" único e contextual** (FAB circular): cria cifra na aba Cifras e
  escala na aba Escalas — no lugar dos 2-3 botões largos que ocupavam a base.
- **Backup subiu para a topbar** (ícone ↥ ao lado de importar): ação rara não
  precisa de destaque permanente. Única mudança de JS: a linha que
  escondia/mostrava o botão por aba foi removida.
- Toast e listas reposicionados para não colidir com a barra nova.
- Validado: 32 verificações (novas: nav visível na biblioteca e ausente no
  player, FAB e Backup acessíveis), zero erro de JS.

## v0.10.0 — Redesign, Fase 1: nova identidade visual (fundação)
**Recurso novo (visual).** Primeira de 4 fases do redesign (ver `PLANO-redesign-ui.md`).
- **Paleta nova:** fundo neutro quase-preto em camadas de brilho (estilo
  Spotify/Deezer) no lugar do marrom/dourado; **acento violeta** (worship) em
  botões, toggles ativos, acordes e no dot do logo — definido num token único
  (`--accent`), fácil de trocar.
- **Fundo com atmosfera:** brilho violeta sutil no topo que se dissolve no
  escuro (sem o radial dourado antigo).
- **Tipografia modernizada:** UI em **Inter** (títulos em peso forte);
  **Fraunces** (serif) agora é exclusiva do logo "Louvai" — o selo da marca;
  cifra continua em **JetBrains Mono**. Fallbacks offline preservados.
- **Toque melhor:** botões de ícone e controles do player com alvos ≥48px.
- Tema claro re-derivado dos mesmos tokens (violeta mais escuro p/ contraste).
- Zero mudança de comportamento: todos os IDs/fluxos preservados; única linha
  de JS tocada foi a cor do `<meta theme-color>`.
- Validado: 28 verificações (nova: fundo usa a paleta `#121212`), zero erro de JS.

## v0.9.0 — Renomeado: Levita agora é Louvai
**Mudança de nome (com compatibilidade total).**
- O app passa a se chamar **Louvai** — "louvai" convida todos a adorar, sem
  remeter à tribo levítica. Novo título, cabeçalho e nome de arquivo
  (`louvai.html`).
- **Nada se perde:** o boot migra automaticamente os dados gravados pelo nome
  antigo (`levita.*` → `louvai.*` no localStorage), e a importação aceita tanto
  arquivos novos (`louvai-song`, `louvai-library`, `louvai-escala`) quanto os
  antigos (`levita-*`).
- Exportações novas já saem com os identificadores `louvai-*`.
- Documentos renomeados/atualizados (README, CLAUDE.md, `ROTEIRO-louvai.md`).
- Validado: 27 verificações, incluindo importar arquivo antigo `levita-song` e
  migração do localStorage; zero erro de JS.

## v0.8.0 — Wake Lock (tela acesa no player)
**Recurso novo.**
- Ao abrir uma cifra no player, o app **pede ao sistema para manter a tela
  acesa** (Wake Lock) — a tela não apaga mais no meio do louvor. Ao sair do
  player, a trava é liberada e a tela volta a apagar normalmente.
- Se você trocar de app e voltar, a trava é **readquirida sozinha** (o sistema
  sempre a solta quando o app sai de primeiro plano).
- Em navegadores sem suporte (ou com economia de bateria agressiva), o app
  segue funcionando normalmente — o recurso degrada em silêncio.
- Validado: stub do Wake Lock na suíte E2E (pede ao abrir, solta ao sair),
  24 verificações no total, zero erro de JS.

## v0.7.1 — Correção do menu de estrutura
**Correção.**
- **Bug:** em músicas com muitas seções, o menu ☰ Estrutura crescia para cima e
  ficava sem rolagem — as primeiras seções (Intro, etc.) ficavam fora da tela e
  inacessíveis.
- Agora a folha tem altura máxima e o conteúdo **rola**, com a primeira seção
  sempre acessível.
- O menu de estrutura também passou a **ignorar os cabeçalhos `[Tab - …]`**
  (não são seções de navegação).
- Validado com música de 22 seções: 8 verificações, zero erro de JS.

## v0.7.0 — Navegação por estrutura da música
**Recurso novo.**
- Botão **☰ Estrutura da música** no player: abre a lista das seções da cifra
  (Intro, Verso, Refrão, Ponte, Final…) e, ao tocar numa delas, **rola suave**
  até aquela seção — já descontando a barra fixa do topo.
- Reconhece tanto seções sozinhas (`[Refrão]`) quanto seções com acordes na
  mesma linha (`[Intro] C7M G/B…`).
- Seções repetidas são numeradas (ex.: "Refrão ·1", "Refrão ·2") para você pular
  para a ocorrência certa.
- Se a cifra não tiver seções marcadas, avisa em vez de abrir um menu vazio.
- Validado: suíte E2E (lista, repetição numerada, rolagem ancorada à barra,
  caso sem seções), zero erro de JS.

## v0.6.0 — Ocultar tablaturas + limpeza no colar
**Recurso novo + correção.**
- **Botão "Tabs"** no player: oculta/mostra as tablaturas (linhas `E|--…`, os
  cabeçalhos `[Tab - …]` e os rótulos "Parte X de Y") para uma leitura limpa no
  palco. As tabs continuam guardadas — é só exibição. A preferência fica salva.
- **Correção do colar:** linhas como `Cifra: Principal (violão e guitarra)
  Favoritar Cifra` (cabeçalho da página do Cifra Club) eram incluídas no corpo
  da cifra. Agora são reconhecidas como metadado e removidas na importação.
- Validado com texto real colado: 14 verificações, zero erro de JS.

## v0.5.1 — Ajuste no colar do Cifra Club
**Correção.**
- **Bug:** quando a cifra começava com `[Intro] C7M G/B…` (rótulo de seção e
  acordes na MESMA linha, padrão do Cifra Club), o app não reconhecia a linha
  como seção e mandava o "[Intro]…" para o campo **Título**.
- Agora o parser trata qualquer linha que comece com `[rótulo]` como estrutura
  (nunca como título), e o exibidor renderiza `[Seção] + acordes` na mesma linha
  — rótulo destacado e acordes coloridos (vale para Intro, Solo, Interlúdio, Final…).
- Validado com o texto real colado do Cifra Club: 11 verificações, zero erro de JS.

## v0.5.0 — Importar colando texto (Cifra Club etc.)
**Recurso novo.**
- Botão **“Colar cifra pronta”** ao criar uma nova cifra: você cola o texto
  copiado (ex.: do Cifra Club) e o app **reconhece automaticamente** título,
  artista, tom e capotraste, e limpa o lixo (URLs, “Cifra Club”, linhas de
  metadado), preenchendo o editor.
- Quando não há “Tom:” no texto, o tom é **inferido do primeiro acorde** (inclui
  menores, ex.: Em).
- Filosofia: nada é salvo no escuro — o resultado cai no formulário editável
  (com o corretor de acordes) para você conferir e ajustar antes de salvar.
- O botão fica oculto ao editar uma cifra já existente (evita sobrescrever).
- Validado: 19 verificações no parser (5 formatos de colagem) + suíte E2E no
  navegador, zero erro de JS.

## v0.4.1 — Correção do compartilhamento
**Correção.**
- **Bug:** ao compartilhar uma cifra em alguns navegadores/contexto `file://`,
  a checagem do compartilhamento nativo (`navigator.canShare`) podia lançar
  exceção e escapar sem cair no download — gerando erro ao clicar em ↗.
- Agora o compartilhamento é à prova de falhas: tenta o nativo (celular) e, em
  qualquer erro, baixa o arquivo automaticamente. Cancelar continua sendo
  respeitado (não baixa). Vale para cifra, escala e backup do repertório.
- Validado: 8 verificações cobrindo 4 cenários (exceção, rejeição genérica,
  cancelamento e ausência de Web Share).

## v0.4.0 — Escalas / Setlists (ordem do culto)
**Recurso novo (grande).** Baseado nos melhores recursos de Planning Center,
OnSong e dos apps brasileiros (LouvorAPP, LouveApp, iPraise).
- Nova aba **Escalas**, separada das Cifras.
- Montagem do **culto/ensaio**: título, data, hora e tipo (Culto, Ensaio, Ceia…).
- **Ordem do culto** com músicas E itens não-musicais (avisos, oração, palavra,
  ceia) — como o "order of service".
- **Tom e capo por escala**: cada música guarda o tom daquele culto sem alterar
  a cifra original (o recurso mais elogiado dos apps de referência).
- **Momento** por item (Abertura, Adoração, Ceia, Oferta…), **duração** por item
  e **tempo total** estimado do culto.
- **Escala de pessoas** por função (Ministrante, Vocal, Violão, Teclado, Baixo,
  Bateria…).
- Reordenar itens (↑/↓) e seletor de música a partir do repertório.
- **Modo Apresentar**: abre música a música já no tom do culto, com navegação
  anterior/próxima e contador "X de N".
- **Compartilhar escala** num arquivo que já leva as cifras junto; importação
  reconhece o arquivo e mescla as cifras automaticamente.
- Validado: suíte E2E com 21 verificações em navegador real, zero erro de JS.

## v0.3.0 — Fonte da verdade de acordes + corretor no editor
**Recurso novo.**
- Criada a função `parseChord()` como **fonte única da verdade** do que é um
  acorde válido (fundamental + alteração + qualidade/extensões + baixo `/X`).
  Usada em exibição, transposição e validação. Fácil de estender.
- Editor passou a ter um **corretor não-bloqueante**: avisa ao vivo quando um
  token parece acorde mas não é reconhecido (ex.: `Gx`), apontando exatamente
  o que está errado. A letra continua livre para digitar.
- Ao salvar com acordes não reconhecidos, o app pede confirmação ("Salvar mesmo
  assim?") listando os tokens.
- A versão do app passou a ser carimbada nos arquivos exportados (`app`).
- Validado: 134/134 na bateria da gramática; suíte E2E em navegador real.

## v0.2.0 — Correção crítica de usabilidade
**Correção.**
- **Bug grave:** uma camada invisível (`#sheetbg`) cobria a tela inteira e
  engolia todos os toques/cliques — o app abria mas nenhum botão respondia, no
  celular e no desktop. Corrigido com `pointer-events` desligado quando fechada.
- Gravação de dados blindada com `try/catch` (modo privado / `file://`).
- Validado de ponta a ponta em Chromium real (criar cifra, transpor, capo,
  buscar, persistir após recarregar).

## v0.1.0 — Primeira versão
**Marco inicial.**
- Biblioteca de cifras com busca e filtro por tags.
- Player: acordes sobre a letra, transposição (♯/♭), capo, tamanho de fonte,
  modo escuro/claro, modo "só letra", rolagem automática com velocidade.
- Editor: criar, editar e excluir cifras (título, artista, tom, capo, tags).
- Tudo salvo no aparelho (offline). Compartilhamento por arquivo `.json`
  (cifra única ou repertório inteiro), com importação e merge inteligente.

---

## Como manter o histórico daqui pra frente
A cada incremento:
1. Anoto a mudança aqui em cima, numa nova versão.
2. Atualizo o número em `APP_VERSION` (dentro do `levita.html`).
3. Faço um commit no git com a mensagem da versão.
4. Você recebe o arquivo nomeado com a versão (ex.: `levita-v0.4.0.html`).
