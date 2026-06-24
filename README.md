# Pensieve

A personal pensieve for **陈宏强 Richard Chen** —
a single durable place to archive prompts, conversations,
iteration logs, reflections, and references across all my projects.

> *Memories, prompts, conversations, and logs — extracted from my head
> and kept here, so I can examine them later from outside myself.*

**Current version:** `v1.0.0` (2026-06-24)

> 🌹 **Operating / maintaining this site? See [工作台.md](./%E5%B7%A5%E4%BD%9C%E5%8F%B0.md) first.**
> All URLs, daily workflows, token rotation, troubleshooting — one document.
> README is for engineers reading the source; 工作台 is for the human running it.

---

## What this is

A static, fork-and-rebrand-able personal archive site. Two HTML files. One JSON. Hosted on GitHub Pages.

It is intentionally **not** a public blog. It's the place where I save the artifacts that would otherwise rot in chat history, Notion pages I'll reorganize, screenshots I'll lose. The site is publicly accessible to anyone who knows the URL, but `<meta robots noindex>` tells search engines to skip it.

---

## What's inside

| File | Purpose |
| --- | --- |
| **`工作台.md`** | **Operator playbook — read this first.** |
| `index.html` | Public timeline (filter / search / read entries) |
| `admin.html` | Browser-based editor (PAT-authed, GitHub-API-driven) |
| `data/entries.json` | All entry content — the only source of truth |
| `assets/icon*.svg` | Pensieve mark (rose-gradient bowl with rising memories) |
| `assets/entries/YYYY-MM/` | Images uploaded from admin |
| `manifest.json` | PWA — installable to iPhone / Android home screen |
| `LICENSE` | Bilingual proprietary, all rights reserved, ML-training prohibited |
| `CHANGELOG.md` | Version history |
| `.nojekyll` | Tell GitHub Pages: serve files as-is, no Jekyll |

Total weight: ~80 KB before any entries are added.

---

## Entry schema

Every entry in `data/entries.json` looks like this:

```json
{
  "id": "20260624-1600-pensieve-launch",
  "slug": "pensieve-launch",
  "date": "2026-06-24T16:00:00+08:00",
  "title": "Pensieve is born",
  "title_zh": "思之器诞生",
  "project": "Pensieve",
  "kind": "log",
  "tags": ["launch", "meta"],
  "pinned": true,
  "published": true,
  "body": "Markdown content here. Code fences, links, images all work."
}
```

- `project` ∈ `Pensieve | KuaKua | 3RBeauty | Personal | Other` (extendable in `BRAND.projects`)
- `kind` ∈ `log | prompt | conversation | reflection | reference`
- `pinned: true` — entry floats to top of timeline
- `published: false` — entry stays out of the public site (draft)

---

## Deploy to GitHub Pages

After creating the GitHub repo `chenhongqiang2025/pensieve` and pushing this folder:

1. <https://github.com/chenhongqiang2025/pensieve/settings/pages>
2. Source → **Deploy from a branch**
3. Branch → `main` / `/ (root)` → **Save**
4. Wait ~1 minute. Site goes live at <https://chenhongqiang2025.github.io/pensieve/>

---

## Admin token (one-time setup)

The admin commits straight to GitHub from the browser using a fine-grained personal access token.

1. Open <https://github.com/settings/personal-access-tokens/new>
2. Configure:
   - **Token name** → `Pensieve admin`
   - **Description** → `Admin editor for chenhongqiang2025/pensieve`
   - **Resource owner** → `chenhongqiang2025`
   - **Expiration** → 1 year (e.g. `2027-06-24`)
   - **Repository access** → **Only select repositories** → `chenhongqiang2025/pensieve`
   - **Repository permissions → Contents** → **Read and write** ⚠️ Not `Access: read-only` — that's the most common mistake; a Read-only token will let you sign in but every Publish call returns 403.
3. Click **Generate token**, copy it once.
4. Open `admin.html` on your deployed site, paste the token, click **Verify & continue**.
5. The token is stored in the browser's localStorage — never sent to any server.

---

## Fork-and-rebrand

To start a new pensieve for another project (you, a teammate, a friend), fork this repo and change five values:

1. In **`index.html`** → `const BRAND = { ... }` — name, owner, github URL, projects list, kinds list.
2. In **`admin.html`** → `const BRAND = { ... }` (same shape) and `const OWNER` / `const REPO` (target repo).
3. In **`manifest.json`** — `name`, `short_name`, `description`, `id`.
4. The accent color is a single CSS variable: `--p-accent` (light) and same in `[data-theme="dark"]`. Change it in both `index.html` and `admin.html`.
5. Replace `assets/icon*.svg` with your own mark (keep the file names so manifest still resolves).

That's the whole rebrand. The structure, layout, animations, error handling, PWA wiring, markdown rendering all stay.

---

## Architecture, in one paragraph

Two static HTML files. Public `index.html` fetches `data/entries.json` at runtime (with cache-busting), filters / searches / renders client-side. Admin `admin.html` reads and writes `data/entries.json` via the GitHub Contents REST API using a fine-grained PAT held in browser localStorage. Every publish / delete creates a real git commit with a descriptive message, so version history is the audit log. Images upload as their own commits to `assets/entries/YYYY-MM/`. GitHub Pages serves everything as static files via Fastly CDN. No build step. No npm. No framework. Zero runtime dependencies the user can see. The whole site is designed to still work if I do nothing to it for the next ten years.

---

© 2026 Chenhongqiang Richard Chen. All rights reserved.
See [LICENSE](./LICENSE).
