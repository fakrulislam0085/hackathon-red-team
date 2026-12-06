---
name: playbook
description: "The whole hackathon playbook: what to do before the event (setup, research the past winners and the judges), at kick-off, while building (separate versions then compare, or one shared version: the team decides), before the feature freeze and before the deadline, and which red-team mode or skill does each job. Use when the user says 'hackathon', 'we have a hackathon', 'what's our plan', 'what do we do next' during an event, or 'the organisers changed the rules/deadline'."
---

# Hackathon playbook

If a hackathon folder exists, read its `docs/hackathon-brief.md` and `docs/STRATEGY.md` first, then tell the user where they are and what's next.

## Where are we → what to do
| Moment | Do | Tool |
|---|---|---|
| Days before | Make the folder, brief and strategy | skill `new-hackathon` |
| Days before | **Research first:** past winners and what they built, the judges (technical or business?), the pitch this jury wants | skill `new-hackathon`, step 4 → `docs/research.md` |
| Kick-off (first 20–30 min) | Paste rules, criteria (word for word, with weights) and brief into `docs/hackathon-brief.md`; write 2–4 idea options in `docs/ideas.md` | |
| Idea pick | Rank the ideas on the real criteria. The team also decides how to build: separate versions or one version | red team, mode `ideas` |
| Build · **separate versions** | Each person builds the chosen idea ALONE in `builds/<name>/`. No peeking | |
| Solo builds done | Rank them, pick the base, list the best parts of the others to merge | red team, mode `compare` |
| Build · **one version** | One build together, each person owns a part. No compare | |
| Before the feature freeze | Attack the build; fix demo killers first | red team, mode `build` |
| After the freeze | Rebuild every slide that makes a claim (what it does, numbers, demo flow) from the final README | |
| Pitch | Facts sheet where every number has a source → script → deck → timed rehearsal → hard-questions sheet | |
| 30–45 min before the deadline | Checklist + last jury score | red team, mode `final` |
| Deadline − 15 min at the latest | **Submit.** Then open every link in a private window | |

## When the organisers change something
Deadlines move, deliverables change, "just upload anything to this folder". The moment it happens:
1. Write it at the top of `docs/hackathon-brief.md`, under **"Changes announced during the event"**, with the time. Newest first.
2. Update the times in `docs/STRATEGY.md` if the deadline moved.
3. For a run already planned, also pass it as the `note` argument: `{ "mode": "final", "note": "deadline moved to 16:30" }`.

The red team reads that section first and follows it over the original rules. If you skip this, it will judge you against rules that no longer apply.

## Time is tight?
- Remember that separate versions need time to compare and merge: count it in the timeline. Whether that's worth it is the team's call.
- Use **quick runs**: `{ "mode": "build", "quick": true }` runs fewer agents (about half the time and cost).
- Or call one agent for one question: "use the jury-scorer agent on our README".

## Rules that always apply
- Never invent numbers. Label demo data and fictional scenarios. "Not measured yet" beats a guess.
- No secrets in the repo. Keys live only in a git-ignored `.env`.
- Submit at least 15 minutes before the deadline.
- The red team advises; the team decides.
