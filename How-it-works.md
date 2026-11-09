# How it works

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/how-it-works-dark.svg"><img src="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/how-it-works-light.svg" alt="How unroad works: you talk to your agent with /ur-learn; the agent runs the engine, ur; the engine serves one step; you and the agent do the work; ur done checks the step's gates in code. A pass serves the next step, a fail keeps the same step and gives the reason. Progress is saved in ~/.unroad, in state.json and a hash-chained log.jsonl, and the roadmap app reads the same state." width="100%"></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/topic-anatomy-dark.svg"><img src="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/topic-anatomy-light.svg" alt="The five steps of every topic, in order, each checked in code before the next: lesson (the lesson was shown), quiz (every answer is correct), lab (the lab checks pass on disk), reflection (at least 30 characters in your own words) and review (every checklist item confirmed)." width="100%"></picture></p>


## You talk to your agent; the agent drives the engine

You only type skills such as `/ur-learn`. The agent runs a small engine called `ur` that serves the lesson one step at a time, checks quiz answers and labs, saves progress and runs the roadmap app. You never need to type `ur` yourself.

## One step at a time

Each skill is a short list of steps. The agent only ever sees the current step, so it cannot skip the quiz, rush the lab or improvise the order. Each step says exactly what the mentor does, what counts as done, what is forbidden and what to do in every edge case.

## Done is decided in code

Every step has checks, called gates. When a step is finished the engine runs them itself:

| Step | Checked |
|---|---|
| Lesson | the lesson was shown |
| Quiz | every answer is correct |
| Lab | the lab's checks on disk: files exist, every placeholder is filled in, commands succeed, size limits hold |
| Reflection | you wrote one, at least 30 characters |
| Review | every checklist item is confirmed |

If a check fails, the step stays open and you see the exact reason. After a few failed attempts the mentor stops and asks you instead of guessing.

## Labs in your own repository

Lab files go to `.unroad/labs/<topic>/` in your repository unless the lab works on your real files: your `AGENTS.md`, `.claude/settings.json`, `docs/adr/`, `.github/workflows/`. Commit them if you like; they are a record of what you learned.

## Progress lives in files

Your state is in `~/.unroad/state.json` with an append-only log next to it. Each log entry carries the hash of the one before, so edits to your history are detectable. A new session, another agent or a restart picks up exactly where you stopped.

## Lessons nobody can quietly change

The skills and the whole curriculum are built into the engine binary and installed from it. `/ur-doctor` reports any edited skill file, and the release archives are checked against SHA-256 sums when you install.

## The managed instructions section

So that every agent session knows how to work with unroad, the installer adds a short section to your agents' global instructions (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`), and `/ur-start` adds the same section to your lab project's `AGENTS.md` (with an `@AGENTS.md` import in `CLAUDE.md` so Claude Code reads it). It sits between `<!-- unroad:begin -->` and `<!-- unroad:end -->`. Everything outside the markers is yours and never touched; the section is refreshed on update and removed on uninstall.

## Private by design

No server, no account, no telemetry. The web app listens on `127.0.0.1` and accepts requests only from its own pages.
