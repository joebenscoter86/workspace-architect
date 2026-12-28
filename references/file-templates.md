# File Templates

Fill these in from the interview. Brackets mark what to replace, and none should be left in
the finished files.

## The map: `CLAUDE.md`

Aim for under 60 lines.

```markdown
# [Business or project name]

[One or two sentences: what this folder is for and who the work goes to.]

## What's in here

[folder tree, one short note per line]

## Where to go

| When I ask to | Go to | Read first | Skip |
|---|---|---|---|
| [write a quote] | [clients/] | [clients/context.md, reference/prices.md] | [newsletter/] |

## House rules

- Name files like this: [quote-2026-03-04.md]
- If a price, date, or policy isn't written down in here, ask me. Don't guess.
- Show me before anything goes to [a customer].
- Never delete. Move old files to `_archive/`.
```

Add a rule only if the user said something that calls for it. Every line here is read in
every session.

## A room: `context.md`

Aim for about 30 lines. This one is filled in to show the level of detail.

```markdown
# Clients

One folder per client. This is where quotes get written.

## Read
- `../reference/prices.md` for every price
- `../reference/how-we-talk.md` before writing anything a customer sees
- `[client name]/client.md` for this client's details

Skip the other clients' folders.

## Do
1. New client? Copy `_template/` and rename it to their last name.
2. Work out hours and materials from my notes and photos. If something is missing, ask me.
3. Write the quote. Under 150 words.
4. Change the status line in `client.md` to `quoted`.

## Save
`[client name]/quote-YYYY-MM-DD.md`

## Check
I read the quote and confirm the haul-away fee is on it. Stop there. I send it myself.
```

Writing a good one:

- **Read** lists exact file names. "Check the reference folder" makes Claude read all of it.
- **Do** is a handful of short steps. If it runs past eight, it is probably two rooms.
- **Check** is one specific thing a person does. "Confirm the haul-away fee is on it" works.
  "Review for quality" gets skipped.
- Rules that apply to several rooms go in `reference/`, and each room points there.

## A copy-from folder: `_template/client.md`

```markdown
Status: new

# [Client name]

- Contact:
- Address:
- What they want:
- Good to know:

## History
- [date]: [what happened]
```

This is the one file where brackets stay, because it gets copied and filled in each time.
Leave out fields the user wouldn't fill in.

## A reference file

One topic per file, named for the topic (`prices.md`, `return-policy.md`). Start with a line
saying when it was last confirmed, so stale facts are easy to spot:

```markdown
# Prices

Last confirmed: 2026-03-04

| Service | Price |
|---|---|
| Weekly mow, up to 1/4 acre | $52 |
```

For tone of voice, paste two or three real things the user wrote and liked. Real samples
teach the tone better than a list of adjectives.

If the facts already live in a spreadsheet the user keeps up to date, point to the
spreadsheet. Copying it into a new file creates two versions.
