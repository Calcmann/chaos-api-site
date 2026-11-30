# CHAOS — Página pública para verificação da YouTube Data API v3

Este diretório contém uma página pública simples usada para preencher os dois campos
obrigatórios do Google Cloud Console (Domínio do app):

- **Página inicial do aplicativo** → `index.html`
- **Link da Política de Privacidade do aplicativo** → `privacy.html`

## Antes de publicar

1. Edite `privacy.html` e troque `seu-email@exemplo.com` pelo seu e-mail real de contato.
2. (Opcional) Ajuste os textos se quiser detalhar quais dados o CHAOS realmente acessa.

## Publicar no GitHub Pages (gratuito, gera URL https://)

1. Crie um repositório público no GitHub, por exemplo `chaos-api-site`.
2. Envie os três arquivos (`index.html`, `privacy.html`, `README.md`) para a branch `main`.
3. No repositório, vá em **Settings → Pages**.
4. Em **Source**, selecione **Deploy from a branch** → branch `main` → pasta `/ (root)` → **Save**.
5. Aguarde alguns minutos. Os links finais serão:
   - Homepage: `https://SEU-USUARIO.github.io/chaos-api-site/`
   - Privacidade: `https://SEU-USUARIO.github.io/chaos-api-site/privacy.html`

## Alternativas

- **Google Sites**: criar site público e usar as URLs geradas.
- **Notion**: publicar uma página como site público e usar as URLs geradas.

## Verificação no Google Cloud Console

- Os dois campos devem começar com `https://`.
- A homepage deve ser a raiz do site (ex.: `https://SEU-USUARIO.github.io/chaos-api-site/`).
- O link de privacidade deve abrir diretamente a página da política.
