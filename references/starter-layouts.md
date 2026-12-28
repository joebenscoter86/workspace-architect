# Starter Layouts

Two shapes cover most work. Pick by asking what repeats.

| What repeats | Shape | Sounds like |
|---|---|---|
| The steps | Assembly line | "Every Monday I pull the numbers and write it up" |
| The kind of thing you keep a file on | Filing cabinet | "Each client has their own quotes and notes" |

Many small businesses need one of each. If neither fits because the user only wants Claude
to know things (a handbook, product details), a map plus a `reference/` folder is enough.

These are examples to adapt. Use the user's own words for folder names, and drop anything
they didn't mention.

## Assembly line

Same steps each time, new result each time. Each run gets its own folder, and the numbered
files inside show how far along it is.

Example: an operations employee who writes a weekly status report.

```
weekly-report/
├── CLAUDE.md                  the map
├── reference/
│   ├── report-format.md       sections, length, what the boss cares about
│   └── good-example.md        a past report that landed well
└── reports/
    ├── context.md             how a report gets made
    ├── 2026-03-02/
    │   ├── 1-notes.md
    │   ├── 2-draft.md
    │   └── 3-final.md
    └── 2026-03-09/
        └── 1-notes.md         this week, just started
```

What makes it work:

- **The numbers show the order and the status.** A folder with only `1-notes.md` in it is
  waiting for a draft. Nobody has to keep a tracker.
- **There is a stop between files.** The user looks at the notes before the draft gets
  written, and at the draft before it becomes final. Fixing the notes takes a minute. Fixing
  a finished report built on wrong notes takes the morning.
- **Break the steps where the user already pauses.** If they never stop between two steps,
  make them one.
- **Two or three files per run is normal.** If you are planning seven, ask which ones they
  would open.

When each step produces a lot of files, or different people own different steps, use a folder
per step instead (`1-brief/`, `2-build/`, `3-output/`).

## Filing cabinet

One folder per client, job, property, or patient. Nothing "finishes." Things get added and
looked up later. Every folder has the same insides, which is what makes them searchable.

Example: a landscaping business.

```
greenside/
├── CLAUDE.md                  the map
├── reference/
│   ├── prices.md
│   └── how-we-talk.md         friendly, short, never salesy
└── clients/
    ├── context.md             how to add a client, how to write a quote
    ├── _template/
    │   └── client.md          copy this to start a new client
    ├── henderson/
    │   ├── client.md
    │   ├── quote-2026-03-03.md
    │   └── photos/
    └── okafor/
        ├── client.md
        └── quote-2026-04-11.md
```

What makes it work:

- **A new client is a copy of `_template/`.** That keeps every folder the same shape.
- **`client.md` starts with a status line**, such as `Status: quoted`. Agree on a short list
  of statuses with the user (for example: new, quoted, active, done). Then "who's waiting on
  a quote?" is answered by reading the first line of each file.
- **Status lives only there.** A separate list of open jobs goes out of date the first busy
  week.

## One of each

```
bright-books/                  a bookkeeper who also writes a newsletter
├── CLAUDE.md
├── reference/                 shared by both rooms
├── clients/                   filing cabinet
│   ├── context.md
│   └── _template/
└── newsletter/                assembly line
    ├── context.md
    └── 2026-03/
```

One map covers both. Shared reference sits at the top so there is one copy of it.

## Common starting points

| Who | Start with | Reference to ask for |
|---|---|---|
| Trades, cleaning, landscaping | `clients/` | prices, quote wording, service area |
| Employee with a recurring report | `reports/` | the format, one report that went over well |
| Freelancer or consultant | `clients/` and `admin/` | rates, contract terms, a proposal that won |
| Online or local shop | `products/` and `customer-replies/` | return policy, shipping times, tone |
| Creator or marketer | `posts/` | voice, audience, three posts they are proud of |
| Real estate or property | `properties/` | listing format, disclosure rules, vendors |

## Signs it's too much

- A folder exists because it might be useful one day.
- The user can't say what goes in a folder without checking.
- There are more rooms than kinds of work they described.
- The setup took longer than the job it helps with.
