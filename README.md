# AURUM - Consultoria Financeira (site)

Arquivos estáticos para publicar o site via Vercel ou GitHub Pages.

## Estrutura
- `index.html` — página principal exportada do Framer
- `.nojekyll` — desativa o Jekyll no GitHub Pages
- `.gitignore` — ignora arquivos temporários do sistema
- `.gitattributes` — normaliza final de linha (LF)
- `vercel.json` — configuração simples para deploy estático na Vercel

## Publicação na Vercel
1. Crie um novo projeto em https://vercel.com/new.
2. Selecione este repositório e defina o diretório raiz como a pasta `aurumconsultoria.framer.website/` (se o repositório tiver outros arquivos na raiz).
3. Framework Preset: `Other` (Site estático). Não precisa de build command nem output directory.
4. Deploy e teste a URL gerada.

## Publicação no GitHub Pages
1. Crie um repositório no GitHub (ex.: `aurum-site` ou `seuusuario.github.io`).
2. No terminal, dentro desta pasta, execute:
   ```sh
   git init
   git add .
   git commit -m "Site inicial"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/SEU-REPO.git
   git push -u origin main
   ```
3. No GitHub: Settings → Pages → Build and deployment:
   - Source: Deploy from a branch
   - Branch: `main` e pasta `/ (root)`
   - Save
4. Aguarde 2–5 minutos e acesse: `https://seuusuario.github.io/SEU-REPO/`

Para domínio próprio, adicione um arquivo `CNAME` na raiz com o domínio e configure o DNS conforme a documentação do GitHub Pages.

