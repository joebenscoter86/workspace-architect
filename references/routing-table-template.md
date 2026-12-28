# Routing Table Template

The routing table is the most important piece of the CLAUDE.md. It tells the AI:
for this task, read these files, skip those files, and use these skills.

## Simple Format

Start here for most people. Leave out the Skills column until they have skills to put in it.

```markdown
## Where to go

| When I ask to | Go to | Read first | Skip |
|---|---|---|---|
| Write or fix a quote | clients/ | clients/context.md, reference/prices.md | newsletter/ |
| Add a new client | clients/ | clients/context.md | reference/, newsletter/ |
| See who's waiting on a quote | clients/ | the top line of each client.md | everything else |
| Write this month's newsletter | newsletter/ | newsletter/context.md, reference/how-we-talk.md | clients/ |
```

Write the first column the way the user talks. If they say "write up a bid," the row says
"write up a bid."

## Format With Skills

```markdown
## Routing

| Task | Go to | Read | Skip | Skills |
|------|-------|------|------|--------|
| Write a blog post | writing-room/ | context.md, voice.md | production/, community/ | humanizer |
| Build a demo | production/ | context.md, tech-standards.md | writing-room/ | none |
| Plan an event | community/ | context.md, events/ | production/, writing-room/ | none |
| Update newsletter | community/ | context.md, newsletters/ | production/ | none |
```

## How to Read This Table

- **Task**: What the user asks to do (natural language, not commands)
- **Go to**: Which workspace to enter
- **Read**: Which files/folders to load into context for this task
- **Skip**: Which workspaces/folders to ignore (saves tokens)
- **Skills**: Which skills to invoke, if any

## Extended Format (with pipeline stages)

For workspaces that have multi-stage pipelines, you can add stage-specific routing
inside the workspace's context.md:

```markdown
## Pipeline Routing

| Stage | Read | Skills |
|-------|------|--------|
| Brief | voice.md, audience.md | none |
| Spec | design-system.md, components.md | none |
| Build | tech-standards.md | front-end-design |
| Review | quality-checklist.md | code-review |
```

## Tips

- Keep task descriptions in natural language. The AI matches on intent, so exact keywords don't matter
- The "Skip" column is just as important as "Read". It keeps the AI from wandering
- You don't need a row for every possible task, just the common ones. The AI can
  figure out edge cases from the patterns you establish
- Update this table when you add new workspaces or skills. It's the source of truth
- Point at files that exist. A row that leads nowhere is worse than no row

## Skill Mapping Within the Table

When wiring skills into a workspace, place them at the stage where they're most useful:

```markdown
## Writing Room Skills

| Stage | What happens | Skills |
|-------|-------------|--------|
| Understand the topic | Research, gather sources | none |
| Find the angle | Brainstorm, pick a hook | none |
| Write the draft | First pass, get it down | none |
| Edit and polish | Tighten, fix tone, humanize | humanizer, doc-coauthor |
| Publish | Final formatting, move to output | none |
```

This way the AI only invokes skills when they're actually needed in the workflow,
rather than loading everything upfront.
