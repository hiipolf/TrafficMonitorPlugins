# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Layout: single-context

This repository is **single-context**: one shared vocabulary for the whole repo. There is a single `GLOSSARY.md` at the repository root, and architecture decisions live in `docs/adr/`. There is no `GLOSSARY-MAP.md`, and no per-subproject `GLOSSARY.md` files.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root, when it exists.
- **`docs/adr/`**: read ADRs that touch the area you're about to work in.

Current state: `GLOSSARY.md` and `docs/adr/0001`–`0003` exist. The canonical terms are **slot**, **slot binding**, **snapshot**, **freshness**, **tooltip**, **poll context**, **presentation core**, **plugin shell**. The ADRs cover the host-reads-snapshots rule, the eight-fixed-slots model, and the GPL-fork shipping boundary. The plugin fork itself carries no copy: upstream's `.gitignore` excludes agent docs, so the vocabulary lives here and is restated on the tracker spec issue.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

Single-context repo (this repo):

```
/
├── GLOSSARY.md          ← created when the first term is written
├── docs/adr/            ← created when the first decision is recorded
│   ├── 0001-....md
│   └── 0002-....md
├── docs/agents/         ← skill configuration (issue tracker, labels, this file)
└── ...
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
