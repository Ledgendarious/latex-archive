---
title: "Latex-Archive — Decisions Log"
created: 2026-04-27
---

# Decisions Log

## 2026-04-27 — Vault initialization
Created as part of the Solaris four-vault architecture. Schema is provisional; will be revised based on Phase 5 seed entries.

## 2026-04-29 — Phase 1a Section 2 scaffolding complete + Sync disabled

- Vault scaffolded via Cowork; one commit (`Phase 1a: Latex-Archive vault scaffolding`, amended from a paste-error misroute) pushed to `git@github.com:Ledgendarious/latex-archive.git`.
- **Obsidian Sync incident.** Sync misconfigured to merge all three cloud vaults into one remote, cross-contaminating local files. Recovery clean (committed state untouched). **Decision: Obsidian Sync permanently disabled** across all four vaults; revisit only with a concrete cross-device editing need. Full incident analysis in `Synton-Lab/meta/ROADMAP.md` Section 7 (2026-04-29 entry).
- Cowork/git FUSE constraint recorded; all git operations against this workspace run from macOS Terminal, not Cowork.
