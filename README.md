# Workspace Architect

A Claude Code skill that scaffolds and audits AI-friendly project folders.

If you've ever watched Claude read 40 files to answer one question, burn tokens
wandering your repo, or save output to a random folder you can never find again —
that's a structure problem, not a Claude problem. This skill fixes the structure.

It builds a **three-layer routing system** so Claude only loads what the current
task needs:

1. **The Map** — a `CLAUDE.md` at the project root with a routing table that maps
   *tasks → which files to read, which to skip, which skills to use*. Loads
   automatically every time Claude enters the folder.
2. **The Rooms** — a small `context.md` in each workspace, loaded only when Claude
   works there. Holds that workspace's process and references.
3. **The Workspace** — the actual folders, named so Claude can find anything from
   the filename alone. No database, no search index. Structure + naming = findability.

It runs in two modes:

- **Scaffold** — interviews you about your project, shows you the folder tree and
  routing table *before* creating anything, then generates the whole skeleton.
- **Audit** — walks an existing project, compares the real folders against what
  `CLAUDE.md` claims, and reports drift (missing folders, undocumented folders,
  broken routing, naming violations) with a fix offered for each.

## Install

One command — clones the skill straight into your Claude Code skills folder:

```bash
git clone https://github.com/joebenscoter86/workspace-architect ~/.claude/skills/workspace-architect
```

No `~/.claude/skills/` folder yet? Make it first:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/joebenscoter86/workspace-architect ~/.claude/skills/workspace-architect
```

Prefer it per-project instead of global? Clone into `.claude/skills/` inside the
project root instead of `~/.claude/skills/`.

## Use it

Restart Claude Code (or start a new session), then just say what you want:

- `set up my workspace` — runs Scaffold
- `audit my folder structure` — runs Audit
- `organize this project for Claude` — Claude picks the right mode

It triggers on plain language — you don't need to name the skill.

## What's in here

```
workspace-architect/
├── SKILL.md                              # the scaffold + audit logic
└── references/
    ├── naming-conventions.md             # sensible default file-naming rules
    └── routing-table-template.md         # how to build the routing table
```

## Who made this

Built by **Joe B** ([@joe_benscoter](https://x.com/joe_benscoter)) — a payments
operator who builds real tools with AI, zero hype. This is the power-user version
of the workspace system from the "folders, not a second brain" reel. If you want
the no-code, paste-into-any-AI version instead, that's the beginner guide.

MIT licensed — fork it, tweak it, make it yours. The whole point is that you own
your system.
