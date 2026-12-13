# tstack

JARVIS and the Stark AIs, running on pstack. A homage to Tony Stark.

tstack is a multi-agent coding setup for OpenCode. One orchestrator, JARVIS, takes every request, picks a pstack playbook for it, and hands each step of that playbook to the specialist that owns it. JARVIS never reads or writes code itself. Nothing changes in your repo until you say so.

## The team
| Agent | Role | Owns | pstack skills |
|---|---|---|---|
| JARVIS | Orchestrator | picking the playbook, assigning owners, delegating, presenting to you | `poteto-mode` playbooks, `figure-it-out` |
| EDITH | Scout | understanding: investigate, trace, reproduce, verify after apply | `how`, `why`, `blast-radius` |
| FRIDAY | Builder | building: plan the change, write it as one patch | `architect`, `tdd`, `typescript-best-practices` |
| ULTRON | Bug hunter | checking: find how the patch breaks | `principle-fix-root-causes`, `principle-attack-the-premise` |
| DUM-E | Checker | checking: principles, comments, slop, scope | `unslop`, four principle skills |
| BUTTERFINGERS | Applier | writing: apply the reviewed patch on your word, clean up | none |

Each agent reads the skills its own file names, plus the ones JARVIS names in its brief. JARVIS picks which pstack principles apply and names them to every agent that applies or checks them.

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
   | design, plan, implement, test | FRIDAY (as a patch, nothing written) |
   | review | ULTRON and DUM-E, side by side |
   | apply | BUTTERFINGERS, only on your `@BUTTERFINGERS apply` |
   | verify | EDITH |
   | commit, open a PR, merge, push, deploy | you |
4. **JARVIS delegates one step at a time.** Each brief carries the goal, the smallest change that meets it, the task slug, the skill files to read, and the path to the previous step's report.
5. **Each specialist reports back to JARVIS.** A summary of 10 lines or fewer, with the full report in `/tmp/tstack/<slug>/reports/`. Only JARVIS talks to you.

## Example: a feature
```
You            → "Add CSV export to the reports page"
JARVIS         → Feature playbook, todo list with owners
EDITH          → how: maps the reports subsystem
FRIDAY         → architect, tdd: failing test, smallest change, writes change.patch
ULTRON + DUM-E → review the same patch hash: PASS or FAIL
JARVIS         → shows you the reviewed diff  ← you say "@BUTTERFINGERS apply"
BUTTERFINGERS  → checks the hash, git apply
EDITH          → runs the check on the real page: PASS or FAIL
JARVIS         → reports; hands you the commit
```

## Checkpoints
- **Review loop.** A FAIL from either reviewer sends both sets of findings back to a fresh FRIDAY, then both review again. After 2 FAIL rounds, JARVIS stops and shows you both reports.
- **Scope.** DUM-E lists anything past the smallest change. You keep or cut each item before you see the patch.
- **Apply.** Nothing touches your repo until you type `@BUTTERFINGERS apply`. Debug writes (a log line, a temporary repro) need your OK in chat first, and get reverted after.
- **You ship.** Committing, opening a PR, merging, pushing, and deploying stay with you.

## Rules that keep it honest
- JARVIS reads no code. Its config blocks it, so every look at the code goes through EDITH.
- One patch, one hash. A PASS covers only the sha256 the reviewer saw, and BUTTERFINGERS checks that hash before it applies.
- JARVIS never edits a change. Every edit goes back through FRIDAY and both reviewers.
- Agents run their own checks. "Inconclusive" counts as a fail.
- Agents read a skill file in full before they apply it, never from its name alone.
- Every agent climbs the ponytail ladder before writing code, then follows four coding rules: think first, simplest solution, surgical changes, goal-driven checks.

## Model tiers
| Tier | Agents |
|---|---|
| Strong | JARVIS (Sonnet), ULTRON (Opus) |
| Fast and cheap | EDITH and DUM-E (DeepSeek V4.1 Flash), FRIDAY (GLM-5.3), BUTTERFINGERS (GLM-5.3 Flash) |

The crew can't start agents of their own, so pstack's internal panels (inside `interrogate`, `arena`, `swarm`) don't run. JARVIS runs `arena` or `swarm` with the crew only when you ask.

## Install
1. Install the skills: pstack from `cursor/plugins` into `~/.agents/skills/`, `npx skills add danyuchn/asd-ste100-skill`, and `opencode plugin add @dietrichgebert/ponytail`.
2. Copy `agents/*.md` into `~/.config/opencode/agents/` and `AGENTS.md` into `~/.config/opencode/`.
3. Merge `opencode.jsonc` into `~/.config/opencode/opencode.jsonc`. Change the models to match your providers.
4. Restart OpenCode. A new session opens as JARVIS.

## Credits
- **pstack** and `poteto-mode` by Lauren Tan (poteto), MIT. JARVIS is a fork of `poteto-mode`.
- **Coding rules** adapted from multica-ai/andrej-karpathy-skills (formerly forrestchang/andrej-karpathy-skills), MIT, based on Andrej Karpathy's notes.
- **ponytail** by DietrichGebert, MIT.
- **asd-ste100 skill** by danyuchn.
