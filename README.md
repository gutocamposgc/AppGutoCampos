# GearManager

App PWA de gestão de equipamentos de fotografia e audiovisual para produções: controle de saída/devolução, agenda de produções, alerta de conflito de datas e exportação de listas.

## Rodar localmente

```bash
npm install
npm run dev
```

Abre em `http://localhost:5173`.

## Gerar build de produção

```bash
npm run build
```

Isso cria a pasta `dist/` com tudo pronto: HTML, JS, CSS, manifest da PWA e service worker para funcionar offline.

## Publicar (Netlify — recomendado)

### Opção 1: arrastar e soltar (mais simples)
1. Rode `npm run build`.
2. Acesse [app.netlify.com/drop](https://app.netlify.com/drop).
3. Arraste a pasta `dist/` gerada.
4. Pronto — você recebe uma URL pública (ex: `gearmanager-xyz.netlify.app`).

### Opção 2: conectar ao GitHub (deploy automático)
1. Suba este projeto para um repositório no GitHub.
2. Em [netlify.com](https://netlify.com) → "Add new site" → "Import an existing project".
3. Conecte o repositório.
4. Configurações de build:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
5. Cada `git push` atualiza o site automaticamente.

## Publicar (Vercel — alternativa)

1. Suba o projeto pro GitHub.
2. Em [vercel.com](https://vercel.com) → "Add New Project" → selecione o repositório.
3. O Vercel detecta Vite automaticamente. Clique em "Deploy".

## Depois de publicado

Acesse o link pelo Chrome no Android — vai aparecer o aviso para **"Adicionar à tela inicial"**. O app passa a abrir em tela cheia, com ícone próprio, como um app instalado.

## Publicar na Google Play Store (opcional)

Depois do app estar hospedado com HTTPS (Netlify/Vercel já entregam isso), use o [PWABuilder.com](https://www.pwabuilder.com) para gerar o pacote Android (.aab) e enviar para o Google Play Console. Veja o guia completo em `guia-publicacao-gearmanager.md`.
