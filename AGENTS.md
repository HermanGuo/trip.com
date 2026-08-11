# AGENTS.md

## Cursor Cloud specific instructions

### What this repository is

This repo is a **static documentation archive**, not a runnable software application. It is a cloud/Git-side backup of a personal learning library ("PIP — Personal Improvement Plan"). There is **no build system, no dependency manifest, and no backend service** anywhere in the repo (no `package.json`, `requirements.txt`, `Dockerfile`, `Makefile`, lockfiles, etc.).

- The default branch `main` currently contains only a placeholder `README.md`. There is nothing to build or run on `main`.
- The actual content lives on the branch `cursor/backup-cssbb-bilingual-hub-b3e3`: the **CSSBB bilingual hub** — 33 hand-authored bilingual (Chinese/English) Six Sigma study pages at `01_Black_Belt/bilingual_hub/chapters/ch01.html` … `ch33.html`, plus Markdown docs.

### There is no lint / test / build

There are no automated tests, linters, or build steps. Do not look for or invent them. "Running the app" means previewing the static HTML in a browser.

### Previewing the content (the closest thing to "running" it)

The pages are plain static HTML. Serve them with any static file server and open a chapter — no install needed (Python 3 and Node are preinstalled):

```
# From a checkout/worktree of the content branch:
cd 01_Black_Belt/bilingual_hub
python3 -m http.server 8000
# then open http://localhost:8000/chapters/ch01.html
```

Because the content is on a separate branch, you can preview it without leaving your current branch by using a worktree:

```
git worktree add /tmp/pip-content cursor/backup-cssbb-bilingual-hub-b3e3
cd /tmp/pip-content/01_Black_Belt/bilingual_hub && python3 -m http.server 8000
```

### Known caveats (expected, not bugs)

- The chapter pages reference `../assets/hub.css` and `../index.html`, which were **intentionally excluded** from this backup (they exist only on the author's local machine). As a result the pages render as **unstyled plain HTML**. This is expected — the text content, inter-chapter navigation links, and the inline `<script>` section-filter still work.
- The source-of-truth for this material is the author's local machine (`D:\Users\guohw\PIP\`); this repo is a read-oriented backup.

### Update script

No dependencies to install, so the environment update script is intentionally a no-op.
