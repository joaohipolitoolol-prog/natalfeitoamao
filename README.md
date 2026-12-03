# Natal Feito à Mão (várias LPs)

Monorepo de landings de Natal e afins. A oferta **atual da raiz** é Almofadas Natalinas (crochê), não mais o presépio de feltro.

Repo: `joaohipolitoolol-prog/natalfeitoamao`.

## Ao vivo

- URL: https://natalfeitoamao.vercel.app (redireciona para `/almofadas-natalinas`)
- ESP: https://natalfeitoamao.vercel.app/cojines-navidenos
- O projeto Vercel **não aparece** no time `joaos-projects-251e5765` com o nome `natalfeitoamao`. O site está no ar (último HTML em 26/11/2026, alinhado ao último push). Trate a conexão/conta do projeto como **incerta** até alguém confirmar o nome do projeto e como publica (provavelmente CLI).

## Estrutura

- `vercel.json` — `outputDirectory: dist`, redirect `/` → `/almofadas-natalinas`
- `dist/` — o que a Vercel publica (não apague; é a pasta de saída)
- `dist/almofadas-natalinas/` — LP BR vigente
- `dist/cojines-navidenos/` — LP ES
- `dist/assets/` — JS, CSS e imagens compartilhados (vários arquivos versionados; use o que a página vigente já aponta)
- `dist/index.html` e outras pastas em `dist/` — LPs antigas ou paralelas (presépio, cursos, Halloween, etc.). Não apagar.
- `delivery/` — PDFs e setup de entrega (almofadas, presépio, Hotmart ES)
- `docs/releases/` — notas de releases antigas
- `api/` — `geo.js`, `rates.js`
- `tests/` — testes de checkout/tracking
- `halloween-it/`, `halloween-it-v2/` — LPs à parte, fora do `dist`
- `.openai/hosting.json` — config de ChatGPT Sites; não é o deploy da Vercel

## Onde mexer (oferta vigente)

### Almofadas BR (`/almofadas-natalinas`)

- Textos: `dist/almofadas-natalinas/index.html`
- Checkout, preço e pixels: `dist/assets/almofadas-config-v2.js`
  - Checkout Wiapy: `pay.wiapy.com/WRskTegblPLb`
  - Preço atual: **R$ 29** (âncora R$ 47 no HTML)
- Lógica da página: `dist/assets/almofadas-page-v4-20261024.js`
- Página de saída: pasta `voltar` da oferta + `natal-exit-prompt-v4-20261024.js`
- Imagens: `dist/assets/almofadas-*.webp`

### Cojines ES (`/cojines-navidenos`)

- Textos: `dist/cojines-navidenos/index.html`
- Checkout e preço: `dist/assets/cojines-config-es-v2.js` (Hotmart, **US$ 12**)
- Página: `dist/assets/cojines-page-es-v3-20261024.js`

Outras ofertas em `dist/` têm o próprio `index.html` e um JS de config/checkout em `dist/assets/`. Confira o `<script src>` da página antes de editar um arquivo antigo (`-v1`, `app.js` do feltro, Cakto, etc.).

O README antigo falava do presépio de feltro a R$ 37 em `dist/index.html` e `dist/assets/app.js`. Isso **não** é mais a raiz do site.
