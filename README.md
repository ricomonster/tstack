# tstack

An orchestrator-and-crew agent setup for [OpenCode](https://opencode.ai). You talk to one agent, JARVIS. JARVIS plans the work, hands each step to a specialist, checks the results and shows them to you.

tstack is **advisory by default**. Agents investigate, plan, draft and review, but nothing changes in your repo until you say so. You stay in control of every write and all of git.

## The crew

| Agent | Role | Writes files? | Model |
|---|---|---|---|
| **JARVIS** | Orchestrator (default agent). Picks a playbook, creates tasks, delegates, collates, presents. Executes nothing itself. | No | `claude-agent/sonnet#high` |
| **EDITH** | Scout. All code reading and searching, reproducing bugs, tracing causes, regression history, web lookups. | No | `opencode-go/deepseek-v4.1-flash#low` |
| **FRIDAY** | Planner and drafter. Plans every code change, then drafts it as snippets. | No (scratch copies only) | `opencode-go/glm-5.3#high` |
| **ULTRON** | Adversarial reviewer. Assumes the work is broken. Reviews drafts, verifies fixes after you apply them. | No (scratch copies only) | `claude-agent/opus#high` |
| **BUTTERFINGERS** | Applier. The only agent that changes your files, and only with your approval. | Yes, on your trigger | `claude-agent/sonnet#medium` |

The names come from Tony Stark's AIs. JOCASTA is reserved for a future UI design agent.

## How a task flows

```
you ask
  → JARVIS reads the matching playbook and creates the task list
  → EDITH investigates (reads code, reproduces, traces)
  → FRIDAY plans and drafts snippets
  → ULTRON reviews ── FAIL → back to FRIDAY (max 2 rounds, then you see both reports)
                   └─ PASS → JARVIS shows you the reviewed snippets
you: apply them yourself, or say "@BUTTERFINGERS apply"
  → BUTTERFINGERS writes exactly the approved snippets
  → ULTRON verifies on the real surface
  → JARVIS reports and suggests a commit order
you: commit and push
```

### Writes

- **Real changes** need `@BUTTERFINGERS apply`. That is the approval; OpenCode does not prompt again per file.
- **Debug writes** (a log line, a temporary repro, a failing test to confirm a cause) need your OK in chat first. JARVIS asks in one line with the file and the reason. BUTTERFINGERS lists them and reverts them when the cause is confirmed.
- **Scratch copies.** FRIDAY and ULTRON may copy the repo into `/tmp/tstack/<task>/` to run a draft. Never the repo itself. BUTTERFINGERS removes the folder when the task ends.
- **Git is yours.** No agent commits, pushes, branches, rebases, opens a PR or creates a worktree. `git push` is also blocked in the config.

### JARVIS's rules

- Reads the matching playbook before anything else, and names it in its first message.
- Every brief names the skills the agent must read, as full paths.
- Every code change goes through FRIDAY, however small.
- Never shows you unreviewed snippets.
- Shows every reviewed edit as exact BEFORE/AFTER text and every new file in full.
- Asks you before any behavior change you didn't request (a new timeout, cap, default or failure mode).
- Asks you before continuing when FRIDAY's plan is much bigger than the problem.
- Uses only the crew. If a crew agent fails twice, it stops and shows you the error.
- Every report starts with `Skills read:`, so you can check which skills were used.

## Writing rules

Order matters.

- **Prose** (briefs, reports, replies, docs, commit messages): 1. **asd-ste100**, in strict mode for text another agent reads and STE-flavored mode for text a person reads. 2. **unslop**.
- **Code**: 1. **ponytail**, whose decision ladder runs before any code is written. 2. The coding guidelines in `AGENTS.md`. 3. The pstack principles.

FRIDAY and ULTRON pass a **Ponytail gate** before any response that contains code. They load the `ponytail` skill with the `skill` tool every time and apply it at full level. If it can't load, they stop with `Blocked: ponytail skill unavailable`.

## Repository layout

```
tstack/
├── README.md
├── AGENTS.md              # global rules: coding guidelines, writing order
├── opencode.jsonc         # tstack keys to merge into your OpenCode config
└── agents/
    ├── JARVIS.md
    ├── EDITH.md
    ├── FRIDAY.md
    ├── ULTRON.md
    └── BUTTERFINGERS.md
```

## Requirements

- **OpenCode** v2.5 or later (uses `agents`, `default_agent`, ordered `permissions` rules and the `subagent` tool).
- **Providers:** `claude-agent` (Sonnet, Opus) and `opencode-go` (GLM, DeepSeek). Change the models in `opencode.jsonc` to match yours.
- **pstack skills** in `~/.agents/skills/` (the original Cursor pstack by Lauren Tan, e.g. via the `backnotprop/pstack` mirror). JARVIS uses its `poteto-mode` playbooks. The crew uses skills such as `how`, `why`, `blast-radius`, `architect`, `interrogate`, `tdd`, `no-comments` and `unslop`.
- **asd-ste100 skill** at `~/.agents/skills/asd-ste100/`:
  ```bash
  npx skills add danyuchn/asd-ste100-skill
  ```
- **ponytail**, as an OpenCode plugin:
  ```bash
  opencode plugin add @dietrichgebert/ponytail
  ```

## Install

1. Copy the agents:
   ```bash
   mkdir -p ~/.config/opencode/agents
   cp agents/*.md ~/.config/opencode/agents/
   ```
2. Add the global rules. If `~/.config/opencode/AGENTS.md` already exists, append instead of replacing:
   ```bash
   cat AGENTS.md >> ~/.config/opencode/AGENTS.md
   ```
3. Merge `opencode.jsonc` into `~/.config/opencode/opencode.jsonc`. Copy in the `default_agent`, `experimental` and `agents` keys. Keep only one config file (`opencode.json` or `opencode.jsonc`, not both).
4. Restart OpenCode.

### Check it works

- A new session opens as JARVIS.
- Its first tool call on a task is a `read` of a playbook under `~/.agents/skills/poteto-mode/playbooks/`.
- A task list appears. This needs `"experimental": { "todo": true }`, because the todo tool is off by default.
- Every report starts with `Skills read:`.

## Permissions

| Agent | Read code | Edit | Shell | Web | Launch agents |
|---|---|---|---|---|---|
| JARVIS | Skills folder only | Deny | Deny | Deny | The 4 crew agents only |
| EDITH | Allow | Deny | Allow, `git push` denied | Allow | Allow |
| FRIDAY | Allow | Deny | Allow, `git push` denied | Allow | Allow |
| BUTTERFINGERS | Allow | Allow (gated by your apply or chat OK) | Allow, `git push` denied | Allow | Allow |
| ULTRON | Allow | Deny | Allow, `git push` denied | Allow | Allow |

Only JARVIS may show you a question prompt. The crew puts questions at the top of their reports, and JARVIS decides or asks you.

## Known limits

- **The no-write rules for EDITH, FRIDAY and ULTRON live in their prompts, not the config.** The crew has a full shell. Their reports list every path they create, so a slip shows.
- **Other push paths are not blocked:** `gh pr create`, or a script that pushes.
- **pstack skills are read as files.** Most pstack skills set `disable-model-invocation: true`, so agents read `~/.agents/skills/<name>/SKILL.md` directly instead of using the `skill` tool.
- **Model effort variants are per model.** For example, `#medium` does not exist for `opencode-go/deepseek-v4.1-flash`.
- **`experimental.todo` may change** in any OpenCode release.

## Credits

- **pstack** and `poteto-mode` by Lauren Tan (poteto), MIT. JARVIS is a fork of `poteto-mode`, and the crew uses its playbooks and skills.
- **Coding guidelines** in `AGENTS.md` are adapted from forrestchang/andrej-karpathy-skills, which is based on Andrej Karpathy's notes on LLM coding pitfalls.
- **ponytail** by DietrichGebert, MIT.
- **asd-ste100 skill** by danyuchn, based on the ASD-STE100 Simplified Technical English standard. The repo states no license.
