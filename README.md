[![arckhe-inema-sitefilm — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-inema-sitefilm/)

# arckhe-sitefilm — Sinal

Site scroll-film do [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-inema-sitefilm): a página inteira é um plano-sequência que roda conforme o visitante rola, e se dissolve no conteúdo do portal ao final. Construído com a skill [scroll-film-studio](https://github.com/linnoff88-dev/fable5skill) (fable5skill).

**Jornada:** Ruído (dados dispersos) → Convergência → Núcleo → Rede → Portal — literalizando o slogan "acesso centralizado aos seus cursos e plataformas".

## As 5 versões (menu no topo de todas)

| Versão | URL | Lane / Engine | Estética |
|---|---|---|---|
| **Filme I** | [/](https://linnoff88-dev.github.io/arckhe-arckhe-sitefilm/arckhe-sitefilm/) | Lane C — Agnes AI (US$0), keyframes interpolados | partículas ciano/violeta, orgânico |
| **Filme II** | [/index2.html](https://linnoff88-dev.github.io/arckhe-arckhe-sitefilm/arckhe-sitefilm/index2.html) | Lane C (mesma footage) — *Director's Cut* | abertura com o filme dentro das letras SINAL, voo pela tipografia, dots de capítulo clicáveis, timeline de scrub |
| **Filme III** | [/index3.html](https://linnoff88-dev.github.io/arckhe-arckhe-sitefilm/arckhe-sitefilm/index3.html) | Lane B — Kie.ai Seedance v1 Lite (720p) | neon-geométrico, túnel roxo/verde |
| **Code I** | [/lane-a.html](https://linnoff88-dev.github.io/arckhe-arckhe-sitefilm/arckhe-sitefilm/lane-a.html) | Lane A — GSAP + Lenis puro | vertical, ciano, partículas em canvas |
| **Code II** | [/lane-a2.html](https://linnoff88-dev.github.io/arckhe-arckhe-sitefilm/arckhe-sitefilm/lane-a2.html) | Lane A v2 — corrida horizontal pinada | âmbar, números outline, containerAnimation |

## Como cada filme foi feito

- **Filme I/II (Agnes, US$0):** 6 keyframes encadeados via img2img derivado (`agnes-image-2.1-flash`), 5 clipes interpolando pares A→B (`agnes-video-v2.0`, `mode:keyframes`), gate de SSIM em cada emenda. 141 frames de scrub em `frames/`.
- **Filme III (Kie.ai, ~112 créditos):** cadeia Lane B verdadeira — cada clipe parte do **último frame real do anterior** (`bytedance/v1-lite-image-to-video`). 301 frames em `frames-kie/`. Runner: `kie-chain.sh` (upload → createTask → poll → download → extração de frame → SSIM). `fal-chain.sh` é o runner equivalente para fal.ai.
- **Engine de scrub (Filmes):** canvas + ImageBitmap sliding window (decode fora da main thread), playhead com lerp, header com luminância adaptativa, dissolve na cor da emenda do último frame.
- **Code I/II:** zero assets — só GSAP/ScrollTrigger/Lenis de CDN; jank max ~17-19ms.

## Verificação

Todas as páginas implementam o contrato de dev da skill: `?jump=<scrollY>` pousa pré-rolado e `window.__ready` sinaliza página pronta. `verify.js` (puppeteer-core + Chromium) tira screenshots em qualquer ponto do scroll e roda o teste de jank (p95/max de deltas de rAF, nunca FPS médio).

```bash
python3 -m http.server 8931          # servir local
node verify.js jank http://localhost:8931/index.html
node verify.js shot "http://localhost:8931/index3.html?jump=4600" out.png 1440 900
```

## Estrutura

```
index.html        Filme I  (Lane C, Agnes)         frames/       141 frames Agnes
index2.html       Filme II (Director's Cut)         frames-kie/   301 frames Seedance
index3.html       Filme III (Lane B, Kie Seedance)  kie-chain.sh  runner Kie.ai
lane-a.html       Code I  (GSAP vertical)           fal-chain.sh  runner fal.ai
lane-a2.html      Code II (GSAP horizontal âmbar)   verify.js     harness puppeteer
```

Intermediários de build (clipes brutos, keyframes) ficam fora do repo (`.gitignore`) — só o runtime é publicado. Nenhuma API key no repositório.
