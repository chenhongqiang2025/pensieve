<!-- markdownlint-disable MD024 -->
# Changelog

All notable changes to Pensieve are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/), versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] — 2026-06-24

### Added · Initial release

The first version of Pensieve — a personal pensieve for prompts, conversations, and logs across all projects of Chenhongqiang Richard Chen.

**Public site (`index.html`):**

- Timeline view, grouped by month, newest first.
- Pinned entries floated to the top.
- Filter chips by project (Pensieve / KuaKua / 3RBeauty / Personal / Other) and kind (log / prompt / conversation / reflection / reference) with live counts.
- Full-text client-side search across title, body, and tags. Debounced. `Ctrl/Cmd+K` focus.
- Inline expand reader — click an entry's title or "Read" to expand its full markdown body without leaving the page. Multiple entries can stay open at once for cross-reading.
- Deep links: `#entry-<id>` opens and scrolls to a specific entry.
- Bilingual EN / 中 toggle, persisted in localStorage.
- Light / dark theme, persisted.
- Minimal but adequate Markdown rendering: paragraphs, h2/h3, bold, italic, links, images, lists, blockquotes, hr, inline code, fenced code blocks.
- iOS / mobile polished: 16px form font, ≥44px touch targets, `100dvh`, `env(safe-area-inset-*)`.
- PWA manifest + maskable / apple-touch SVG icons. Installable to home screen with shortcuts to "New entry" and "Timeline".
- `<meta robots noindex>` — site is public on GitHub Pages but discouraged from search engine indexing. Private-by-default-via-obscurity.

**Admin (`admin.html`):**

- GitHub fine-grained PAT gate with up-front write-permission verification (checks `permissions.push` on `GET /repos/...` so a Read-only token is rejected at sign-in, never at publish time).
- Sidebar list of all entries, pinned-first then date-desc, with project / kind / date metadata.
- Editor form with title, optional 中文标题, date picker, project dropdown, kind dropdown, free-form tags, pin-to-top toggle, markdown body.
- Markdown toolbar: bold / italic / h2 / h3 / link / inline code / code block / quote / list / hr / image. Keyboard shortcuts: Ctrl+B / Ctrl+I / Ctrl+K.
- Image upload via toolbar OR paste-from-clipboard. Images go to `assets/entries/YYYY-MM/<filename>` as their own commit.
- Live preview pane (toggle), shares the markdown renderer with `index.html`.
- Publish creates or updates the entry in `data/entries.json` via a single GitHub Contents API commit. SHA-checked to prevent overwrite races.
- Delete removes the entry (images remain in the repo for safety / recovery).
- Actionable error messages: WRITE_DENIED / NOT_FOUND / BAD_TOKEN each produce a specific "here's what to fix in the token UI" message rather than the raw GitHub response.
- Dirty-state tracking with `beforeunload` warning.
- iOS / mobile polished: same form-font, touch-target, safe-area treatment as the public site.

**Architecture:**

- Zero build step. Zero npm dependencies. Two HTML files + one JSON.
- Designed to outlive any framework — vanilla HTML / CSS / JS, hand-rolled markdown renderer, GitHub Pages as host.
- `BRAND` config object at the top of both `index.html` and `admin.html` — fork-and-rebrand: change `OWNER`, `REPO`, `BRAND.name`, `BRAND.projects` and you have a new pensieve for another use case in ten minutes.

**Docs:**

- `README.md` — project overview, what's inside, how to deploy.
- `工作台.md` — operator playbook (URLs, daily workflows, token rotation, troubleshooting).
- `LICENSE` — bilingual proprietary "All rights reserved", with explicit ML-training prohibition on entry content.
- `CHANGELOG.md` — this file.

[1.0.0]: https://github.com/chenhongqiang2025/pensieve/releases/tag/v1.0.0
