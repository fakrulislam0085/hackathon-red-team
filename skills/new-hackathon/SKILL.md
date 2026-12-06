---
name: new-hackathon
description: "Sets up a new hackathon before it starts: the folder with docs/hackathon-brief.md (rules, judging criteria with weights, yes/no checks, deliverables, deadlines, a section for changes announced on the day), docs/STRATEGY.md (long or short format, timeline, who does what, freeze and submit times), docs/research.md (past winners and what they built, the judges: background, technical or business, the pitch they want), docs/ideas.md, builds/ and drafts/, a .gitignore, and git init. Use when the user says 'new hackathon', 'set up the hackathon', 'we have a hackathon on <date>', or pastes a hackathon's page, rules or brief."
---

# New hackathon setup

The templates are in `templates/` next to this file. Copy them; don't retype them.

## 1 · Ask (one message, only what's missing)
- Name, date, place, the track if known, and **how many hours** the building part lasts.
- Who is on the team.
- The event page link, or the rules and brief if already out. If not out yet, set up with `[FILL at kick-off]` and continue.

Never guess a date, a time, a criterion or a weight: unknown = `[FILL]`.

## 2 · Pick the format
- **Long** (about 8 hours of building or more): everyone builds their own version, then the red team's **compare** mode picks the base and the best parts to merge. More ideas get tried.
- **Short** (under about 8 hours): there is no time for parallel versions. Build **one** version together, each person owns a part (back end, front end + demo, pitch). Skip compare mode, and use quick runs.

Say which one you picked and why, in one line. The team can override it. Keep only that format's timeline in STRATEGY.md.

## 3 · Make the folder
In the current folder (or where the user says), create `<YYYY-MM-DD> <Hackathon name>/`:
```
<YYYY-MM-DD> <Hackathon name>/
├── docs/
│   ├── hackathon-brief.md   ← templates/hackathon-brief.md, filled with what is known
│   ├── STRATEGY.md          ← templates/STRATEGY.md, with the chosen format's timeline
│   ├── research.md          ← templates/research.md, filled in step 4
│   └── ideas.md             ← templates/ideas.md, written at kick-off
├── builds/<member>/          ← long format only: one empty folder per member (lowercase first name)
├── drafts/                   ← case-study challenges: <member>.md
└── .gitignore                ← templates/gitignore (keeps docs/research.md private)
```
Then `git init` there. Do not create a remote repo, a shared folder or anything public without the user's yes.

## 4 · Research before you build
Fill `docs/research.md` with web research, before any idea is picked. If you can, run it as a background agent so the main session stays free. Every fact needs a link; never invent a name, a result or a prize.
1. **Past winners:** past editions of this event, and other events by the same organisers and sponsors. Who won, and **what they built**.
2. **The judges:** who they are, their background, the tech they really understand, and whether they are **technical or business** people. That decides how deep the demo goes and how much business goes in the pitch. If they are not announced, research the organisers' and sponsors' likely people, and add "Who are the judges?" to the organiser questions.
3. **Sponsors:** what they sell, their tech, what they would love to see used.
4. **What it means for us:** the topic, what to build, how, the tech, who does which part, and the pitch this jury wants to hear. Write it into `docs/STRATEGY.md` as proposals for the team to decide.

## 5 · Fill the brief the right way
- Paste the rules, the **judging criteria word for word with their weights**, the yes/no checks and the deliverables. The red team scores against exactly what is written there.
- Where the organisers set no format, length, file count or naming rule, write "no rule". The red team will not invent one.
- Fill the **criteria → proof map**: every criterion gets a slide or a demo moment that proves it.
- Put the questions for the organisers at the bottom (team size, IP rules, hardware, what is due when, who judges).

## 6 · Hand back
The folder tree, the format picked, the research findings (past winners, judges: technical or business, what that means for the pitch), what is still `[FILL]`, and the next steps:
- "At kick-off: paste the rules, criteria and brief into docs/hackathon-brief.md, write the ideas in docs/ideas.md, then say 'run the red team in ideas mode'."
- "If the organisers change anything on the day (deadline, deliverables), write it at the top of the brief under 'Changes announced during the event'. The red team follows it."
