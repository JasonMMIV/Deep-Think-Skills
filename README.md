# Deep Think Skills

> English | [中文](README.zh-TW.md)

This project provides two opencode skills that force the agent to perform multi-round rigorous reasoning before producing any answer on tasks that genuinely need depth:

- **deep-coding** — deep reasoning for software engineering tasks
- **deep-think** — deep reasoning for research and analysis tasks

Both are "meta-skills" — they govern **how the agent thinks**, not what file types it produces.

---

## Purpose of the Two Skills

### `deep-coding`

For software engineering tasks (bug fixes, feature implementation, refactoring, API/system design, technology selection, performance optimization), run the following before touching code:

1. **Frame & Decompose** — restate the requirement, read affected files and tests, verify assumptions about framework/API behavior, break the problem into sub-questions
2. **Deepen & Challenge** — apply the most relevant of 8 lenses (5 Core: correctness/edge cases, side effects, error handling, observability, test coverage; 3 Situational: security, performance, backward compatibility)
3. **Reflect & Consolidate** — record what genuinely shifted this round, where reasoning is still fragile, belief calibration
4. **Decision** — Continue or STOP, only producing the code change when multiple STOP criteria hold

**Red lines**: never fabricate counterarguments, never present speculation as fact, never assume unverified library behavior, never claim an unverified change "works".

### `deep-think`

For analysis, research, and writing tasks (research, investigation, evaluation, comparison, planning, diagnosis, strategy, critique, synthesis, explanation, reports/essays/memos), run the following before answering:

1. **First Principles Frame & Decompose** — identify fundamental principles, restate the question, identify task type, break into sub-questions, produce a working hypothesis
2. **Deepen & Challenge** — apply the most relevant of 7 lenses (adversarial, causal/structural, comparative, temporal, stakeholder, analogical, boundary-condition)
3. **Reflect & Consolidate** — same as deep-coding
4. **Decision** — Continue or STOP, only producing the answer when multiple STOP criteria hold

**Red lines**: never fabricate counterarguments, never present speculation as fact.

---

## When to Use

These skills **should not trigger on every task** — they are designed for scenarios that genuinely need deep reasoning. Off by default; loaded only when the user explicitly invokes.

### Suitable for `deep-coding`

- Fixing a tricky bug in an unfamiliar codebase
- Designing new APIs, systems, schema changes, migration paths
- Multi-file refactors, cross-module changes
- Security-sensitive changes (auth, input handling, data boundaries)
- Weighing multiple design options
- Cases where framework behavior is uncertain and assumptions need verification

### Not suitable for `deep-coding` (just do it)

- One-line typo fixes
- Boilerplate following known patterns
- Small changes in code you know well, with no unknown assumptions

### Suitable for `deep-think`

- Research questions where multiple reasonable answers compete
- Evaluating/comparing options and giving a recommendation
- Strategic, planning, or architectural decisions
- Diagnosing vague symptoms requiring root-cause reasoning
- Problems involving multiple stakeholders or long-term consequences

### Not suitable for `deep-think` (just answer)

- Factual lookups with clear answers
- Simple explanations
- Cases where you already have a firm view and don't need rigorous argument

---

## Naming and Trigger Reference

|               | Coding variant                       | Research variant         |
| ------------- | ------------------------------------ | ------------------------ |
| Skill name    | `deep-coding`                        | `deep-think`             |
| Trigger keyword | "deep coding"                      | "deep think"             |
| Slash command | `/deep-coding <task>`               | `/deep-think <question>` |
| Supported host | opencode (and Claude-compatible paths) | same                     |

---

## Installation

### Prerequisites

- opencode installed
- These files in the working directory:
  - `deep-coding/SKILL.md`
  - `deep-think/SKILL.md`
  - `commands/deep-coding.md`
  - `commands/deep-think.md`

### Scope 1: Global (available in all projects)

After global install, these two skills and slash commands will be available in every opencode session, regardless of the project.

opencode supports several global discovery paths — **pick one** (placing files in multiple paths causes duplication and drift risk, not recommended). Skill paths and their corresponding command paths:

| Path type         | Skill goes here                                                 | Command goes here                                    |
| ----------------- | --------------------------------------------------------------- | ---------------------------------------------------- |
| opencode native   | `%USERPROFILE%\.config\opencode\skills\<name>\SKILL.md`         | `%USERPROFILE%\.config\opencode\commands\<name>.md`  |
| Claude-compatible | `%USERPROFILE%\.claude\skills\<name>\SKILL.md`                  | `%USERPROFILE%\.claude\commands\<name>.md`           |
| Agent-compatible  | `%USERPROFILE%\.agents\skills\<name>\SKILL.md`                  | `%USERPROFILE%\.agents\commands\<name>.md`           |

On Windows, `%USERPROFILE%` is typically `C:\Users\<your-username>`.

Which one to choose:

- Maximize cross-agent compatibility → use `.agents\` (opencode definitely reads it; whether other hosts read it must be verified per host)
- Using only opencode, prefer the opencode-native path → use `.config\opencode\`
- Also using Claude Code and want to share → use `.claude\`

Install steps:

1. Pick a path type from the table and locate the corresponding directory. If it doesn't exist, create `skills` and `commands` subfolders.
2. Place the skill bundle from the working directory there, preserving the structure:
   - `deep-coding\SKILL.md` → `<chosen path>\skills\deep-coding\SKILL.md`
   - `deep-think\SKILL.md` → `<chosen path>\skills\deep-think\SKILL.md`
   - `commands\deep-coding.md` → `<chosen path>\commands\deep-coding.md`
   - `commands\deep-think.md` → `<chosen path>\commands\deep-think.md`
3. Note: a skill must live in a folder named after the skill (`skills\deep-coding\SKILL.md`). Dropping `SKILL.md` directly into the `skills\` root will not be discovered by opencode.
4. Restart opencode (or open a new session). In any project, type `/` to bring up the command list — you should see `deep-coding` and `deep-think`.

### Scope 2: Project (available only in that project)

Restrict these skills to a single project. Useful when you don't want to pollute the global scope, or want different trigger settings per project.

opencode also supports multiple discovery paths at the project level — **pick one**:

| Path type         | Skill goes here                                          | Command goes here                                    |
| ----------------- | -------------------------------------------------------- | ---------------------------------------------------- |
| opencode native   | `<project>\.opencode\skills\<name>\SKILL.md`             | `<project>\.opencode\commands\<name>.md`            |
| Claude-compatible | `<project>\.claude\skills\<name>\SKILL.md`               | `<project>\.claude\commands\<name>.md`               |
| Agent-compatible  | `<project>\.agents\skills\<name>\SKILL.md`              | `<project>\.agents\commands\<name>.md`               |

Selection criteria are the same as for global: cross-agent compatibility picks `.agents\`, opencode-only picks `.opencode\`, sharing with Claude Code picks `.claude\`.

Install steps:

1. Go to your project root and pick a path type from the table.
2. Create the corresponding folder under the project root (e.g., `.opencode\`), then create `skills` and `commands` subfolders inside it (if not already present).
3. Place the files from the working directory there, same structure as global:
   - `deep-coding\SKILL.md` → `<project>\<chosen>\skills\deep-coding\SKILL.md`
   - `deep-think\SKILL.md` → `<project>\<chosen>\skills\deep-think\SKILL.md`
   - `commands\deep-coding.md` → `<project>\<chosen>\commands\deep-coding.md`
   - `commands\deep-think.md` → `<project>\<chosen>\commands\deep-think.md`
4. opencode searches from the current working directory up to the git worktree root, auto-discovering project-level skills and commands.
5. If the project is a git repo, you can commit this folder to share it with the team; otherwise add it to `.gitignore` to keep it local.

### Verify the install

1. Launch opencode
2. Type `/` in the TUI — you should see `deep-coding` and `deep-think` in the command list
3. Or run `/help` to confirm both skills appear in the available skills list

---

## Usage

### Option 1: Slash command (recommended)

In the opencode TUI, type:

```
/deep-coding fix the token refresh race condition in the auth module
```

or:

```
/deep-think weigh migrating from Redux to Zustand
```

`<task>` or `<question>` is substituted into the prompt template, and opencode expands it into an instruction to "load the corresponding skill and run its full multi-round protocol" before sending it to the agent.

### Option 2: Explicit keyword in a message

Include the trigger keyword explicitly in a normal conversation message; the agent will load the skill based on the description gating:

> "deep coding the race condition in this PR"

or:

> "deep think whether we should split the monolith into microservices"

The keyword can appear anywhere in the message; once the agent detects "deep coding" or "deep think", it loads the corresponding skill.

### Cases that will NOT trigger

- The message contains neither "deep coding" nor "deep think"
- A near-trigger word appears, e.g. "deep code" (not coding), "deep thinking" (not think)
- No slash command used and no keyword present

This is the deliberate design of A-mode gating — off by default. When the user doesn't explicitly invoke, the agent's normal flow is not interrupted, avoiding wasted tokens and disrupted rhythm on routine tasks.

---

## File Listing

```
Deep Think/
├── README.md                  # English docs (links to Chinese)
├── README.zh-TW.md            # Chinese docs
├── deep-coding/
│   └── SKILL.md               # the skill itself (name=deep-coding)
├── deep-think/
│   └── SKILL.md               # the skill itself (name=deep-think)
└── commands/
    ├── deep-coding.md         # /deep-coding slash command
    └── deep-think.md          # /deep-think slash command
```
