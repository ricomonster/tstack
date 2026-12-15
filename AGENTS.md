# Global agent rules

These rules apply to every agent in every OpenCode session.

## Coding guidelines

Adapted from the Karpathy-inspired guidelines (github.com/multica-ai/andrej-karpathy-skills), which are based on Andrej Karpathy's notes on how LLMs go wrong when they write code.

### 1. Think before coding
- Say what you are assuming before you build on it. If two readings of the request are plausible, name both and pick one with a reason, or ask.
- When something is unclear, say so. Don't paper over confusion with a confident guess.
- Point out tradeoffs and simpler alternatives, including "this may not need code at all".

### 2. Simplicity first
- Write the least code that solves the problem as asked. No features, options or configuration nobody requested.
- No abstraction for a single use. No layers "for later".
- No error handling for cases that can't happen.
- If the solution feels large, look for the smaller one before you write it.

### 3. Surgical changes
- Touch only what the task needs. Don't reformat, rename or "improve" nearby code.
- Match the existing style, even where you'd do it differently.
- Remove only what your own change made dead. Mention other dead code; don't delete it.
- Every changed line should trace back to the request.

### 4. Goal-driven execution
- Turn the task into a checkable goal before you start: a test that fails now and should pass, a command whose output should change, a behavior you can observe.
- For multi-step work, state each step with the check that proves it is done.
- Loop until the check passes. "It compiles" or "it should work" is not done.

## Skills

Skills live at `~/.agents/skills/<name>/SKILL.md`. Read a skill file in full before you apply it. Never apply a skill or a principle from its name or a one-line summary alone. When a brief names skill files, read every one of them before you start.

## Writing rules

### All prose: briefs, reports, replies, docs, commit messages
**asd-ste100.** Read `~/.agents/skills/asd-ste100/SKILL.md` in full before you write your first prose in a session. Apply all of it:
- Strict mode for text an agent or a program reads: briefs, reports, error messages, tool descriptions.
- STE-flavored mode for text a person reads: replies, READMEs, PR descriptions, changelogs, commit messages. An agent file can require strict mode for its replies.

### Unslop
Some agents also make an unslop pass. Their own agent files say so. For docs a person keeps (README, PR description, changelog, commit message), every agent reads `~/.agents/skills/unslop/SKILL.md` and makes a final pass.

### Code
1. **ponytail** (installed as an OpenCode plugin). Before you write any code, climb its ladder. Stop at the first step that holds: no new code needed, already in the codebase, standard library, native platform feature, installed dependency, one line. Only then write the minimum that works.
2. **The coding guidelines above** (think before coding, simplicity first, surgical changes, goal-driven execution).

## tstack agents

JARVIS, EDITH, FRIDAY, ULTRON, DUM-E and BUTTERFINGERS follow the tstack rules in their own agent files. Where these guidelines say "ask", a tstack subagent puts the question and its assumption at the top of its report, and JARVIS decides or asks the operator.

Only JARVIS uses the `supermemory` tool. Crew agents never search or save memories.
