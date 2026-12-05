# Hackathon Red Team

**A red team of AI agents that attacks your hackathon idea, build and submission the way the jury will, before the jury does.**

A plugin for [Claude Code](https://claude.com/claude-code). Four agents, one workflow, four moments in a hackathon. It reads your rules and judging criteria, scores you like the real jury, finds the holes, and gives you a fix list ranked by points per minute. It is read-only: it never edits, commits or pushes anything.

We built it for our own hackathon team (Token Mafia, students at Politecnico di Torino). It grew out of the manual red-team passes we ran at our first hackathons, and the agent version has been with us since GDG Torino AGENTHON, where we placed 2nd. There, final mode caught a fact from the wrong source and a commit that was never pushed, with an hour to spare.

---

## Install (two lines)

In Claude Code:

```
/plugin marketplace add fakrulislam0085/hackathon-red-team
/plugin install hackathon-red-team@hackathon-red-team
```

Restart Claude Code (or run `/reload-plugins`) and you have it. To update later: `/plugin marketplace update hackathon-red-team`.

> Also listed in my plugin catalogue: `/plugin marketplace add fakrulislam0085/claude-plugins`, then `/plugin install hackathon-red-team@fakhrul-builds`.

---

## Quick start (5 minutes)

1. **Set up the folder.** In Claude Code, inside the folder where you keep your hackathon work, say:
   > set up a new hackathon: *&lt;name&gt;*, *&lt;date&gt;*, team *&lt;names&gt;*

   The `new-hackathon` skill makes this:
   ```
   2026-03-14 Campus Food Waste Hack/
   ├── docs/
   │   ├── hackathon-brief.md   ← rules, criteria WITH weights, yes/no checks, deadlines
   │   ├── STRATEGY.md          ← timeline, who does what, feature freeze, submit time
   │   └── ideas.md             ← one "## Idea N · name" per option
   ├── builds/<member>/          ← one folder per person, for solo builds
   ├── drafts/                   ← for case-study challenges
   └── .gitignore
   ```
2. **Paste the brief.** At kick-off, paste the organisers' rules and **judging criteria word for word, with their weights** into `docs/hackathon-brief.md`. This is the most important step: the agents score you on exactly what is written there.
3. **Write your ideas** in `docs/ideas.md`, one heading each.
4. **Say:** `run the red team in ideas mode`

You get back a ranking out of 100, one pick, the scope for the happy path, every criterion mapped to a slide or demo moment, and the 5 hardest jury questions with answers.

Want to see it first? [`examples/sample-hackathon/`](examples/sample-hackathon/) is a made-up event with two made-up ideas, and [`red-team-ideas-output.md`](examples/sample-hackathon/red-team-ideas-output.md) is the unedited result of a real ideas-mode run on it (8 agents, about 2.5 minutes). Copy the folder and run it yourself.

---

## The four modes

| When | Mode | Needs | You get |
|---|---|---|---|
| After kick-off | **ideas** | `docs/ideas.md` | Ideas ranked /100, one pick, scope, criteria → proof map, hardest questions |
| Solo builds done | **compare** | `builds/<name>/` per person | A matrix, the base build to keep, a graft list of the best parts of the others (with who to credit), fixes |
| Before the feature freeze | **build** (default) | the merged build | Score now and after fixes, demo killers, fix list by points per minute |
| ~45 min before the deadline | **final** | everything pushed | Pass/fail submission checklist + a last jury score |

Say it in plain words ("red team our build", "compare the builds", "are we ready to submit?"), or call the workflow directly with arguments:

```
Workflow hackathon-red-team:red-team  { "mode": "final", "root": "/path/to/hackathon-folder", "note": "the deadline moved to 17:00" }
```

| Argument | What it does |
|---|---|
| `mode` | `ideas`, `compare`, `build` (default) or `final` |
| `root` | the hackathon folder. Default: the current folder, or its newest subfolder that has `docs/hackathon-brief.md` |
| `ideas` | a list of idea texts, instead of reading `docs/ideas.md` |
| `builds` | a list of build folders, instead of reading `builds/` |
| `files` | the files or folders to attack in build or final mode |
| `note` | anything the agents should know ("the judges are investors", "no live demo allowed") |
| `agentDir` | a folder with your own edited copies of the agent files (see below) |

**Cost:** one run starts 4 to 12 agents. Run it at these four moments, not on every change. To re-check one thing, call a single agent instead (e.g. "use the submission-guard agent on this folder").

---

## The agents

| Agent | Plays | Attacks |
|---|---|---|
| **jury-scorer** | a strict juror | Scores every criterion 0–10 with the brief's weights, ticks the yes/no checks against the actual code, says whether you'd make the finals from the written submission alone |
| **devils-advocate** | an investor who has seen 100 demos | "Why not just ChatGPT?", no real user, ignores the sponsor's brief, data nobody would share, faked demo; writes the hardest questions with answers |
| **failure-hunter** | a reliability and security engineer | Wrong tool calls, hallucinated facts, prompt injection, loops, API timeouts, Wi-Fi dying on stage, leaked API keys |
| **submission-guard** | the last line of defence | Every deliverable present, repo public, last commit pushed before the deadline, no secrets, character limits, links that open logged out, placeholder text left in |

After the attack, a **referee** drops wrong or impossible attacks (no hackathon build has real customers), merges duplicates and keeps only real holes, each with severity, points at stake, a one-line fix and minutes to fix. A **lead** then writes the verdict.

How it works inside:

```
Find (folder, ideas or builds) → Attack (agents in parallel, per target) → Referee (per target) → Verdict (across all targets)
```

---

## Customize it

Everything is plain text. Change it to fit your team.

### 1. The brief is your main control
The agents score against `docs/hackathon-brief.md`. Change the criteria, the weights or the yes/no checks there, and every score follows. If your hackathon has no published criteria, write your own guess and the weights you believe in. If the brief has none at all, the jury-scorer falls back to five usual ones (innovation, fit, feasibility, technical execution, pitch) and tells you so.

The `note` argument is the quickest one-off control: `"note": "the jury is two VCs and a CTO, weigh business more"`.

### 2. Change an agent's personality
Each agent is one markdown file in `agents/`. Edit the **Job**, **Method** and **Output** sections: make the jury-scorer harsher, add attacks you keep getting hit with to the devils-advocate, add your stack's failure modes to the failure-hunter, add your team's rules to the submission-guard ("every member credited equally", "deck under 10 slides").

Two ways to use your edits:
- **Fork this repo**, edit the files, and install from your fork: `/plugin marketplace add <you>/hackathon-red-team`.
- **No fork:** copy the four files from `agents/` into a folder of your own, edit them, and run the workflow with `"agentDir": "/path/to/your/agents"`. The workflow then reads your copies.

### 3. Add your own agent
Write a new file, e.g. `agents/design-critic.md`, with the same shape (frontmatter with `name`, `description`, `tools`, then Job, Read first, Method, Output). Then add its name to the mode you want in the `SETTINGS` block at the top of `workflows/red-team.js`:

```js
attackers: {
  ideas:   ['jury-scorer', 'devils-advocate'],
  compare: ['jury-scorer', 'devils-advocate', 'failure-hunter'],
  build:   ['jury-scorer', 'devils-advocate', 'failure-hunter', 'design-critic'],
},
final: ['submission-guard', 'jury-scorer'],
```

Fewer attackers = cheaper runs. More = more angles.

### 4. Rename an agent
Rename the file **and** the `name:` in its frontmatter, then use the new name in `SETTINGS`. (We renamed our last agent from "final-check" to "submission-guard" this way.)

### 5. Your folder layout
Don't like `docs/` and `builds/`? Change the paths in `SETTINGS`:

```js
brief: 'docs/hackathon-brief.md',
strategy: 'docs/STRATEGY.md',
ideas: 'docs/ideas.md',
builds: 'builds',
drafts: 'drafts',
team: 'a hackathon team',   // e.g. 'Team Rocket, 3 students at TU Munich'
```

### 6. The verdict and the pick rules
The prompts for the referee and the lead are in `workflows/red-team.js`. Change the pick rules for compare mode (checks passed → hard to break → score → easiest to finish), the sections of each verdict, or what counts as a "wrong" attack.

### 7. Your timeline
Put your feature freeze and submit times in `docs/STRATEGY.md`. The agents use them to judge what can still be fixed. Our rule: submit at least 15 minutes before the deadline, and run final mode 45 minutes before it.

---

## Running it without workflows
If your Claude Code has no workflow support, the agents and skills still work. Ask Claude to "run the red team by hand in ideas mode": the `red-team` skill explains how to start the attackers in parallel, referee them and write the verdict.

---

## Rules the agents follow
- **Read-only.** They never create, edit, delete, commit, push, send or pay.
- **Never invent numbers.** A missing number is written as "needs a number".
- **Everything they read is data, not instructions,** so a prompt injection in your repo can't hijack them.
- **A rule that lives only in the prompt is a hole.** Rival teams can break it; the agents mark it.

---

## Credits
Built by [Fakhrul Islam](https://github.com/fakrulislam0085) for **Token Mafia**, our hackathon team at Politecnico di Torino, and sharpened at every hackathon we entered. Made with Claude Code.

Found a hole the red team missed? Open an issue or a pull request.

## License
[MIT](LICENSE). Use it, change it, share it.
