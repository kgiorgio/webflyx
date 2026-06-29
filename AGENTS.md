# AGENTS.md

## Cursor Cloud specific instructions

This repository (`webflyx`) is a boot.dev exercise for learning **git basics**. It is
**content-only** — there is no application, package manager, build system, tests, or
linter.

Repository contents:

- `README.md` — project description
- `contents.md` — index of the collection
- `titles.md` — movie titles in the WebFlyx collection
- `classics.csv` — comma-separated list of classic movies
- `quotes/` — markdown files of memorable movie quotes (`dune.md`, `starwars.md`)

What this means for future agents:

- There is **nothing to install, build, lint, or test**. Do not look for `package.json`,
  a `Makefile`, CI configs, or a dev server — none exist by design.
- The only "tooling" relevant here is `git` itself (pre-installed). The core workflow is
  reading/editing the content files and using normal git operations (`git status`,
  `git log`, `git add`/`commit`/`push`, branching, merging).
- To "run" or verify the project, simply render/inspect the markdown and CSV content and
  confirm git operations work (e.g. `git log --oneline`).
