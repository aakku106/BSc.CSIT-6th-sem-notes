# AGENTS.md

Eleventy 3 "Digital Garden" site (Obsidian Digital Garden template) publishing the unified BSc.CSIT notes vault (all semesters, organized as `1st_sem/` … `8th_sem/`; official 2079 syllabi extracted for all 55 subjects, with 6th semester also carrying notes, past papers, and exam analysis). Deployed to GitHub Pages on push to `main` via `.github/workflows/deploy.yml` (Node 22, `npm ci`, `npm run build`), served under path prefix `/csit/` at `https://www.adarashagaihre.com.np/csit/` (repo `aakku106/csit`).

## Content lives only in `src/site/notes/`

- All published content is under `src/site/notes/`; subdirs mirror the unified Obsidian vault (`6th_sem/TW/`, `6th_sem/TW/Old_sets/`, semester hubs and subject hubs + `Syllabus.md` across `1st_sem/` … `8th_sem/`). Everything else in the tree (`src/helpers/`, `src/plugins/`, `src/site/*.njk`) is build/site code, not content.
- **Every `.md` under `src/site/notes/` is rendered at build time.** `"dg-publish"` does **not** gate page generation — it only filters the fallback home listing (`src/site/index.11tydata.js`) and the random-note picker. The repo keeps it `true` on every note (Obsidian-side convention); keep/restore it when editing.
- Notes use **single-line JSON frontmatter** (e.g. `{"dg-publish":true,"permalink":"/6th-sem/tw/syllabus/","tags":["syllabus","exam","tw"],...}`) — keep this shape, do not reformat to block YAML. `\|` must stay escaped inside strings; `src/helpers/matterOptions.js` strips it before YAML parse.
- `permalink:` in frontmatter sets the URL (trailing slash). Omit it and the note falls back to the layout default `/notes/<fileSlug>/` (`src/site/_includes/layouts/note.njk`). The note tagged `gardenEntry` (`BSc.CSIT.md`) becomes the site home at `/`. New-semester subject hubs live at `/<nth>-sem/<folder-slug>/` and their syllabi at `/<nth>-sem/<folder-slug>/syllabus/` (folder slugs from `@sindresorhus/slugify`, e.g. `1st-sem/iit/`, `5th-sem/web-tech/`).
- `src/site/notes/README.md` (`/readme/`) and `src/site/notes/AGENTS.md` (`/agents/`) are **published notes** carrying vault-style guidance — treat them as content, not repo instructions (their layout tree and claims do not match this repo).
- The vault's `assets/` folder (source syllabus PDF, `assets/README.md`, and `assets/tools/` extraction/sync scripts) is intentionally **not** mirrored into `src/site/notes/`; only the published notes/docs are synced via `assets/tools/sync_site.py`.
- Filenames carry intentional typos (`Software Engenearing.md`, `Mode_I.md`, `NotificationServive.cs`) that permalinks and wikilinks depend on — never "fix"/rename them.

## Links: the dead-link gotcha

`[[wikilinks]]`, `[[Page|Alias]]`, `[[Note#Heading]]`, and markdown relative `.md` links are resolved at build time to real permalinks. Links to vault files **not present** under `src/site/notes/` render as dead links pointing to `/404`. Because the vault is semester-first, wikilinks must use **full vault paths**: `[[6th_sem/CDC/Syllabus]]`, not `[[Syllabus]]` — the resolver looks up the exact path under `src/site/notes/` (no basename fallback). The repo holds all semester hubs, all 55 subject hubs and `Syllabus` notes, plus the 6th-sem `EXAM`, `Old_sets/`, and lab notes, so those links resolve live. Only link to files that actually exist in `src/site/notes/` (e.g. the `[[wikilinks]]` doc example in the published `README.md` is intentionally a dead link).

## Commands

- `node_modules` is not committed — run `npm install` first (Node 22).
- `npm run dev` — Eleventy `--serve` + sass watch. Dev only skips HTML/JSON minification; image optimization runs in both dev and prod. Runs `get-theme` once at startup, which **fetches `THEME` from `.env` — needs network**.
- `npm run build` — full prod build: `get-theme` (network) → compressed sass + eleventy in parallel. Deliberately memory-heavy (`build:eleventy` sets `UV_THREADPOOL_SIZE=16`, `NODE_OPTIONS=--max-old-space-size=3072`). Output `dist/` (gitignored).
- `npm test` — `vitest run`; unit tests colocated in `src/helpers/*.test.js` and `src/helpers/__tests__/`. Covers helper logic only, never a full build.
- No lint or typecheck script exists — `npm test` is the only verification.

## Site config & plugins (not content)

- `.env` is **tracked in git** and is the main config: `SITE_NAME_HEADER`, `SITE_BASE_URL`, `THEME`, `BASE_THEME`, per-feature flags (`dgHomeLink`, `dgShowToc`, `dgEnableSearch`, …). Per-note frontmatter overrides env defaults; there are no secrets committed.
- Feature plugins live in `src/plugins/` (`dg-search`, `dg-filetree`, `dg-link-preview`, `dg-timestamps`, `dg-math`). `src/site/_includes/plugins/` is **generated and gitignored** — edit plugin templates in `src/plugins/`, never the copies. Enable/disable via the optional `src/plugins/plugins.json` registry (absent = all enabled).
- Build new plugins by following `skills/garden-plugin-author/SKILL.md` (also describes the existing plugin API).
- Custom styling: `src/site/styles/custom-style.scss`. A downloaded Obsidian theme is written to `src/site/styles/_theme.*.css` (gitignored).

## Build quirks

- HTML minification (with per-input caching in `.eleventy.js`) applies only in prod (`ELEVENTY_ENV=prod`).
- Markdown extensions: Obsidian callouts `> [!note]`, `ad-*` fenced callouts with `title:/icon:/collapse:/color:` metadata lines, plus `mermaid`, `transclusion`, `gist`, `plantuml` fences, and image width syntax `![[img.png|400]]`.
- Images become responsive `<picture>` (500/700 widths, webp/jpeg) unless `USE_FULL_RESOLUTION_IMAGES=true`; images sharp can't decode keep their original `<img>`.