# THE LOOK — Webpage Repository

A polished, ready-to-deploy static site extracted from your uploaded HTML.

## Quickstart

1. **Download** this folder or clone your GitHub repo once you push it.
2. Open `index.html` directly in your browser **or** run a local dev server:

   ```bash
   npm install
   npm run dev
   ```

   Then open the printed URL in your browser.

## Deploy (GitHub Pages)

- Create a new GitHub repository and push these files.
- In GitHub, go to **Settings → Pages** and select **Deploy from a branch**:
  - Branch: `main`
  - Folder: `/root`
- Your site will be live at a `github.io` URL shortly after.

## Deploy (Netlify)

- Drag-and-drop this folder into the Netlify UI **or**
- Connect your GitHub repo to Netlify and deploy from `main`.

## Structure

- `index.html` — main page (now links to `style.css` and `script.js`)
- `style.css` — all styles extracted from the original inline `<style>`
- `script.js` — optional interactivity (smooth-scrolling for in-page links)
- `assets/` — place images/fonts here
- `.gitignore` — ignores `node_modules`
- `package.json` — includes a minimal dev server
- `LICENSE` — MIT

---
© The Digital Dominion. All rights reserved unless otherwise noted.
