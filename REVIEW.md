# Review rules for the tolstoy.life parent repository

What `/code-review` should check here besides bugs. This repository holds the project files, `docs/`, `lightrag/` and the submodule pointer; the site's content and code have their rules in `website/REVIEW.md`.

## Always flag

- Any change to `primary-sources/`. The binaries are read only.
- A research claim in `docs/research/` (a dossier, extract or index page) that doesn't name the source it comes from: the Jubilee Edition volume and page, the TEI file, or the archive item.
- A file inside `docs/` or other subfolders named in capitals. Only the top-level project files (`CLAUDE.md`, `AGENTS.md`, `MANIFEST.md`, `README.md`, `TODO.md`, `LOG.md`, `ROADMAP.md`) and `README.md` / `INDEX.html` anywhere are uppercase.
- A new evergreen doc in `docs/` without a `changelog:` front matter block (see `docs/editorial/conventions.md`).
- A submodule bump of `website` that points at a commit not on the website's `main`.
- Anything from `_generated/`, `_resources/`, `projects/` or `tools/` added to git. They are local only or have their own repositories.
- A comment longer than one short unwrapped line, hard-wrapped prose in markdown or YAML, or a file, folder or variable named in a language other than English.
- The words "own", "owner", "owning", "ownership" (also "its own", "your own") in docs or comments. Quotations, other people's named terms, file names and web addresses are exempt.

## Never flag

- Older entries in `LOG.md` and dated reports in `docs/` written before a rule changed.
- British spellings ("organised", "romanisation"). The project writes them.

## Skip

- `website/` (reviewed in its repository), `primary-sources/`, `__backup/`, `__scrap/` and `.dive-venv/`.
