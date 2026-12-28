# Workspace Architect

A Claude skill that sets up, cleans up, and checks folders so Claude can find things.

If you've ever watched Claude read 40 files to answer one question, or save its work to
some random folder you can never find again, the folder is the problem. This skill fixes
the folder.

It's written for people who are new to AI: small business owners, people using Claude for
part of a day job, anyone who has never set up a project folder before. It asks about your
work in normal language and does the folder design for you.

## What it does

- **Set up.** Starting from nothing? It asks how you do your work, shows you the plan, and
  builds the folder once you say yes.
- **Organize.** Already have a messy folder? It works out what everything is, asks you about
  anything it can't tell (like which of three price lists is current), and shows you every
  move before making it. It makes a backup first and never deletes your files.
- **Audit.** Used it for a while? It compares the folder with its map and offers a fix for
  whatever has drifted.

## How it works

You end up with **three layers**, so Claude only loads what the current job needs:

1. **The Map.** A `CLAUDE.md` file at the top of the folder that says "for this kind of
   request, go here, read this, skip that." Claude Code reads it automatically.
2. **The Rooms.** A short `context.md` in each work folder: what to read, what to do, where
   to save, and what you check before it goes out.
3. **The Work.** Your actual files, named so they can be found from the name alone. Things
   that stay the same (prices, policies, your writing style) are kept apart from things that
   are new each time.

It's all plain text you can open and edit. Example, for a landscaping business:

```
greenside/
├── CLAUDE.md              the map
├── reference/             prices, how we talk to customers
└── clients/
    ├── context.md         how a quote gets written
    ├── _template/         copy this for each new client
    ├── henderson/
    └── okafor/
```

## Install

### Claude Code

One command puts the skill in your Claude Code skills folder:

```bash
git clone https://github.com/joebenscoter86/workspace-architect ~/.claude/skills/workspace-architect
```

Only want it in one project? Clone into `.claude/skills/workspace-architect` inside that
project instead.

Then start a new Claude Code session.

### Claude desktop or web app

1. On this page, click **Code**, then **Download ZIP**, and unzip it.
2. Rename the folder from `workspace-architect-main` to `workspace-architect`. The upload
   fails if the folder name doesn't match the skill name.
3. Zip the renamed folder.
4. In Claude, turn on code execution in Settings, then go to **Customize > Skills**, click
   **+**, and upload the zip. If your sidebar shows **Plugins** and not Customize, start
   there. Menus move around, so [Claude's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
   has the current steps.

The skill works on real folders, so use it somewhere Claude can reach yours, such as Claude
Code or Cowork. In Cowork, start with "read CLAUDE.md first" so it picks up the map.

## Use it

Say what you want in your own words. You don't need to name the skill.

- `help me set up a folder for my cleaning business`
- `my client folder is a mess, can you organize it?`
- `I write the same report every Monday, set me up for that`
- `audit my folder`

Two things to know:

- Keep passwords, card numbers, and ID numbers out of the folder.
- Using it for a job? Check what your employer allows you to put into AI tools.

## What's in here

```
workspace-architect/
├── SKILL.md                              the instructions Claude follows
└── references/
    ├── starter-layouts.md                example folders for common kinds of work
    ├── file-templates.md                 starting points for each file it creates
    ├── routing-table-template.md         how to build the "where to go" table
    └── naming-conventions.md             default file-naming rules
```

## Who made this

Built by **Joe B** ([@joe_benscoter](https://x.com/joe_benscoter)), a payments
operator who builds real tools with AI, zero hype. This is the installable version
of the workspace system from the "folders, not a second brain" reel. If you want
the no-code, paste-into-any-AI version instead, that's the beginner guide.

Several ideas here (keeping reference apart from work, ending every step with a check,
testing the folder on a Claude that has never seen it, and the careful way of reorganizing
existing files) are adapted from [icm-architect](https://github.com/RinDig/icm-architect)
by Jake Van Clief, also MIT licensed. If you outgrow this and want numbered pipelines or a
map of a codebase, go there next.

MIT licensed. Fork it, tweak it, make it yours. The whole point is that you own
your system.
