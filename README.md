# Air CSM Command Center

Your personal daily operations dashboard — email triage, follow-ups, meetings, and weekly digest, powered by Granola + Gmail + Claude AI.

---

## Deploy to Vercel (10 minutes)

### Step 1 — Get your Anthropic API key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Click **API Keys** → **Create Key**
3. Copy the key (starts with `sk-ant-...`) — you'll need it in Step 4

### Step 2 — Push this folder to GitHub
1. Go to [github.com](https://github.com) → **New repository**
2. Name it `csm-command-center`, set it to **Private**
3. Upload the contents of this folder (drag the files in, or use git):
   ```
   csm-command-center/
   ├── api/
   │   └── claude.js
   ├── public/
   │   └── index.html
   ├── vercel.json
   ├── package.json
   └── README.md
   ```

### Step 3 — Connect to Vercel
1. Go to [vercel.com](https://vercel.com) → **Add New Project**
2. Click **Import** next to your `csm-command-center` repo
3. Leave all build settings as defaults — Vercel will auto-detect everything
4. Click **Deploy** (it'll fail on first try — that's expected, you need the env var)

### Step 4 — Add your API key
1. In Vercel, go to your project → **Settings** → **Environment Variables**
2. Add a new variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your key from Step 1
   - **Environment:** Production, Preview, Development (check all three)
3. Click **Save**

### Step 5 — Redeploy
1. Go to **Deployments** tab → click the three dots on the latest deployment → **Redeploy**
2. Wait ~30 seconds
3. Click the URL Vercel gives you — your dashboard is live

---

## Your daily habit

Bookmark the Vercel URL. Open it every morning — it auto-syncs on load.

| Day | What loads |
|-----|-----------|
| Monday | "Your week ahead" digest |
| Friday | "Week in review" digest |
| Any day | On-demand view of all tabs |

---

## MCP connections (Granola + Gmail)

The app calls Granola and Gmail through Claude's MCP layer. For these to work on your deployed site, you need to ensure your Anthropic account has MCP access enabled and the `anthropic-beta: mcp-client-2025-04-04` header is active (it is — the proxy sets it automatically).

If Granola or Gmail data isn't coming through, the app gracefully falls back to sample data so the UI always works.

---

## File structure

```
api/claude.js       → Serverless proxy (keeps your API key off the frontend)
public/index.html   → The full dashboard app
vercel.json         → Routes /api/* to serverless functions, /* to the app
package.json        → Project metadata
```

---

## Adding future features

To re-enable **Account Health** tab or add new panels, open this conversation in Claude and ask — all the context is there.
