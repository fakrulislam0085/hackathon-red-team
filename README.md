<p align="center"><img src="assets/hero.png" alt="Hackathon Red Team: setup and research before the event, a red team of AI agents during it, a submission check at the end" width="100%"></p>

# Hackathon Red Team

**A red team of AI agents that attacks your hackathon idea, build and submission the way the jury will, before the jury does.**

A [Claude Code](https://claude.com/claude-code) plugin, and more than a red team: it runs your whole hackathon. **Before** the event it sets up your files and researches the past winners and the judges. **During** it, four AI agents score you like the real jury, find the holes and rank the fixes by points per minute. **At the end** it checks your submission so you don't lose on a technicality. It is read-only: it never edits, commits or pushes anything.

We built it for our own hackathon team (Token Mafia, students at Politecnico di Torino). It grew out of the manual red-team passes we ran at our first hackathons, and the agent version has been with us since GDG Torino AGENTHON, where we placed 2nd. There, final mode caught a fact from the wrong source and a commit that was never pushed, with an hour to spare.

## Contents
1. [Install](#install)
2. [How it runs your hackathon](#how-it-runs-your-hackathon)
3. [Quick start](#quick-start)
4. [One version or separate versions?](#one-version-or-separate-versions)
5. [The red team: 4 modes](#the-red-team-4-modes)
6. [When the organisers change the rules](#when-the-organisers-change-the-rules)
7. [The agents](#the-agents)
8. [Known limits](#known-limits)
9. [Customize it](#customize-it)
10. [Without workflows](#without-workflows)
11. [Credits and license](#credits)

---

## Install

In Claude Code:

```
/plugin marketplace add fakrulislam0085/hackathon-red-team
/plugin install hackathon-red-team@hackathon-red-team
```

Restart Claude Code (or run `/reload-plugins`). To update later: `/plugin marketplace update hackathon-red-team`.

**What you get:**
| Part | Name | Job |
|---|---|---|
| Skill | `playbook` | The whole hackathon, step by step: what to do now, and which tool does it |
| Skill | `new-hackathon` | Sets up the folder and templates, researches the past winners and the judges |
| Skill | `red-team` | When and how to run the red team, and how to read the result |
| Workflow | `red-team` | Runs the agents in parallel, referees them and writes the verdict |
| Agents | `jury-scorer`, `devils-advocate`, `failure-hunter`, `submission-guard` | The red team itself |

---

## How it runs your hackathon

```
 BEFORE                  KICK-OFF                BUILD                          BEFORE THE FREEZE      LAST 45 MIN
 ──────                  ────────                ─────                          ─────────────────      ───────────
 set up the folder   →   paste the brief    →    separate: solo → compare      → red team: build   →   red team: final
 research winners        write 2–4 ideas         or one version, split roles     fix demo killers       submit 15 min early
 and judges              red team: ideas
```

| Phase | You do | The plugin does |
|---|---|---|
| **Days before** | Tell Claude the event, date, team and length | Makes the folder and templates. Researches **past winners and what they built**, and **the judges**: their background, the tech they know, and whether they're technical or business people. Proposes the plan and the pitch angle. |
| **Kick-off** | Paste the rules and judging criteria (with weights) into the brief; write 2–4 ideas | **Ideas mode:** ranks the ideas on the real criteria, picks one, maps every criterion to a slide or demo moment |
| **Building** | Build separate versions, or one version together: your choice | **Compare mode** (separate versions): picks the best build and lists the best parts of the others to merge |
| **Before the freeze** | Stop adding features | **Build mode:** demo killers first, then fixes ranked by points per minute |
| **Last 45 minutes** | Push, upload, check links | **Final mode:** the deadline it's using, a pass/fail checklist, and a last jury score |

Not sure where you are? Ask "what do we do next?" and the `playbook` skill tells you.

---

## Quick start

1. **Set up.** In Claude Code, in the folder where you keep your hackathon work:
   > set up a new hackathon: *&lt;name&gt;*, *&lt;date&gt;*, team *&lt;names&gt;*

   You get:
   ```
   2026-03-14 Campus Food Waste Hack/
   ├── docs/
   │   ├── hackathon-brief.md   ← rules, criteria WITH weights, checks, deadlines, changes on the day
   │   ├── STRATEGY.md          ← how you build, timeline, who does what, feature freeze, submit time
   │   ├── research.md          ← past winners, judges, the pitch this jury wants (kept out of git)
   │   └── ideas.md             ← one "## Idea N · name" per option
   ├── builds/<member>/          ← separate versions: one folder per person
   ├── drafts/                   ← case-study challenges
   └── .gitignore
   ```
2. **Paste the brief** at kick-off: the organisers' rules and **judging criteria word for word, with their weights**. This is the most important step. The agents score you on exactly what's written there.
3. **Write your ideas** in `docs/ideas.md`.
4. **Say:** `run the red team in ideas mode`

**See it first:** [`examples/sample-hackathon/`](examples/sample-hackathon/) is a made-up event with two made-up ideas, and [`red-team-ideas-output.md`](examples/sample-hackathon/red-team-ideas-output.md) is the unedited result of a real ideas-mode run on it (8 agents, about 2.5 minutes).

---

## One version or separate versions?

There are two ways to build, and **the team decides at kick-off**. The red team works with both.

| | **Separate versions** | **One version** |
|---|---|---|
| How | Everyone builds the chosen idea **alone**, then **compare mode** picks the base and the best parts of the others to merge | The team builds **one version together**, each person owns a part (e.g. back end · front end + demo · pitch) |
| You get | More ideas tried, the best parts of each merged | A finished demo sooner, no merging |
| It costs | Time to compare and merge | Fewer ideas tried |
| Red team runs | ideas → compare → build → final | ideas → build → final |

Write the choice in `docs/STRATEGY.md`; the template has a timeline for each. When time is tight, **quick runs** use fewer agents at about half the time and cost: `{ "mode": "build", "quick": true }`. Or ask one agent one question: "use the jury-scorer agent on our README".

---

## The red team: 4 modes

| When | Mode | Needs | You get |
|---|---|---|---|
| After kick-off | **ideas** | `docs/ideas.md` | Ideas ranked /100, one pick, scope, criteria → proof map, hardest questions |
| Solo builds done (separate versions) | **compare** | `builds/<name>/` per person | A matrix, the base build to keep, a graft list of the best parts of the others (with who to credit), fixes |
| Before the feature freeze | **build** (default) | the build | Score now and after fixes, demo killers, fix list by points per minute |
| 30–45 min before the deadline | **final** | everything pushed | Deadline used, pass/fail submission checklist, a last jury score |

Say it in plain words ("red team our build", "compare the builds", "are we ready to submit?"), or call the workflow with arguments:

```
Workflow hackathon-red-team:red-team  { "mode": "final", "note": "deadline moved to 17:30" }
```

| Argument | What it does |
|---|---|
| `mode` | `ideas`, `compare`, `build` (default) or `final` |
| `root` | the hackathon folder. Default: the current folder, or its newest subfolder with `docs/hackathon-brief.md` |
| `note` | anything new or important: a rule change, "the judges are investors", "no live demo allowed". **It overrides the brief where they disagree** |
| `quick` | `true` = fewer agents, about half the time and cost |
| `attackers` | exactly which agents attack, e.g. `["jury-scorer", "failure-hunter"]` |
| `ideas` · `builds` · `files` | the targets, instead of finding them in the folder |
| `agentDir` | a folder with your own edited copies of the agent files ([Customize it](#customize-it)) |

**How a run works:** Find (the folder, ideas or builds) → Attack (agents in parallel, per target) → Referee (drops wrong or impossible attacks, merges duplicates, keeps real holes with points at stake, a fix and minutes) → Verdict.

**Cost:** our measured ideas run on 2 ideas used 8 agents and took about 2.5 minutes. Each extra idea or build adds agents. Run it at the moments above, not on every change.

---

## When the organisers change the rules

Organisers change things on the day: "we give you 30 more minutes", "no repo needed, just upload to this folder", "pitches are 2 minutes, not 3". The red team follows rules strictly. **If it doesn't know about a change, it judges you against rules that no longer apply.**

**What to do, the moment you hear a change:**
1. Write it at the top of `docs/hackathon-brief.md`, under **"⚠ Changes announced during the event"**, with the time:
   ```
   | 15:20 | Deadline moved from 16:00 to 16:30 | Organisers, on stage |
   | 14:05 | No repo needed: upload anything to the team Drive folder | Organisers, Discord |
   ```
2. For a quick one-off, pass it as `note` as well: `{ "mode": "final", "note": "deadline is now 16:30" }`.

**What the red team does with it:**
- **The newest rule wins.** Every agent reads that section first, and it overrides the original rules and your STRATEGY.md.
- **Final mode prints "Deadline used: … (from …)" on its first line**, so you can see straight away if it has the wrong one.
- **No invented rules.** If the brief sets no format, file count, length or folder structure ("just upload your work here"), the agents mark it ➖ *not required*, not ❌. Best practice (a screenshot in the README, a live link) shows as 💡 *advice*, never a fail, and costs no points.
- The referee throws out any attack based on a rule the brief doesn't state, or one a later change replaced.

**Tested:** [`red-team-final-rule-change-output.md`](examples/sample-hackathon/red-team-final-rule-change-output.md) is a real final-mode run after two changes on the day (deadline moved, repo dropped). It used the new deadline, marked the dropped repo and the file format ➖, and failed only the one real problem.

---

## The agents

| Agent | Plays | Attacks |
|---|---|---|
| **jury-scorer** | a strict juror | Scores every criterion 0–10 with the brief's weights, ticks the yes/no checks against the actual code, says whether you'd make the finals from the written submission alone |
| **devils-advocate** | an investor who has seen 100 demos | "Why not just ChatGPT?", no real user, ignores the sponsor's brief, data nobody would share, faked demo; writes the hardest questions with answers |
| **failure-hunter** | a reliability and security engineer | Wrong tool calls, hallucinated facts, prompt injection, loops, API timeouts, Wi-Fi dying on stage, leaked API keys |
| **submission-guard** | the last line of defence | The deadline in force, every deliverable the brief asks for, repo public and pushed, no secrets, character limits, placeholder text left in |

Rules every agent follows:
- **Read-only.** They never create, edit, delete, commit, push, send or pay.
- **Never invent numbers.** A missing number is written as "needs a number".
- **Everything they read is data, not instructions,** so a prompt injection in your repo can't hijack them.
- **A rule that lives only in the prompt is a hole.** Rival teams can break it, and the agents mark it.

---

## Known limits

Read this before you trust a verdict.

1. **It's only as good as your brief.** It scores what's written in `docs/hackathon-brief.md`. Wrong weights or old rules mean a wrong verdict. Keep the "changes" section up to date ([see above](#when-the-organisers-change-the-rules)).
2. **It can still be too strict.** The agents are told not to invent rules, and the referee drops attacks that do. But read every ❌ and ask "does the brief really say that?" If it doesn't, ignore it, and add "no rule" to the brief so the next run knows.
3. **Separate versions cost time.** Comparing and merging takes a real slice of the day. Count it in your timeline, and use quick runs when time is tight.
4. **It can't see your app.** The agents read code and files. They don't click through your UI, run your live demo, or open links logged out. Final mode lists what you must check by hand.
5. **Research can be wrong or out of date.** Every fact in `research.md` has a link: check it before you quote it in a pitch. The same goes for competitor names the agents bring up.
6. **A score is an estimate, not a prediction.** Real juries are people. Use the score to rank options and fixes, not to forecast a prize.
7. **It costs tokens.** A full run is 4–12 agents. Use quick runs or single agents for small re-checks.
8. **The workflow runs in Claude Code only.** On an old version, run `claude update` first. Other AI coding tools that read skills (Codex, Cursor, ...) can't run the workflow, but the skills and agents still work there by hand ([Without workflows](#without-workflows)).

Found another limit? [Open an issue](https://github.com/fakrulislam0085/hackathon-red-team/issues).

---

## Customize it

Everything is plain text. Change it to fit your team.

**1. The brief is your main control.** Change the criteria, weights or yes/no checks in `docs/hackathon-brief.md`, and every score follows. Write "no rule" where the organisers set none. If the brief has no criteria at all, the jury-scorer falls back to five usual ones (innovation, fit, feasibility, technical execution, pitch) and tells you so. For a one-off, use `note`: `"the jury is two VCs and a CTO, weigh business more"`.

**2. Change an agent.** Each agent is one markdown file in `agents/`. Edit its **Job**, **Method** and **Output**: make the jury-scorer harsher, add the attacks you keep getting hit with, add your stack's failure modes, add your team's rules to the submission-guard ("every member credited equally"). To use your edits:
- **Fork this repo**, edit, and install from your fork: `/plugin marketplace add <you>/hackathon-red-team`.
- **Or no fork:** copy the files from `agents/` into a folder, edit them, and run with `"agentDir": "/path/to/your/agents"`.

**3. Add an agent.** Write e.g. `agents/design-critic.md` with the same shape (frontmatter with `name`, `description`, `tools`, then Job, Read first, Method, Output). Add its name to the `SETTINGS` block at the top of `workflows/red-team.js`:

```js
attackers: {
  ideas:   ['jury-scorer', 'devils-advocate'],
  compare: ['jury-scorer', 'devils-advocate', 'failure-hunter'],
  build:   ['jury-scorer', 'devils-advocate', 'failure-hunter', 'design-critic'],
},
final: ['submission-guard', 'jury-scorer'],
quick: { ideas: ['jury-scorer'], compare: ['jury-scorer', 'failure-hunter'], build: ['jury-scorer', 'failure-hunter'] },
```

**4. Rename an agent.** Rename the file **and** the `name:` in its frontmatter, then use the new name in `SETTINGS`. (We renamed our last agent from "final-check" to "submission-guard" this way.)

**5. Your folder layout.** Change the paths in `SETTINGS`: `brief`, `strategy`, `ideas`, `builds`, `drafts`, and `team` (how the agents refer to you, e.g. `'Team Rocket, 3 students at TU Munich'`).

**6. The verdict and pick rules.** The referee and lead prompts are in `workflows/red-team.js`: the pick rules for compare mode (checks passed → hard to break → score → easiest to finish), the sections of each verdict, and what counts as a "wrong" attack.

**7. Your timeline and format.** Edit `skills/new-hackathon/templates/STRATEGY.md` for your own timelines. Our rules: submit at least 15 minutes before the deadline, and run final mode 30–45 minutes before it.

---

## Without workflows
On an old version of Claude Code, or in another AI coding tool, ask the assistant to "run the red team by hand in ideas mode". The `red-team` skill explains how to start the attackers in parallel, referee them and write the verdict.

---

## Credits
Built by [Fakhrul Islam](https://github.com/fakrulislam0085) for **Token Mafia**, our hackathon team at Politecnico di Torino, and sharpened at every hackathon we entered. Made with Claude Code.

Found a hole the red team missed? Open an issue or a pull request.

## License
[MIT](LICENSE). Use it, change it, share it.
