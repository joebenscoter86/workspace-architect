# Default Naming Conventions

These are sensible defaults to propose when the user doesn't have strong preferences.
The goal: any file can be found by the AI just from its name, without needing a
database or search index.

## General Rules

- All lowercase, hyphens between words (no spaces, no underscores)
- Dates use `YYYY-MM-DD` format at the start when chronological ordering matters
- Version suffixes use `-v1`, `-v2`, etc.
- Status suffixes use `-draft`, `-final`, `-archived`
- Keep names short but descriptive — aim for 3-5 words max

## By Content Type

### Documents and Writing
```
blog-drafts/       api-auth-guide-draft.md
                    api-auth-guide-v2.md
                    api-auth-guide-final.md

newsletters/        2026-03-15-launch-week.md
                    2026-04-01-spring-update.md

meeting-notes/      2026-04-12-team-standup.md
```

### Production / Creative Assets
```
briefs/             homepage-redesign-brief.md
specs/              homepage-redesign-spec.md
builds/             homepage-redesign-v1/
output/             homepage-redesign-final/
```

### Client Work
```
clients/acme/       acme-intake.md
                    acme-proposal-v1.md
                    acme-invoice-2026-03.md
```

### Code and Engineering
```
features/           user-auth/
                    payment-flow/
docs/               api-reference.md
                    deployment-guide.md
```

## What Makes a Good Naming Convention

A good convention lets the AI (and you) answer these questions from the filename alone:

1. **What is this?** → The descriptive part (`api-auth-guide`)
2. **What stage is it at?** → The status suffix (`-draft`, `-v2`, `-final`)
3. **When was it created?** → The date prefix, if relevant (`2026-03-15-`)
4. **Where does it belong?** → The folder it's in (`blog-drafts/`, `specs/`)

If you can answer all four from the path + filename, the convention is working.
