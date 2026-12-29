# AGENTS.md

Working rules for AI coding agents in this repository, an MkDocs Material site. Commands are in [README.md](README.md). If a parent folder has its own `AGENTS.md`, read that first.

## Release

- Work on `dev`. `main` is the live site and changes only by merging `dev`.
- Do not merge to `main` until the owner has checked the staging preview and said so.
- Use a regular merge, not a squash merge. Return to `dev` after pushing `main`.
- The live build uses what is committed in `docs/`; it does not run `sync_docs.py`. Sync first.
- `stage_deploy.sh` runs `git add .`. Add local-only files to `.gitignore` before creating them.

## Editing

- `sync_docs.py` copies most pages into `docs/`. If a path is a destination in its `FILE_MAP`, edit the source file, not the copy.
- Edit everything else in `docs/` directly, including each `index.md`, `profile.md`, and `tags.md`.
- Tags and blog categories come from the allowed lists in `mkdocs.yml`. The build fails on any other value.
- When a page moves, add a `redirect_maps` entry in the same commit. Never remove an existing one.
- Set `slug:` on every blog post, and do not add posts to `nav`.

## Environment

- Use `pixi run`, including `pixi run python`.
- Keep both platforms in `pixi.toml`: the live site is built on Linux.
- In `mkdocs.yml`, keep the `blog` plugin before `tags`.

## Checks

```bash
pixi run sync-docs                   # expect "0 failed"
pixi run mkdocs build --strict       # must exit 0
```

A strict build checks links, not content. After moving or renaming pages, reread the overview pages that point to them, and run any code sample whose output is shown.
