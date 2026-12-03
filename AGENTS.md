# Instruções para qualquer IA (ChatGPT, Cursor, agentes)

Textos curtos, em português (pt-BR). Mudança mínima. Economize crédito.

## Antes de mexer

1. `git pull` (nunca trabalhar em cima de uma cópia atrasada).
2. Commits pequenos, só o que foi pedido.

## Fonte da verdade

- O GitHub (`joaohipolitoolol-prog/natalfeitoamao`, branch `main`) é a fonte da verdade.
- Commit e **push em `main` antes** de qualquer deploy na Vercel.
- A Vercel nunca fica à frente do GitHub.
- **Nunca** faça `git push --force` (nem `--force-with-lease` em `main`).

## Segredos

Nunca commitar tokens, senhas, chaves ou arquivos `.env`. Neste repo o código não lê `process.env`. Pixels e checkouts das LPs vigentes estão nos JS de config em `dist/assets/` (são públicos na página). Não acrescente tokens de CAPI ou webhook.

A conta/projeto Vercel desta URL não foi encontrada no time `joaos-projects-251e5765`. Não invente nomes de variáveis de ambiente.

## Não mexer (sem ordem explícita)

- Pixels Meta nos configs (`pixel` e `additionalPixels` em `almofadas-config-v2.js` e `cojines-config-es-v2.js`) e scripts de pixel já referenciados no HTML.
- Webhooks e CAPI (não criar nem alterar sem ordem).
- A preservação de UTM/origem na ida ao checkout (scripts da página e de recuperação).
- Dados bancários ou fiscais.
- Não apague pastas antigas em `dist/`, `delivery/`, `docs/` ou `halloween-it*`.
- Não mude o `outputDirectory: dist` nem o redirect `/` → `/almofadas-natalinas` em `vercel.json` sem ordem.
- A raiz do site é Almofadas Natalinas, não o presépio de feltro.

## Deploy (passo a passo)

1. `git pull`
2. Altere o que foi pedido (em geral arquivos em `dist/` da oferta vigente) e acrescente uma linha em `CHANGELOG.md`.
3. `git add` · `git commit` · `git push origin main` (fast-forward).
4. **Publicar na Vercel:** o projeto desta URL não está visível no time atual. Confirme o projeto/conta antes de rodar `vercel --prod`. Não publique em outro projeto (por exemplo `almofadas-natal-upsell-combo`) no chute.
5. Confira https://natalfeitoamao.vercel.app/almofadas-natalinas (HTTP 200).

Enquanto a conexão Git não for confirmada, um push **pode não** atualizar o site sozinho.

## Changelog

Toda alteração adiciona uma linha em `CHANGELOG.md` com a data (fuso America/Sao_Paulo), o que mudou e o hash do commit.
