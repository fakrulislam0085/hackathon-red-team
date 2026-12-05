---
name: new-hackathon
description: "Sets up a folder for a new hackathon so the red team can work: docs/hackathon-brief.md (rules, judging criteria with weights, yes/no checks, deliverables, deadlines, criteria → proof map), docs/STRATEGY.md (timeline, who does what, feature-freeze and submit times), docs/ideas.md, builds/<member>/ and drafts/, a .gitignore, and git init. Use when the user says 'new hackathon', 'set up the hackathon', 'we have a hackathon on <date>', or pastes a hackathon's rules or brief."
---

# New hackathon setup

The templates are in `templates/` next to this file. Copy them; don't retype them.

## 1 · Ask (one message, only what's missing)
- Name, date, place, and the track if known.
- Who is on the team.
- The event page link, or the rules and brief if already out. If not out yet, set up with `[FILL at kick-off]` and continue.

Never guess a date, a time, a criterion or a weight: unknown = `[FILL]`.

## 2 · Make the folder
In the current folder (or where the user says), create `<YYYY-MM-DD> <Hackathon name>/`:
```
<YYYY-MM-DD> <Hackathon name>/
├── docs/
│   ├── hackathon-brief.md   ← templates/hackathon-brief.md, filled with what is known
│   ├── STRATEGY.md          ← templates/STRATEGY.md
│   └── ideas.md             ← templates/ideas.md ("## Idea 1 · <name>" per option, written at kick-off)
├── builds/<member>/          ← one empty folder per member (lowercase first name), for solo builds
├── drafts/                   ← case-study drafts, <member>.md
└── .gitignore                ← templates/gitignore
```
Then `git init` there. Do not create a remote repo, a shared folder or anything public without the user's yes.

## 3 · Fill the brief the right way
- Paste the rules, the **judging criteria word for word with their weights**, the yes/no checks and the deliverables. The red team scores against exactly what is written there.
- Fill the **criteria → proof map**: every criterion gets a slide or a demo moment that proves it.
- Put the questions for the organisers at the bottom (team size, IP rules, hardware, what is due when).

## 4 · Hand back
The folder tree, what is still `[FILL]`, and the next step: "At kick-off: paste the rules, criteria and brief into docs/hackathon-brief.md, write the ideas in docs/ideas.md, then say 'run the red team in ideas mode'."
