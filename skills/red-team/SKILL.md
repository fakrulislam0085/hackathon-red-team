---
name: red-team
description: "How and when to run the hackathon red team: the workflow hackathon-red-team:red-team in 4 modes (ideas, compare, build, final) with the jury-scorer, devils-advocate, failure-hunter and submission-guard agents, quick runs when time is tight, what to do when the organisers change a rule on the day, how to run it without workflows, and how to read the result. Use when the user says 'red team', 'attack our idea/build', 'which build is best', 'compare the builds', 'are we ready to submit', 'score us like the jury'."
---

# Hackathon red team

The red team attacks the team's ideas, builds and submission **the way the jury and rival teams will**, before they do. It is read-only: it never edits, commits or pushes. A person decides which fixes to make.

## Before running it
- The hackathon folder needs `docs/hackathon-brief.md` with the rules, the judging criteria **word for word with weights**, and any yes/no checks. The agents score against exactly what is there. If it's missing, set the folder up first with the `new-hackathon` skill.
- **Has anything changed since the brief was written?** A later deadline, a new deliverable, "just upload anything"? Check the brief's **"Changes announced during the event"** section is up to date. If the user mentions a change, add it there first (with the time), and also pass it as `note`. Otherwise the agents judge against old rules.

## The 4 modes
| When | Needs | Say | Gives |
|---|---|---|---|
| After kick-off | `docs/ideas.md` (or pass the ideas) | "run the red team in **ideas** mode" | Ranked ideas /100, one pick, criteria → proof map, hardest questions |
| Solo builds done (if the team built separate versions) | `builds/<name>/` per member (or `drafts/<name>.md`) | "run the red team in **compare** mode" | Matrix, the base build, a graft list (with credits), fixes before the freeze |
| Before the feature freeze | the build | "run the red team in **build** mode" | Score now and after fixes, demo killers, fix list by points per minute |
| 30–45 min before the deadline | everything pushed and uploaded | "run the red team in **final** mode" | Deadline used, pass/fail checklist, last jury score |

## Run it
**With workflows (recommended):** run the workflow `hackathon-red-team:red-team` with args:
| Arg | Use |
|---|---|
| `mode` | `ideas`, `compare`, `build` (default), `final` |
| `root` | the hackathon folder. Default: the current folder, or its newest subfolder that has a brief |
| `note` | anything new: "deadline moved to 16:30", "no README needed, upload anything to the folder", "the judges are investors". It overrides the brief where they disagree |
| `quick: true` | fewer agents, about half the time and cost. When time is tight, or for a fast re-check |
| `attackers` | exactly which agents attack, e.g. `["jury-scorer"]` |
| `ideas`, `builds`, `files` | the targets, instead of finding them in the folder |
| `agentDir` | a folder with your own copies of the agent `.md` files |

A re-check of one thing only: call the single agent (`hackathon-red-team:submission-guard`, `hackathon-red-team:jury-scorer`, ...), not the whole workflow.

**Cost:** a full run = 4–12 agents and a few minutes; a quick run about half. Run it when the team asks, at these moments, not on every change.

**Without workflows:** do the same by hand.
1. Start the attackers for each target **in parallel** as subagents: `jury-scorer` + `devils-advocate` in ideas mode; add `failure-hunter` in compare and build mode; `submission-guard` + `jury-scorer` in final mode. Give each one the hackathon folder, the target, and any rule change.
2. Referee each target yourself: drop attacks that are wrong, already covered, impossible for a hackathon (real customers, production scale), or based on a rule the brief doesn't state or a change replaced; merge duplicates; keep real holes with severity, criterion, points at stake, a one-line fix and minutes.
3. Write the verdict for the mode: the ranking and the pick (ideas), the matrix, base build and graft list (compare), or the fix list by points per minute (build).

## Reading the result
- Fix **demo killers** first, then the most points per minute.
- A check marked "unclear" or "prompt only" is a hole: rivals can break a rule that lives only in the prompt.
- In final mode, check the **"Deadline used"** line first. If it's wrong, add the change to the brief and run it again.
- ➖ means "not required by the brief" and 💡 means advice. Neither is a fail.
- Save the verdict to `docs/red-team-<mode>-<HHMM>.md` in the hackathon folder, so the team can compare runs.
