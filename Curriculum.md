# Curriculum

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/curriculum-map-dark.svg"><img src="https://github.com/mikegorelikoff/unroad/raw/main/assets/wiki/curriculum-map-light.svg" alt="The curriculum: eleven stages in order, 01 Foundations (4 topics); 02 Prompting and context (4 topics); 03 Agent setup (6 topics); 04 Specs before code (6 topics); 05 BMAD Method (5 topics); 06 The build loop (5 topics); 07 Quality (4 topics); 08 Security (3 topics); 09 Harness and delivery (4 topics); 10 Leading the change (8 topics); 11 AI transformation (8 topics). 57 topics in all, each at one of three levels: foundation, practitioner or expert; the map shows how many topics of each level every stage has." width="100%"></picture></p>


11 stages, 57 topics, about 95 hours. Levels: foundation (start here), practitioner (daily work with agents), expert (the harness and leading a team).

| # | Stage | Topics | Time |
|---|---|---|---|
| 1 | [Foundations](01-Foundations) | 4 | 6 h 5 min |
| 2 | [Prompting and context](02-Prompting-and-context) | 4 | 6 h 5 min |
| 3 | [Agent setup](03-Agent-setup) | 6 | 10 h 5 min |
| 4 | [Specs before code](04-Specs-before-code) | 6 | 9 h 35 min |
| 5 | [BMAD Method](05-BMAD-Method) | 5 | 7 h 55 min |
| 6 | [The build loop](06-The-build-loop) | 5 | 7 h 35 min |
| 7 | [Quality](07-Quality) | 4 | 6 h 30 min |
| 8 | [Security](08-Security) | 3 | 5 h 5 min |
| 9 | [Harness and delivery](09-Harness-and-delivery) | 4 | 5 h 50 min |
| 10 | [Leading the change](10-Leading-the-change) | 8 | 14 h |
| 11 | [AI transformation](11-AI-transformation) | 8 | 15 h 50 min |

## 1. [Foundations](01-Foundations)

- How LLMs work · foundation · 1 h 20 min: Tokens, context windows and sampling explain most of what an agent does well and badly.
- Hallucinations and verification · foundation · 1 h 35 min: Models invent APIs, flags and packages with total confidence. Machines, not tone, decide what is true.
- What an agent is · foundation · 1 h 20 min: An agent is a loop: the model picks a tool, the harness runs it, the result goes back to the model.
- Prototype vs production · foundation · 1 h 50 min: Vibe coding is fine for a throwaway prototype. Production work needs agentic engineering: specs, tests, review, ownership.

## 2. [Prompting and context](02-Prompting-and-context)

- Prompting fundamentals · foundation · 1 h 20 min: Goal, context, constraints and a definition of done beat clever wording.
- Context engineering · practitioner · 1 h 35 min: Treat what the agent sees as a design surface, step by step.
- AGENTS.md and instruction files · foundation · 1 h 35 min: A short file at the repo root that tells every agent how your project works.
- Long sessions and memory · practitioner · 1 h 35 min: Quality drops as context fills. Compact, delegate and write state to files.

## 3. [Agent setup](03-Agent-setup)

- Master one coding agent · foundation · 1 h 40 min: Pick one coding agent and learn its modes, memory, permissions and session controls deeply, because those habits transfer to every other tool.
- Permissions and sandboxing · practitioner · 1 h 30 min: Least privilege: allow the safe, confirm the irreversible, isolate the autonomous.
- Plan mode and subagents · practitioner · 1 h 40 min: Review and correct a plan before any code exists, and delegate side work to subagents so the main thread stays focused.
- Hooks · expert · 1 h 50 min: A hook runs on every matching agent event, so a rule enforced by a hook holds even when the model forgets it.
- MCP servers · practitioner · 1 h 25 min: Connect tools and data through the Model Context Protocol, but only the ones you need.
- Agent Skills · practitioner · 2 h: Package a repeatable process as a skill so every run follows it the same way.

## 4. [Specs before code](04-Specs-before-code)

- Writing a spec an agent can execute · foundation · 1 h 30 min: Lock the what before the how: a one-page spec tells the agent what to build, for whom, by which rules, and how it will know it is done.
- Acceptance criteria · practitioner · 1 h 35 min: Write acceptance criteria that turn into tests without anyone having to ask a question, including the failure paths where agents usually guess.
- Working backwards · practitioner · 1 h 30 min: Write the press release and FAQ before building anything, so you test the customer value and the hard questions while changing course is still cheap.
- Architecture constraints and ADRs · expert · 2 h: Agents choose what is locally convenient unless you write down what is globally right, record why, and enforce the boundaries with tooling.
- Slicing work for agents · practitioner · 1 h 30 min: Split features into small, independent, verifiable vertical slices, each of which fits one agent session and one reviewable pull request.
- Readiness check before coding · expert · 1 h 30 min: Check a spec against a clear readiness bar before an agent implements it, because a gap is cheaper to fix in a spec than in code the agent already wrote.

## 5. [BMAD Method](05-BMAD-Method)

- Phases and roles · practitioner · 1 h: Four phases, named agent personas, workflow skills that write files, and a help skill that tells you what to do next.
- Analysis and planning · practitioner · 1 h 35 min: From a rough idea to a PRD that has passed its own validation run, with optional analysis and UX only where they pay off.
- Solutioning · expert · 1 h 50 min: An architecture spine, epics and stories that trace to the PRD, and a readiness gate before any code is written.
- Implementation cycle · practitioner · 2 h: Sprint status, one story per bmad-build session with a spec you approve, built-in review, an optional extra review, and a retrospective that closes the epic.
- Quick flow and brownfield · expert · 1 h 30 min: Match rigor to the change: go straight to bmad-build for small work, map an existing codebase with project context first, and correct course instead of starting over.

## 6. [The build loop](06-The-build-loop)

- Explore, plan, implement, verify · foundation · 1 h 30 min: Read before writing, plan before coding, and verify with a command before calling anything done.
- Small batches · foundation · 1 h 20 min: One task, one short-lived branch, one pull request small enough that a human can genuinely review it.
- Test-first with agents · practitioner · 1 h 35 min: Tests written and reviewed before the code give the agent an unambiguous target it cannot quietly move.
- Scope and knowing when to stop · practitioner · 1 h 20 min: Keep the agent inside the task, and stop a doom loop after two failed attempts instead of the tenth.
- Legacy code · expert · 1 h 50 min: Map the code first, pin its current behavior with characterization tests, then change it in small reversible steps.

## 7. [Quality](07-Quality)

- Tests as the feedback loop · foundation · 1 h 25 min: A fast, stable test suite with clear failure messages is what lets an agent iterate on its own.
- Reviewing AI code · practitioner · 1 h 30 min: An AI reviewer takes the first pass on mechanics; a human owns intent, design and conformance to the spec.
- Edge cases and adversarial review · expert · 1 h 35 min: Look deliberately for what breaks: boundaries, timing, failure, state and the cases nobody specified.
- Evals for AI features · expert · 2 h: If your product uses an LLM, unit tests are not enough: you need evals grounded in the failures you actually see.

## 8. [Security](08-Security)

- OWASP Top 10 for LLMs and agents · practitioner · 1 h 50 min: Use the OWASP Top 10 for LLM Applications and the Top 10 for Agentic Applications as review checklists for every AI feature or agent setup you build or run.
- Prompt injection · practitioner · 1 h 35 min: Private data plus untrusted content plus a way out equals a leak.
- Secrets and supply chain · practitioner · 1 h 40 min: Keep secrets out of reach and treat skills and servers as dependencies.

## 9. [Harness and delivery](09-Harness-and-delivery)

- Guides and sensors · expert · 1 h 15 min: Guides steer the agent before it acts, sensors check the result after, and every agent failure points to one that is missing.
- Agents in CI · expert · 1 h 45 min: Run agents headless in scripts and pipelines for review, triage and release notes, with least privilege at both the workflow and the tool level.
- Traceable commits and releases · practitioner · 1 h 20 min: History that links each change to its requirement and its verification, and releases decided from evidence about an exact commit.
- Background and parallel agents · expert · 1 h 30 min: Run several agents at once, each in its own git worktree, only on top of a harness that already makes one agent reliable.

## 10. [Leading the change](10-Leading-the-change)

- Tell the story with evidence · practitioner · 1 h 30 min: People adopt practices from a credible story about real work, not from slides about tools.
- Run a pilot · practitioner · 1 h 45 min: A small, timeboxed pilot with success criteria turns opinions into data.
- Team working agreements · practitioner · 1 h 45 min: Write down how your team works with agents so quality does not depend on who is typing.
- Coaching and pairing · expert · 2 h: Skills spread through pairing on real work, not through announcements.
- Handling concerns and risk · expert · 1 h 45 min: Treat skepticism as input: answer with evidence and guardrails, not enthusiasm.
- Team AI policy · expert · 1 h 30 min: A one-page policy beats unwritten assumptions.
- Measuring impact · expert · 1 h 45 min: Measure delivery flow and stability, not lines of generated code.
- Team skill library · expert · 2 h: Shared, reviewed skills turn individual habits into team process.

## 11. [AI transformation](11-AI-transformation)

- From pilots to an operating model · expert · 2 h: Turn scattered experiments into a deliberate company strategy with clear bets, owners and stop rules.
- The AI operating model · expert · 2 h: Decide who owns platforms, standards, enablement and risk so teams move fast without each reinventing the setup.
- AI roles and how jobs change · practitioner · 1 h 45 min: Understand the new roles and how the work of developers, testers, product managers and leads shifts when agents do much of the typing.
- How AI-native teams work · practitioner · 1 h 45 min: Learn the working patterns of teams built around agents: specs, harnesses, review, parallel work and ownership.
- Scaling adoption across the company · expert · 2 h: Roll practices out in waves with champions, training paths and an internal community instead of a mandate.
- Governance at scale · expert · 2 h: Run policy, risk, security review, procurement and compliance for agents across many teams without blocking delivery.
- Measuring the value of AI · expert · 1 h 50 min: Show the business value of AI-assisted delivery with flow, quality, cost and capability measures, and avoid vanity metrics.
- A 12-month transformation roadmap · expert · 2 h 30 min: Put it all together in a sequenced, owned, measurable roadmap with quarterly checkpoints.
