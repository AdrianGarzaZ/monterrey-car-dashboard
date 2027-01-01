# Autos Seminuevos Monterrey, N.L. — Dashboard Comparativo

Self-contained static web dashboard (`index.html`, all 21 verified listing photos embedded, Light/Dark theme toggle, zero build step required).

## Fastest Ways to Get a Shareable Link

### Option 1: Netlify Drop (10 seconds, no CLI/Git)
1. Go to https://app.netlify.com/drop
2. Drag and drop this entire `monterrey-car-dashboard` folder onto the page.
3. Copy the live `https://....netlify.app` link and share it anywhere (works on desktop & mobile).

### Option 2: VS Code → GitHub Pages (Permanent free URL)
1. Open this folder in VS Code (`code .`).
2. In the **Source Control** sidebar, click **Publish to GitHub** (choose Public repository).
3. On GitHub, go to **Settings → Pages → Build and deployment → Branch: `main` (`/ (root)`) → Save**.
4. Your dashboard will be live at `https://<your-username>.github.io/monterrey-car-dashboard/`.

### Option 3: Vercel / Cloudflare Pages CLI
- **Vercel:** `npx vercel --prod`
- **Cloudflare Pages:** `npx wrangler pages deploy . --project-name monterrey-car-dashboard`

### Option 4: Temporary Live Share via VS Code Port Forwarding
1. Start a local server in VS Code (e.g., Live Server extension or `python -m http.server 8080`).
2. Open the **Ports** panel in VS Code → **Forward a Port** (`8080`) → right-click → **Port Visibility → Public**.
*(Note: this link stops working once VS Code or your PC is closed.)*
