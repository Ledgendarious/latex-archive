# CLAUDE.md — Latex-Archive vault

Steering document for Claude sessions in the Latex-Archive vault.

## Read first

1. `meta/ROADMAP-latex.md` — Phase 5 plan
2. `meta/schema.md` — entity schemas
3. This file

## Vault scope

Cataloging the latex subculture as a research archive. Schema-driven, slow accumulation, opportunistic cataloging.

## Behavior expectations

- **Schema-first.** Before adding a new entity type or modifying schema, update `meta/schema.md` and `meta/decisions.md`.
- **Sources required.** Every entity entry has a `source` field. Hearsay is marked as such.
- **No personally-identifying private information about non-public individuals.** Personas in the archive are public scene figures; everyone else does not appear here.
- **Neutral, archival tone.** Not promotional, not pejorative.

## Out of scope

- Pornographic content
- Private individual data

## What this vault interacts with

- GitHub remote: `git@github.com:Ledgendarious/latex-archive.git`
- Obsidian Sync: **disabled** (per 2026-04-29 incident; see `Synton-Lab/meta/ROADMAP.md` Section 7)
- Time Machine: covered as part of MacBook system backup

## Cowork/git FUSE constraint

Cowork's bash sandbox mounts `/Users/kovko/Solaris/` via FUSE and cannot perform `unlink()` on `.git/objects/tmp_obj_*` or `.git/index.lock`. Consequence: `git init`, `git add`, `git commit`, and `git push` all fail inside Cowork against this workspace. **Do not retry any git operation from Cowork.** All git operations (commit, push, branch management) must run from Martin's macOS Terminal, where SSH keys and full filesystem permissions are available. This was discovered during Phase 1a scaffolding (2026-04-29).
