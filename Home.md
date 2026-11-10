# unroad

**Learn to build software with AI agents, inside your agent.** unroad turns Claude Code, Codex or any agent that reads Agent Skills into a patient mentor: 11 stages, 57 topics, about 95 hours of guided practice. Each topic is a lesson, a quiz, a hands-on lab in your own repository, a reflection and a review, and the work is checked in code, so done means done.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/how-it-works-dark.svg"><img src="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/how-it-works-light.svg" alt="How unroad works: you talk to your agent with /ur-learn; the agent runs the engine, ur; the engine serves one step; you and the agent do the work; ur done checks the step's gates in code. A pass serves the next step, a fail keeps the same step and gives the reason. Progress is saved in ~/.unroad, in state.json and a hash-chained log.jsonl, and the roadmap app reads the same state." width="100%"></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/topic-anatomy-dark.svg"><img src="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/topic-anatomy-light.svg" alt="The five steps of every topic, in order, each checked in code before the next: lesson (the lesson was shown), quiz (every answer is correct), lab (the lab checks pass on disk), reflection (at least 30 characters in your own words) and review (every checklist item confirmed)." width="100%"></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/curriculum-map-dark.svg"><img src="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/curriculum-map-light.svg" alt="The curriculum: eleven stages in order, 01 Foundations (4 topics); 02 Prompting and context (4 topics); 03 Agent setup (6 topics); 04 Specs before code (6 topics); 05 BMAD Method (5 topics); 06 The build loop (5 topics); 07 Quality (4 topics); 08 Security (3 topics); 09 Harness and delivery (4 topics); 10 Leading the change (8 topics); 11 AI transformation (8 topics). 57 topics in all, each at one of three levels: foundation, practitioner or expert; the map shows how many topics of each level every stage has." width="100%"></picture></p>

## Install

```bash
curl -fsSL https://github.com/mikegorelikoff/unroad/releases/latest/download/install.sh | sh
```

Windows (PowerShell): `irm https://github.com/mikegorelikoff/unroad/releases/latest/download/install.ps1 | iex`

Then open your agent in a repository you work on and type **`/ur-start`**.


## Start here

| Page | What it covers |
|---|---|
| [Install](Install) | platforms, options, what gets installed, updating and removing |
| [First steps](First-steps) | your first hour, from `/ur-start` to your first finished topic |
| [How it works](How-it-works) | steps, checks in code, labs, saved progress, the managed instructions section |
| [Skills](Skills) | the six skills and when to use each |
| [The roadmap app](Roadmap-app) | the local web app that shows your progress live |
| [Customising](Customising) | pace, depth, coaching style, team settings |
| [Troubleshooting](Troubleshooting) | common problems and their fixes |
| [FAQ](FAQ) | questions people ask before and during the course |

## The curriculum

1. [Foundations](01-Foundations): How LLMs and agents actually work, and the habits that separate engineering from guessing.
2. [Prompting and context](02-Prompting-and-context): Give the agent the smallest set of high-signal information that gets the right result.
3. [Agent setup](03-Agent-setup): A configured, safe and repeatable environment beats a default one with everything switched on.
4. [Specs before code](04-Specs-before-code): A spec is the contract between you and the agent: what, for whom, by which rules, and how you know it is done.
5. [BMAD Method](05-BMAD-Method): An open agile framework where agent roles run analysis, planning, solutioning and implementation.
6. [The build loop](06-The-build-loop): Explore, plan, implement, verify. Small steps, tests as the target, clear limits.
7. [Quality](07-Quality): Tests, review and evals are the sensors that let you trust agent output.
8. [Security](08-Security): An agent with access to code, secrets and the network is a new attack surface.
9. [Harness and delivery](09-Harness-and-delivery): Everything around the agent: guides, sensors, CI, commits, releases and parallel work.
10. [Leading the change](10-Leading-the-change): Bring what works to your team: a story with evidence, a pilot, agreements, coaching, policy and metrics.
11. [AI transformation](11-AI-transformation): Take AI-assisted delivery from one team to the whole company: strategy, operating model, roles, scale, governance, value and a roadmap.

The programme at a glance: [Curriculum](Curriculum). The lessons themselves live in the course: install it and type `/ur-start`.
