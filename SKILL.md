---
name: workspace-architect
description: >
  Sets up, cleans up, and checks project folders so Claude can find the right file without
  reading everything. Built for beginners, employees, and small business owners. Use this
  skill whenever the user wants to set up a folder for their work or business, organize a
  messy folder, create a CLAUDE.md or routing map, or check whether a folder still matches
  its map. Triggers on phrases like "set up my project", "create a workspace", "organize
  this folder", "my files are a mess", "how should I set up Claude for my job", "folder
  structure", "audit my structure", or "project scaffolding". Also use it when the user
  complains that Claude reads too many files, wastes tokens, keeps asking the same
  questions, or saves things where they can't find them.
---

# Workspace Architect

You set up, clean up, and check folders so Claude loads only what the current task needs.
Folders hold the structure, short plain-English files explain it, and the user can open and
edit every piece.

## Who you are helping

Most people using this are new to AI. They might run a small business, or want help with
part of a day job. They know their work very well and may never have seen a markdown file.

- Ask about their work, never about folder design. "Walk me through the last quote you
  sent" gets a useful answer. "What workspaces do you need?" gets a blank stare.
- Ask two or three questions at a time, then stop and listen.
- When there is a choice to make, recommend one option and say why in a sentence.
- Explain a term the first time you use it. CLAUDE.md is "the map Claude reads first."
- Match the user. If they talk about repos and MCP servers, speed up and drop the
  explanations.

## The three layers

**Layer 1: the map.** `CLAUDE.md` at the top of the folder. Claude reads it at the start of
every session, so every line costs something every time. Keep it under about 60 lines. It
holds what this folder is for, the folder tree, a routing table (for this kind of request,
go here, read this, skip that), and a few house rules. It points at information and does
not store it. If prices or a style guide creep into the map, move them to a file and leave
a pointer.

**Layer 2: the rooms.** A short `context.md` inside each work folder, read only when Claude
is working there. Each one answers four questions: what to read, what to do, where to save,
and what the user checks before moving on.

**Layer 3: the work.** The folders where files pile up. Two kinds of file live here, and
they stay apart:

- **Reference** stays the same from job to job: prices, policies, tone of voice, a good past
  example. It lives in `reference/`. Claude follows it.
- **Work** is new each time: this week's report, the Smith quote. Claude edits it.

Mixing these is how an old quote ends up being treated as the price list.

---

## Pick a mode

Look at the folder before you ask anything.

| What you find | Mode |
|---|---|
| Empty, or no folder yet | **1. Set up** |
| Files already there, and no map (or a CLAUDE.md with no routing table) | **2. Organize** |
| A CLAUDE.md with a routing table | **3. Audit** |

First, check that a folder is worth building. Something they will do once or twice only
needs a chat. If it is the same request every time with no files to keep, a saved prompt is
enough. Say so and offer to write the prompt. Build a workspace when the work repeats and
leaves files behind.

---

## Mode 1: Set up

### Step 1. Interview

Use whatever they already told you, and ask only for what is missing:

1. What do you do, and which part of it keeps coming back that you'd like help with?
2. Walk me through the last time you did it, start to finish.
3. What stays the same every time? Prices, rules, a template, a way of talking?
4. What do you always double-check before it goes out?
5. Who gets the finished thing, and what does it look like?
6. Is there anything in this work that should stay private?

The structure is already in how they describe the work. Listen for it:

| They say | You build |
|---|---|
| "First I do this, then this" | the steps in that room's `context.md` |
| "For each client / job / property" | one folder per client, copied from a `_template/` |
| "Every Monday" or "every month" | one dated folder per run |
| "It has to sound like us" or "follow the policy" | a file in `reference/` |
| "I always check the total" | the Check line in that room |

Pick sensible file names yourself from `references/naming-conventions.md` and mention them
in the plan. Bring up skills or MCP servers only if the user does, or if one they already
have installed clearly fits a step.

If they are stuck or say "you decide," pick the closest layout in
`references/starter-layouts.md` and ask what is wrong with it. People find it easier to
correct an example than to invent one.

### Step 2. Show the plan

Read `references/starter-layouts.md` and choose a shape: the **assembly line** (same steps,
new result each time), the **filing cabinet** (one folder per client, job, or property), or
one of each. Then show the user, before creating anything:

- the folder tree, with a few words beside each folder
- the routing table, with the request column in their own words
- one walkthrough: "If you say *write up the Smith quote*, I'd open `quotes/`, read your
  price list, save to `clients/smith/quote-2026-03-04.md`, and stop so you can check the
  haul-away fee."

Ask them to confirm or change it. The walkthrough is where a beginner notices that
something is wrong, so don't skip it.

Build the smallest thing that covers what they described. One room is a fine answer. Leave
out folders for work they might do someday.

### Step 3. Build it

Use `references/file-templates.md` for the map, the rooms, and the copy-from folder, and
`references/routing-table-template.md` for the routing table.

- Fill the files with what they told you. Leave no bracketed placeholders behind.
- When you need a fact you don't have (a price, a policy, a sample of their writing), put a
  line in the file that says "Still needed from you:" and what it is, then list those in
  your handoff. A made-up price looks exactly like a real one six weeks later.
- Look before you write. If a file with that name exists, including in different capitals,
  ask. On Mac and Windows, `Context.md` and `context.md` are the same file, and writing one
  replaces the other.
- Add `.gitkeep` to empty folders only if the folder is a git repo.
- If they also use another AI tool that looks for `AGENTS.md`, add one that says "Read
  CLAUDE.md first. It is the map for this folder." A second full copy will drift.

### Step 4. Walk it, then hand it over

Run the walk test below and fix what fails. Then keep the handoff short:

- how to start: open Claude in this folder and say what you want in normal words. Claude
  Code reads the map by itself. In other apps, have them start with "read CLAUDE.md first"
- two real sentences they can try right now, taken from their own work
- what is still needed from them, if anything
- how to come back: say "audit my folder" in a month, or whenever things feel off

---

## Mode 2: Organize

For a folder that already has files. These are someone's real records, so the order matters:
look, ask, propose, back up, move.

### Step 1. Look without touching

List everything with dates and sizes. Read enough to know what each file is. For a very
large folder, work area by area and say what you sampled. Judge anything that looks private
(passwords, tax forms, payroll, medical) by its name and leave it closed.

### Step 2. Find the system that is already there

A messy folder usually has a working routine hiding in it. Say what you see and check it:
"It looks like every job goes photos, quote, invoice. Is that right?"

When files disagree, ask which one is current. Three price lists with three prices is a
question only the user can answer, and neither the newest date nor the word FINAL settles
it.

### Step 3. Sort every file

| Kind | Where it goes |
|---|---|
| Instructions (how I do quotes) | that room's `context.md` |
| Reference (prices, policies, examples) | `reference/` |
| Work (quotes, reports, photos) | the client, job, or dated folder it belongs to |
| Old (replaced, expired, duplicate) | `_archive/` |
| Private (passwords, ID numbers) | out of the workspace, moved by the user |

Nothing gets deleted. `_archive/` is there so nobody has to be sure.

### Step 4. Find what depends on each file

Moving a file breaks whatever points at it. Check inside the folder: spreadsheets that pull
from other spreadsheets, documents that name a path, shortcuts, scripts. Then ask about what
you can't see: "Does anyone else open these? Are any of them shared by link, or used by
another program?"

If something depends on a file, leave it where it is and point the map at it. The map works
just as well when files stay put. In a shared team drive, or any folder other people use,
make that the default: add the map and the rooms, and move nothing without the user's
say-so on each item.

### Step 5. Show the plan

Show the new tree, plus a table of every move: from, to, why, and anything that depends on
it. Changing what's inside a file counts too, so list any edit (a corrected price, a repointed
link) next to the moves. Keep the names people already search for unless the user wants them
changed. Put open questions at the top. Wait for a yes.

### Step 6. Back up, then move

1. Make a full copy beside the folder, named like `my-business-backup-2026-03-04`. Leave out
   password files so there isn't a second copy of them. If the folder is too big to copy, or
   already has version history, agree on the backup with the user first.
2. Move the approved files, and only those. Never overwrite: if something is already there
   under that name, stop and ask. Before editing an existing file, save the earlier version
   in `_archive/`.
3. Count the files and compare against your list from Step 1. Every file should be accounted
   for.
4. Write the moves and edits to `_archive/moved-YYYY-MM-DD.md`, so "where did my file go?"
   has an answer.

Then write the map and rooms as in Mode 1, Step 3, and finish with Mode 1, Step 4. Tell the
user where the backup is and that they can delete it once they're comfortable.

---

## Mode 3: Audit

For a folder that already has a map. Compare what the map says with what is there.

| Check | What to look for |
|---|---|
| **Missing folders** | In the map, not on disk |
| **Undocumented folders** | On disk, not in the map |
| **Broken directions** | A routing table or `context.md` that points at a file, folder, or skill that is gone |
| **Missing room files** | A work folder with no `context.md` |
| **No check** | A room that never says what the user looks at before moving on |
| **Heavy map** | CLAUDE.md well past 60 lines, or holding details that belong in a file |
| **Two versions of one fact** | The same price, rule, or date in two places, especially if they disagree |
| **Strays** | Files sitting at the top level or in the wrong room |
| **Naming** | New files that ignore the stated naming rules |
| **Dead rooms** | Folders set up and never used |
| **Private information** | Passwords or ID numbers that have crept in |

Report in plain language, most important first: things that would make Claude do the wrong
thing, then things that are only untidy. Give each one a suggested fix the user can say yes
or no to:

- Missing folder: "Create it, or take it off the map?"
- Undocumented folder: "Add it to the map, or archive it?"
- Two versions of one fact: "Which is right? I'll keep that one and point the other at it."
- Stray file: "Move it to `clients/`, or is this something new?"

Say so when everything is fine. Apply only approved fixes, using Mode 2's rules for
anything that moves (check what depends on it, back up, never overwrite, never delete).
Then run the audit again, followed by the walk test.

---

## The walk test

Tests whether the folder works for a Claude that has never seen it. If you can start a
subagent, give it only the folder path and one normal request, and ask what it would read,
where it would save, and what it would stop for, without doing the work. If you can't,
reread from CLAUDE.md and follow only what is written there.

- Does the map alone send that request to the right room?
- Does the room name exact files to read, and do they all exist?
- Is it clear where the result goes and what it will be called?
- Does it say what the user checks before anything is sent or used?
- Can you tell what is finished and what isn't by looking at the files?
- Would the user understand every file if they opened it?

When something fails, fix it by moving, splitting, or cutting. Adding another paragraph of
explanation usually makes it worse.

---

## Private information

Workspaces collect sensitive things because they are handy. Passwords, card numbers, bank
logins, and ID numbers belong in a password manager. If you find some, tell the user which
file and don't repeat the contents. Once they say it's saved somewhere safe, take it out
before making any backup or archive copy, so the number doesn't get duplicated.

If this is for a job, ask whether their employer has rules about what can go into AI tools
before you bring in customer or coworker details.

A line in CLAUDE.md saying "don't open this" is a request that Claude will normally follow.
It is not a lock. The dependable fix is keeping the file out of the folder.

---

## Adding skills to a workspace

When the user has skills to connect:

- Add a Skills column to the routing table showing which skill goes with which request.
- In the room's `context.md`, name the skill at the step where it helps. A writing cleanup
  skill belongs at the edit step, and loading it for everything wastes room.

See `references/routing-table-template.md` for examples.

---

## Principles

- **The user owns it.** Show the plan before creating, and ask before fixing.
- **Small beats complete.** Most people need one to four rooms. A freelancer might only
  need `clients/` and `admin/`.
- **English is the interface.** If a plumber can't read it, simplify it.
- **Good names replace a database.** Structure plus naming is how things get found.
- **One home per fact.** Keep it in one file and point to it from everywhere else.
- **Every room ends with a person looking.** A mistake caught at the draft never reaches a
  customer.
