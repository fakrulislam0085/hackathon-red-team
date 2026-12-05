---
name: red-team
description: "How and when to run the hackathon red team: the workflow hackathon-red-team:red-team in 4 modes (ideas, compare, build, final) with the jury-scorer, devils-advocate, failure-hunter and submission-guard agents, what each mode needs in the folder, how to run it without workflows, and how to read the result. Use when the user says 'red team', 'attack our idea/build', 'which build is best', 'compare the builds', 'are we ready to submit', 'score us like the jury'."
---

# Hackathon red team

The red team attacks the team's ideas, builds and submission **the way the jury and rival teams will**, before they do. It is read-only: it never edits, commits or pushes. A person decides which fixes to make.

## Before running it
The hackathon folder needs `docs/hackathon-brief.md` with the rules, the judging criteria **word for word with weights**, and any yes/no checks the jury ticks. The agents score against exactly what is there. If it's missing, set the folder up first with the `new-hackathon` skill (templates in `../new-hackathon/templates/`). `docs/STRATEGY.md` (freeze and submit times) makes the verdicts sharper.

## The 4 modes
| When | Needs | Say | Gives |
|---|---|---|---|
| After kick-off | `docs/ideas.md` (or pass the ideas) | "run the red team in **ideas** mode" | Ranked ideas /100, one pick, criteria → proof map, hardest questions |
| Solo builds done | `builds/<name>/` per member (or `drafts/<name>.md`) | "run the red team in **compare** mode" | Matrix, the base build, a graft list (with credits), fixes before the freeze |
| Before the feature freeze | the merged build | "run the red team in **build** mode" | Score now and after fixes, demo killers, fix list by points per minute |
| ~45 min before the deadline | everything pushed and uploaded | "run the red team in **final** mode" | Pass/fail checklist + last jury score + top fixes |

## Run it
**With workflows (recommended):** run the workflow `hackathon-red-team:red-team` with args `{ mode, root?, ideas?, builds?, files?, note?, agentDir? }`.
- `root`: the hackathon folder (the one with `docs/hackathon-brief.md`). Default: the current folder, or its newest subfolder that has a brief.
- `note`: anything the agents should know ("the judges are investors", "the deadline moved to 17:00").
- `agentDir`: a folder with your own copies of the agent `.md` files, to run customised agents without republishing the plugin.

A re-check of one thing only: call the single agent (`hackathon-red-team:submission-guard`, `hackathon-red-team:jury-scorer`, ...), not the whole workflow.

**Cost:** one run = 4–12 agents. Run it when the team asks, at these four moments, not on every change.

**Without workflows:** do the same by hand.
1. Start the attackers for each target **in parallel** as subagents: `jury-scorer` + `devils-advocate` in ideas mode; add `failure-hunter` in compare and build mode; `submission-guard` + `jury-scorer` in final mode. Give each one the hackathon folder and the target (the idea text, or the build path).
2. Referee each target yourself: drop attacks that are wrong, already covered or impossible for a hackathon (real customers, production scale); merge duplicates; keep real holes with severity, criterion, points at stake, a one-line fix and minutes.
3. Write the verdict for the mode: the ranking and the pick (ideas), the matrix, base build and graft list (compare), or the fix list by points per minute (build).

## Reading the result
- Fix **demo killers** first, then the most points per minute.
- A check marked "unclear" or "prompt only" is a hole: rivals can break a rule that lives only in the prompt.
- Save the verdict to `docs/red-team-<mode>-<HHMM>.md` in the hackathon folder, so the team can compare runs.
- Run final mode early enough to fix what it finds. In our own use it caught a fact from the wrong source and a commit that was never pushed, with an hour to spare.
