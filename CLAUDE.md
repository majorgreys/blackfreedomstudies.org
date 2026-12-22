## CSS Theme Isolation

Astro imports all CSS from `.astro` components regardless of build-time conditionals. To keep classic and redesign theme CSS separate:

- **CSS lives in `public/css/`** — `classic.css` and `redesign.css` are plain files, not Astro imports
- **`BaseLayout.astro` loads one via `<link>`** — chosen at build time by `THEME` env var (`classic` or `redesign`)
- **Page templates use `isClassic` ternary** for markup — import `{ Layout, isClassic }` from `src/lib/theme`
- **Never `import` CSS in `.astro` files** — it will leak into both themes

## Tasks

Tasks for this project are kept with the `bd` command; `sifu brief` prints the rules.

### Session Close Protocol
Before saying "done" or "complete", run this checklist:
1. `git status` — check what changed
2. `git add <files>` — stage code changes
3. `git commit -m "..."` — commit code
4. `git push` — push code to remote
