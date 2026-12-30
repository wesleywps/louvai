# Análise — A tela acompanhar o canto pelo microfone

> **Decisão (2026-12-30): não implementar agora.** A ideia funciona no computador, mas não é confiável
> o bastante para o culto no celular. O **pedal Bluetooth**, alternativa mais simples, também fica de
> fora: está distante da realidade atual do ministério.
>
> Estudo feito sobre a **v0.70.0**. Nada foi alterado no app. A seção 6 traz as **propostas** que a
> pesquisa inspirou; a 2 virou a **v0.71.0** (`PLANO-virada-antecipada.md`), as demais não foram aprovadas.

---

## 1. A pergunta

Na Apresentação, a tela poderia rolar sozinha a partir do que o celular escuta do ministério cantando?
E isso resistiria a solo, ministração e pausas não previstas?

## 2. O que já existe

| App | O que faz | Observação |
|---|---|---|
| [Lumikanto](https://lumikanto.com/) (Android) | Acompanha o canto sem internet | Não atende português |
| [SingScroll](https://chromewebstore.google.com/detail/singscroll-lyrics-that-fo/gfpamdpeipajhgmcgdnipggcakelbmef) | Acompanha em português | Usa o reconhecimento de voz do navegador |
| [AutoLyrics](https://github.com/danielalanbates/auto-lyrics-pro-presenter) (Mac) | Troca slides de igreja | O autor relata 74% das trocas na hora certa, com gravações de estúdio em inglês |
| [Cifra Club PRO](https://apps.apple.com/BR/app/id921625944) | "Rolagem inteligente", com IA | A loja não explica se usa o microfone |

## 3. Como foi testado

O app já conhece a letra; só precisa descobrir **em que ponto dela** a equipe está. O protótipo tem duas
partes: um reconhecedor de fala, que transcreve os últimos 6 s a cada 2 s, e um **seguidor de letra**
(seção 7), que compara o som transcrito com a letra e estima a linha atual, sem ver o futuro.

Foram usadas 6 gravações cantadas em português, 3 delas de um ministério com banda completa. Os ajustes
passaram por validação cruzada: cada música foi avaliada com parâmetros escolhidos nas outras.

**Reconhecedores**
- **Whisper "base"** (cerca de 92 MB): entendeu boa parte do canto com banda. É o candidato.
- **Whisper "tiny"** (cerca de 56 MB): mais leve, acerta menos (68% de linha certa contra 77%).
- **Vosk**: descartado. Vai bem com voz falada, mas quase não entende canto com banda.
- **Reconhecimento do Chrome**: descartado. No Android não funciona offline, e o áudio pode ir ao Google.
- **Seguir pelos acordes**: só como apoio. No nosso repertório, 63% dos trechos de acordes aparecem 4 ou
  mais vezes na mesma música; na letra são 37%.

## 4. Resultados

| Situação | Linha certa (±1) | Linha na tela |
|---|---|---|
| Refrão escrito uma vez só, **ouvindo** | 77% | 89% |
| Refrão escrito uma vez só, rolagem constante | 46% | 74% |
| Tudo por extenso, na ordem cantada, **ouvindo** | 86% | 99% |
| Tudo por extenso, na ordem cantada, rolagem constante | 84% | **94%** |
| Refrão uma vez só, ouvindo, com eco e banda por cima (3 músicas) | 62% | 80% |

A rolagem constante teve uma vantagem irreal: já sabia o andamento exato da gravação.

| Imprevisto | Resultado |
|---|---|
| Voltar ao refrão ou pular parte | Bom: é onde ouvir mais ajuda |
| Introdução instrumental | Bom: parado no lugar 96% do tempo |
| Solo ou pausa no meio | **Não testado**; tende a esperar, como na introdução |
| Ministração (40 s de outro louvor) | **Ruim**: a tela ficou no lugar em 9 de 30 vezes. Um filtro leva a 25 de 30, mas derruba a linha certa para 51% |

**Velocidade no navegador, por trecho de 6 s**

| | Notebook, 1 núcleo | Processador freado 4x (imita um celular) |
|---|---|---|
| Whisper base | 3,5 s | **24 s** |
| Whisper tiny | 1,8 s | 11,6 s |

Com 5 s de atraso, a linha certa cai de 77% para 60%. O GitHub Pages não envia os cabeçalhos que liberam
mais de um núcleo; com 4 núcleos, o base levou 1,8 s no notebook.

**Limites:** poucas músicas, de estúdio; salão simulado; letra do CD reconstruída à mão; tempos de
referência gerados por um Whisper maior, da mesma família. Não foram testados celular real, chip gráfico
(WebGPU), salão real, bateria e aquecimento.

## 5. Por que não agora

1. **O erro custa caro no palco.** Mesmo com 89%, são uns 26 s com a linha errada na tela numa música de
   4 min. Uma tela que pula na hora errada atrapalha mais do que uma parada.
2. **O celular provavelmente não acompanha.** O aceitável seria uns 3 s por trecho; a estimativa é de 24 s.
3. **A ministração exigiria um toque para pausar**, justamente o que se queria evitar.
4. **Fere regras do projeto:** exigiria exceção ao "sem dependências em runtime" e o **PWA antes**, para
   guardar o modelo offline.

**Quando retomar:** depois do PWA, começando por medir a velocidade nos celulares da equipe, com WebGPU.
Até 3 s por trecho, vale gravar um ensaio real; acima de 5 s, manter arquivado.

---

## 6. O que a pesquisa sugere para o Louvai (propostas)

O problema de fundo continua: **virar a página com as mãos no instrumento**. Medições no app e no
`louvai.json` publicado em 2026-09-12:

- **Viradas:** mediana de **5 páginas** por música no celular (412×780, fonte padrão; máximo 12) e 3 no
  tablet em pé. Das 289 viradas do repertório no celular, **268 (93%) caem no meio de uma seção**.
- **Repetições:** 36 das 65 músicas com seções marcadas repetem o nome de alguma seção.
- **Digitação:** dos 21 itens de escala, **nenhum** tem duração e só 1 tem observação; das 70 músicas,
  1 tem observação. Recurso que depende de preencher campo tende a não ser usado.
- **Lacuna:** a observação do item da escala (`it.note`) **não aparece na Apresentação**. Está no detalhe
  da escala e no texto do WhatsApp, mas não na tela de quem toca.

| # | Proposta | Inspiração | Tamanho |
|---|---|---|---|
| 1 | **Recado do dia na Apresentação**, e na última página **"A seguir: música · Tom · Capo"** | Lacuna do próprio app | Pequeno |
| 2 | **Virada antecipada**: ver o começo da próxima página antes de terminar a atual | Meia página do [forScore](https://forscore.co/?p=345) e do [Music Stand](https://apps.apple.com/app/id368561278) | Médio |
| 3 | **Roteiro do dia**: a ordem das seções naquele culto (V1 · R · V2 · R · P · R), e a cifra se monta nessa ordem | [Flow do OnSong](https://onsongapp.com/docs/features/flow/) | Médio a grande |
| 4 | **Rolagem que aprende**: guarda a velocidade de cada música quando a pessoa ajusta; o toque pausa e retoma | [Autoscroll do OnSong](https://onsongapp.com/docs/features/autoscroll/) | Pequeno |

- **Proposta 2, dois desenhos possíveis.** *Meia página:* um toque troca só a metade de cima e outro
  completa; dá folga de meia página, mas dobra os toques. *Espiada:* as primeiras linhas da próxima
  página aparecem esmaecidas no rodapé; mantém um toque por página, mas dá menos folga e ocupa espaço.
  **Escolhida a espiada**, depois de medir as opções no repertório.
- **Propostas 3 e 4 se completam.** Na seção 4, só escrever a música na ordem cantada levou a rolagem
  constante de 74% para 94% de linha na tela, sem microfone. O manual do OnSong faz a mesma
  recomendação: a rolagem se perde nas repetições, e o Flow resolve. O roteiro precisa ser montado
  **tocando nas seções**, não digitando, e só serve quando o combinado é seguido.

**Fora por enquanto**
- **Telas sincronizadas** (o líder vira, todos acompanham): as
  [Sessions do Music Stand](https://help.planningcenter.com/en/138513-link-multiple-devices-to-control-page-turning.html)
  exigem internet em todos os aparelhos; no Louvai, exigiria servidor.
- **Chat e indisponibilidade da equipe** (LouveApp, Asaph): exigem servidor. Já estão na fase online do ROTEIRO.
- **Metrônomo:** depende de alguém cadastrar o BPM de cada música.

Os recursos dos outros apps foram conferidos em lojas e manuais, pelos resumos da busca; nenhum foi
instalado e testado.

---

## 7. Apêndice — o seguidor de letra

Protótipo do laboratório, guardado para uma retomada. **Não faz parte do app.** Uso:
`criaSeguidor(linhas, secoes, ajuste).ouve(textoOuvido, segundosDesdeOUltimo)`, em que `secoes` são os
índices das linhas que abrem seção. Ajuste escolhido com as 6 gravações:
`{limiar:0, charsPorSeg:4, peso:0.6, saltoSec:0.02, saltoLivre:0.002, mudo:0.15, confianca:0.6}`.

```js
// Seguidor de letra: recebe o que foi ouvido nos ultimos segundos e estima a linha atual da letra.
// Compara pelo SOM aproximado (o reconhecedor troca palavra, mas acerta boa parte dos sons).
export function som(s){
  return s.normalize("NFD").replace(/[\u0300-\u036f]/g,"").toLowerCase().replace(/[^a-z]/g,"")
    .replace(/ch|sh|x/g,"s").replace(/ss|sc(?=[ei])|c(?=[ei])|z/g,"s").replace(/qu(?=[ei])|q|c/g,"k").replace(/lh/g,"l").replace(/nh/g,"n").replace(/ph/g,"f")
    .replace(/gu(?=[ei])/g,"g").replace(/h/g,"").replace(/y/g,"i").replace(/w/g,"v").replace(/(.)\1+/g,"$1").replace(/m(?![aeiou])/g,"n");
}
export function criaSeguidor(linhas,secoes,op={}){
  const {peso=.45,saltoSec=.02,saltoLivre=.002,charsPorSeg=11,confianca=.5,mudo=.15,limiar=0}=op;
  let letra="";const linhaDe=[],inicio=[];
  linhas.forEach((l,i)=>{inicio.push(letra.length);const s=som(l);letra+=s;for(let k=0;k<s.length;k++)linhaDe.push(i);});
  const N=letra.length,ini=secoes.map(s=>inicio[s]);
  let p=new Float64Array(N).fill(1e-5);for(let i=0;i<Math.min(8,N);i++)p[i]=1;
  let mostrada=0;
  function casa(h){                                   // melhor alinhamento terminando em cada ponto da letra
    let a=new Float64Array(N+1),b;
    for(let i=1;i<=h.length;i++){b=new Float64Array(N+1);
      for(let n=1;n<=N;n++)b[n]=Math.max(a[n-1]+(h[i-1]===letra[n-1]?1:-.8),a[n]-.6,b[n-1]-.6,0);
      a=b;}
    return a;
  }
  return {
    ouve(texto,dt){
      const h=som(texto).slice(-70),s0=h.length>=4?casa(h):null,melhor=s0?Math.max(...s0):0,base=limiar*h.length,reconheceu=!!s0&&melhor>base,q=new Float64Array(N);let tot=0;for(const v of p)tot+=v;
      const max=Math.round(dt*charsPorSeg*2.2),media=dt*charsPorSeg*((limiar?reconheceu:h)?.75:mudo);let z=0;const passo=[];
      for(let d=0;d<=max;d++){const w=Math.exp(-(((d-media)/(dt*charsPorSeg*.7))**2)/2)+(d===0?.4:0);passo.push(w);z+=w;}
      for(let i=0;i<N;i++){const v=p[i]/tot;if(v<1e-7)continue;for(let d=0;d<=max&&i+d<N;d++)q[i+d]+=v*passo[d]/z*(1-saltoSec-saltoLivre);}
      for(const s of ini)for(let k=0;k<30&&s+k<N;k++)q[s+k]+=saltoSec/ini.length/30;
      for(let i=0;i<N;i++)q[i]+=saltoLivre/N;
      if(reconheceu)for(let i=0;i<N;i++)q[i]*=Math.exp(peso*Math.max(0,s0[i+1]-base));
      let m=0;for(const v of q)m+=v;for(let i=0;i<N;i++)q[i]/=m;p=q;
      const massa=new Float64Array(linhas.length);for(let i=0;i<N;i++)massa[linhaDe[i]]+=p[i];
      let best=0;massa.forEach((v,i)=>{if(v>massa[best])best=i;});
      const conf=(massa[best-1]||0)+massa[best]+(massa[best+1]||0);
      if(conf>=confianca&&(!limiar||reconheceu||best===mostrada+1))mostrada=best;
      return {linha:mostrada,bruta:best,conf};
    }
  };
}
```
