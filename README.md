# PIXELPLAY — GitHub Pages Website

## Files
- `index.html` — page structure
- `styles.css` — responsive styling
- `app.js` — filters, modal, admin studio, player and mini-games

## Run locally
Open `index.html` in a modern browser, or use VS Code Live Server.

## Deploy to GitHub Pages
1. Create a public GitHub repository named `pixelplay`.
2. Upload **all three files** (`index.html`, `styles.css`, `app.js`) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch `main` and folder `/(root)`, then Save.
6. Your site will appear at `https://YOUR-USERNAME.github.io/pixelplay/`.

## Admin
Open the hidden Admin Studio using Ctrl+Shift+A (Cmd+Shift+A on Mac), or the Supporters portal. Demo code: `POKI-ADMIN-2026`.

## Important limitations
This is a static GitHub Pages project. Custom games and Whop URL are stored in the current browser's `localStorage`; they do not sync to other visitors/devices. The admin code is visible in client-side JavaScript and is not secure authentication. Some external games block iframe embedding.
