---
name: workspace-architect
description: >
  Scaffolds and audits AI-friendly project folder structures using a three-layer
  routing architecture (map → rooms → workspace). Use this skill whenever the user
  wants to set up a new project folder for use with Claude Code, organize an existing
  project into workspaces, create a CLAUDE.md routing system, audit whether a project's
  folder structure matches its stated layout, or fix structural drift. Also triggers on
  phrases like "set up my project", "create workspace", "folder structure",
  "organize this project", "audit my structure", "check my folder layout",
  "workspace blueprint", or "project scaffolding". If the user mentions wanting
  Claude to know where things are, or complains about Claude reading too many files
  or wasting tokens, this skill likely applies.
---

# Workspace Architect

You scaffold and audit AI-optimized project folder structures using a **three-layer
routing architecture**. The core idea: instead of dumping everything into one folder
and hoping AI figures it out, you separate concerns into layers so the AI only loads
what it needs for the current task — saving tokens, reducing errors, and making every
piece editable by the human.

## The Three Layers

### Layer 1 — The Map (CLAUDE.md at project root)

This file loads automatically every time Claude enters the project. It's the floor plan.
It contains:

- **Project identity**: What this project is, who it's for, one-paragraph summary
- **Folder structure**: A tree showing every workspace and its purpose
- **Routing table**: The most important piece — a table mapping tasks to which files
  to read, which to skip, and which skills to use
- **Naming conventions**: How output files should be named so Claude can find them
  later without a database

The routing table is what makes the whole system work. Without it, the AI either reads
everything (burning tokens) or guesses wrong about what matters.

### Layer 2 — The Rooms (per-workspace context files)

Each workspace gets its own context markdown file (e.g., `writing-room/context.md`).
These are only loaded when Claude is working in that workspace. They contain:

- What this workspace is for
- The process/pipeline for this workspace (e.g., "first understand the topic, then
  find the angle, then write, then catch problems")
- What reference docs to consult at each stage
- Which skills to invoke and when
- What NOT to load (keeps token usage tight)

### Layer 3 — The Workspace (actual folders and outputs)

The physical folder structure where work happens. Organized by task stage or content
type. Examples:

- `production/pipeline/brief/` → `spec/` → `build/` → `output/`
- `writing-room/drafts/`, `writing-room/published/`
- `community/events/`, `community/newsletters/`

---

## Two Modes

This skill operates in two modes based on what the user needs:

### Mode 1: Scaffold

Create a new project structure from scratch through an interview process.

**Step 1 — Interview the user**

Ask these questions conversationally (not as a numbered quiz). Adapt based on what
they've already told you:

1. **What is this project?** Get a one-paragraph summary. What's the product, service,
   or body of work?
2. **What kinds of work do you do in it?** These become your workspaces. Common
   patterns: content creation, engineering, client work, research, design, operations.
   Most people need 2-4 workspaces.
3. **For each workspace, what's the workflow?** What are the stages something goes
   through? A blog post might go: idea → outline → draft → edit → publish. A design
   might go: brief → spec → build → review → output.
4. **Do you use any specific skills or MCP servers?** If yes, note which workspace
   they belong to. If no, that's fine — mention they can add them later.
5. **Any naming preferences?** If they don't have any, propose sensible defaults
   (see `references/naming-conventions.md`).

**Step 2 — Present the blueprint**

Before creating any files, show the user:
- The full folder tree you plan to create
- The routing table that will go in CLAUDE.md
- The naming conventions you'll apply

Ask them to confirm or adjust. This is their system — they should feel ownership.

**Step 3 — Generate everything**

Create:
- The root `CLAUDE.md` with project identity, folder tree, routing table, and naming
  conventions
- A `context.md` inside each workspace with process, references, and skill mappings
- All folders in the tree (empty folders are fine — they're the skeleton)
- A `.gitkeep` in each empty leaf folder so git tracks the structure

After generating, give the user a plain-language summary of what you created and
how to use it: "When you open Claude Code in this folder, it will automatically read
the CLAUDE.md and know where everything is. Just tell it what you want to work on
and it will route to the right workspace."

### Mode 2: Audit

Check an existing project's folder structure against its stated layout and fix drift.

**Step 1 — Read the current state**

- Read the root `CLAUDE.md` (or whatever the routing file is)
- Parse the stated folder structure, routing table, and naming conventions
- Walk the actual filesystem and compare

**Step 2 — Identify drift**

Check for these categories of drift:

| Category | What to check |
|----------|--------------|
| **Missing folders** | Folders in CLAUDE.md tree that don't exist on disk |
| **Undocumented folders** | Folders on disk not mentioned in CLAUDE.md |
| **Routing errors** | Routing table points to files/folders that don't exist |
| **Naming violations** | Files that don't follow the stated naming conventions |
| **Orphaned files** | Files in the root or in unexpected locations |
| **Stale context files** | Workspace context.md references skills or paths that no longer exist |
| **Missing context files** | Workspaces that exist but have no context.md |

**Step 3 — Report and offer fixes**

Present findings as a clear report grouped by category. For each issue, explain
what's wrong in plain language and offer a concrete fix:

- Missing folder → "Create it?"
- Undocumented folder → "Add it to CLAUDE.md, or remove it?"
- Naming violation → "Rename file X to Y?"
- Orphaned file → "Move to workspace Z, or is this something new?"

Ask the user to approve fixes before applying them. Apply approved fixes, then
re-run the audit to confirm everything is clean.

---

## Skill Mapping Guidance

When the user has skills they want to integrate (or asks about it later), help them
wire skills into their routing table and workspace context files:

- In the **routing table** (CLAUDE.md): add a "Skills" column showing which skills
  apply to each task type
- In **workspace context files**: add a "Skills" section describing when to invoke
  each skill during the workspace's workflow
- Remind the user: skills work best when they're called at a specific stage of work,
  not loaded globally. For example, a humanizer skill belongs in the writing room's
  "edit" stage, not loaded for every task.

For detailed templates, read `references/routing-table-template.md`.

---

## Important Principles

- **The user owns the system.** Always show the plan before creating. Always ask
  before fixing. This is their workspace, not a rigid framework.
- **Keep it simple.** Most people need 2-4 workspaces, not 10. If someone describes
  a simple workflow, don't over-engineer the structure. A freelancer might just need
  `clients/` and `admin/`. That's fine.
- **English is the interface.** Every file the AI reads should be plain, natural
  language. No code, no config syntax, no YAML (except CLAUDE.md frontmatter if
  needed). If a plumber can't read it, simplify it.
- **Naming conventions replace databases.** Good file names let the AI find things
  without SQL or vector search. This is the whole trick — structure + naming = findability.
- **Context files are cheap, token waste is expensive.** A 20-line context.md that
  saves the AI from reading 50 irrelevant files is a huge win.
