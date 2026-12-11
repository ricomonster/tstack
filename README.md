# tstack

JARVIS and the Stark AIs, running on pstack. A homage to Tony Stark.

tstack is a multi-agent coding setup. One orchestrator, JARVIS, takes every request, picks a pstack playbook for it, and hands each step of that playbook to the specialist that owns it. JARVIS never writes code itself.

## The team
| Agent | Role | Owns | pstack skills |
|---|---|---|---|
| JARVIS | Orchestrator | picking the playbook, assigning owners, delegating, reporting to you | `figure-it-out` |
| EDITH | Scout | understanding: investigate, trace, reproduce | `how`, `why` |
| VERONICA | Planner | design: scope, explore designs, split into units | `architect` |
| FRIDAY | Builder | building: implement, test, commit on a branch | `arena`, `deslop` |
| ULTRON | Reviewer | checking: verify, review | `interrogate` |

Each agent runs only its own skills. pstack's principles are open to everyone.

## How a request flows
1. **You ask JARVIS.** Plain language: a question, a bug, a feature, a refactor, a performance issue.
2. **JARVIS picks a playbook.**
   | Request | Playbook |
   |---|---|
   | question about the code | Investigation |
   | bug | Bug fix |
   | new feature | Feature |
   | refactor | Refactoring |
   | performance | Perf issue |
   | nothing fits | `figure-it-out` |
3. **JARVIS copies the playbook's steps into a todo list** and writes an owner next to each one:
   | Step does… | Owner |
   |---|---|
   | understand, trace, investigate, reproduce | EDITH |
   | design, plan, decompose | VERONICA |
   | implement, fix, test, commit | FRIDAY |
   | verify, review, interrogate | ULTRON |
   | open a PR, merge, push, deploy | you |
4. **JARVIS delegates one step at a time.** Each brief carries the goal, the playbook step, the skill to run, the scope, what "done" means, and the previous step's report.
5. **Each specialist reports back to JARVIS.** Only JARVIS talks to you.

## Example: a feature
```
You       → "Add CSV export to the reports page"
JARVIS    → Feature playbook, todo list with owners
EDITH     → how: maps the reports subsystem
VERONICA  → architect: proposes designs, picks one, splits into units
JARVIS    → shows you the design  ← you approve
FRIDAY    → failing test, smallest fix, deslop, commit on a branch
ULTRON    → runs the tests, interrogate: PASS or FAIL
JARVIS    → reports; hands you the PR / merge
```

## Checkpoints
- **Design approval.** FRIDAY doesn't start until you approve VERONICA's design.
- **Review loop.** ULTRON FAIL sends the findings back to FRIDAY. After 2 FAILs, JARVIS stops and asks you.
- **You ship.** Opening a PR, merging, pushing, and deploying stay with you.

## Rules that keep it honest
- A step is done only when its owner did it. If JARVIS did it itself, it doesn't count.
- One step per brief. Design and build are never bundled.
- Agents run their own checks. "Inconclusive" counts as a fail.
- Every agent follows four coding rules: think first, simplest solution, surgical changes, goal-driven checks.

## Model tiers
| Tier | Agents |
|---|---|
| Strong | JARVIS, VERONICA, ULTRON |
| Fast and cheap | EDITH, FRIDAY |

pstack's own panels (inside `architect`, `interrogate`, `arena`) run on their own model mix, configured separately.
