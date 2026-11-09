# 4. Specs before code

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/stage-04-dark.svg"><img src="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/stage-04-light.svg" alt="Stage 04, Specs before code: A spec is the contract between you and the agent: what, for whom, by which rules, and how you know it is done. 6 topics." width="100%"></picture></p>


A spec is the contract between you and the agent: what, for whom, by which rules, and how you know it is done.

6 topics, 9 h 35 min. Start with `/ur-learn` in your agent.

## Writing a spec an agent can execute

*Foundation · core · 1 h 30 min*

Lock the what before the how: a one-page spec tells the agent what to build, for whom, by which rules, and how it will know it is done.



## Acceptance criteria

*Practitioner · core · 1 h 35 min*

Write acceptance criteria that turn into tests without anyone having to ask a question, including the failure paths where agents usually guess.



## Working backwards

*Practitioner · optional · 1 h 30 min*

Write the press release and FAQ before building anything, so you test the customer value and the hard questions while changing course is still cheap.



## Architecture constraints and ADRs

*Expert · core · 2 h*

Agents choose what is locally convenient unless you write down what is globally right, record why, and enforce the boundaries with tooling.



## Slicing work for agents

*Practitioner · core · 1 h 30 min*

Split features into small, independent, verifiable vertical slices, each of which fits one agent session and one reviewable pull request.



## Readiness check before coding

*Expert · core · 1 h 30 min*

Check a spec against a clear readiness bar before an agent implements it, because a gap is cheaper to fix in a spec than in code the agent already wrote.



Previous stage: [Agent setup](03-Agent-setup). Next stage: [BMAD Method](05-BMAD-Method).
