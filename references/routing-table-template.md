# Routing Table Template

The routing table is the most important piece of the CLAUDE.md. It tells the AI:
for this task, read these files, skip those files, and use these skills.

## Basic Format

```markdown
## Routing

| Task | Go to | Read | Skip | Skills |
|------|-------|------|------|--------|
| Write a blog post | writing-room/ | context.md, voice.md | production/, community/ | humanizer |
| Build a demo | production/ | context.md, tech-standards.md | writing-room/ | — |
| Plan an event | community/ | context.md, events/ | production/, writing-room/ | — |
| Update newsletter | community/ | context.md, newsletters/ | production/ | — |
```

## How to Read This Table

- **Task**: What the user asks to do (natural language, not commands)
- **Go to**: Which workspace to enter
- **Read**: Which files/folders to load into context for this task
- **Skip**: Which workspaces/folders to ignore (saves tokens)
- **Skills**: Which skills to invoke, if any. "—" means none needed.

## Extended Format (with pipeline stages)

For workspaces that have multi-stage pipelines, you can add stage-specific routing
inside the workspace's context.md:

```markdown
## Pipeline Routing

| Stage | Read | Skills |
|-------|------|--------|
| Brief | voice.md, audience.md | — |
| Spec | design-system.md, components.md | — |
| Build | tech-standards.md | front-end-design |
| Review | quality-checklist.md | code-review |
```

## Tips

- Keep task descriptions in natural language — the AI matches on intent, not keywords
- The "Skip" column is just as important as "Read" — it prevents the AI from wandering
- You don't need a row for every possible task, just the common ones. The AI can
  figure out edge cases from the patterns you establish
- Update this table when you add new workspaces or skills — it's the source of truth

## Skill Mapping Within the Table

When wiring skills into a workspace, place them at the stage where they're most useful:

```markdown
## Writing Room — Skill Integration

| Stage | What happens | Skills |
|-------|-------------|--------|
| Understand the topic | Research, gather sources | — |
| Find the angle | Brainstorm, pick a hook | — |
| Write the draft | First pass, get it down | — |
| Edit and polish | Tighten, fix tone, humanize | humanizer, doc-coauthor |
| Publish | Final formatting, move to output | — |
```

This way the AI only invokes skills when they're actually needed in the workflow,
rather than loading everything upfront.
