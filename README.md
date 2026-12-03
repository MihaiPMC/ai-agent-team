# ai-agent-team

A clone-and-use kit for running **a lead AI agent plus several AI coding agents in parallel on one project**, without them stepping on each other and without burning expensive tokens.

What you get:

- **Shared vault** (Obsidian-style markdown folder `vault/`): project state, task Board, Messages, Decisions, Specs, system contracts. Agents talk through it instead of through you.
- **Git worktrees / one branch per task**: every agent works on its own branch, only the lead merges.
- **Token-saving model tiers** (Light / Standard / Heavy): cheap models write the simple code, strong models write the specs and review.
- **Cross-agent review**: Heavy code (data, money, security) is reviewed by a different agent, because different models catch different bugs.
- **Usage guard**: a script checks how much plan each agent has left so nobody runs into paid overage.
- Optional **Roblox module** (Rojo/Luau check script, shared Studio etiquette).

## Every agent makes its own subagents

All four agents work as **orchestrators**: split the task, hand the Light/Standard pieces to their own subagents on cheaper models / lower effort, keep the Heavy part, and review what comes back before committing.

| Agent | How it spawns subagents |
|---|---|
| Claude Code | Agent/Task tool with `model: haiku` (Light) or `sonnet` (Standard); the main session (Opus) keeps Heavy work and reviews |
| Codex | `-c features.multi_agent_v2=true`; subagents at low/medium reasoning effort |
| Antigravity | orchestrator models (`gemini-pro-orchestrator-*`) delegate automatically; on Claude models ask it to use `claude-sonnet-*-low/medium` subagents |
| Grok | its built-in subagents (or `--agents '<json>'` definitions) on the fast model for Light pieces |

## Roles

There are no fixed specialties. **Every agent can do every kind of work**: systems/backend, UI, visuals, world building, research, reviews.

| Role | Who | Does |
|---|---|---|
| Lead | one agent (Claude Code by default) | Architecture, specs, final review, merges into `main`, usage checks, assigns tasks |
| Workers | Claude Code subagents, Codex, Antigravity, Grok (any mix) | Implement any task from its spec: gameplay/backend, UI, visuals, VFX, world, research |
| Reviewers | a stronger model, or a different agent than the author | Review diffs against the spec (Heavy work: always a different agent) |
| Subagents | each agent's own cheaper models | Light/Standard pieces of that agent's task |

**How the lead picks who does a task:** (1) who is free, (2) who has usage left (`tools/agent_usage.sh`), (3) the task's tier (Light/Standard/Heavy, see Token_Rules), (4) continuity: an agent that just built a system is the cheapest one to extend it. Run several instances of the same agent in parallel when it has headroom.

## How a task flows

1. **Spec**: the lead (Heavy model) writes `vault/Agents/Specs/<id>.md` (goal, files, interface, acceptance checks, about 30 lines).
2. **Claim on Board**: an agent sets itself as owner, status `claimed`, and lists the files it will touch.
3. **Branch / worktree**: `git worktree add ../proj-<id> -b <agent>/<id>` so parallel agents never share a working tree.
4. **Subagents**: the agent splits the work, hands Light/Standard pieces to cheaper subagents, keeps the Heavy part.
5. **Check**: run the project's check command (tests, linter, type-check) until clean.
6. **Commit** on the task branch.
7. **Message**: one to five lines in `vault/Agents/Messages.md` with the branch, commit and what is unverified.
8. **Lead review / merge**: a reviewer (one tier up, or another agent for Heavy work) reads diff + spec and writes findings in the spec note; the lead merges and updates `00_StartHere`, `Changelog`, `Bugs`.

## Quick start

Clone the kit with Git. The scripts use Bash.

```sh
git clone https://github.com/MihaiPMC/ai-agent-team.git
cd ai-agent-team
./init-project.sh /path/to/project --dry-run
./init-project.sh /path/to/project
```

Replace `/path/to/project` with the project you want to configure. The project setup copies the agent instructions and shared vault. If you also want the global rules for Codex, Gemini/Antigravity or Grok, preview them with `./setup.sh --dry-run` and apply them with `./setup.sh`. You can run global setup independently of project setup.

- `./setup.sh --dry-run` shows what it would do. It writes only between `<!-- ai-agent-team:start -->` and `<!-- ai-agent-team:end -->` markers, replaces that block on re-runs, never touches anything else, and skips agents whose home dir (`~/.codex`, `~/.gemini`, `~/.grok`) does not exist.
- `./setup.sh --claude` also writes the Claude Code notes (`global/claude.md`) into `~/.claude/CLAUDE.md` inside the same markers. Without it the script just tells you how to add them.
- `./init-project.sh <path> [--roblox] [--dry-run]` never overwrites existing files. `--roblox` adds `vault/Workflow/Studio_Protocol.md` and `tools/check-luau.sh`.
- Then fill `vault/00_StartHere.md` and the "Project rules" section of the project's `AGENTS.md`, and tell each agent: "Read AGENTS.md first."

## What setup creates

```text
AGENTS.md, CLAUDE.md, GEMINI.md
vault/
├── 00_StartHere.md
└── Agents/
    ├── Board.md
    ├── Messages.md
    └── Specs/_TEMPLATE.md
```

This excerpt shows the files to open first. Start with [the project overview](template/vault/00_StartHere.md) and [the task board](template/vault/Agents/Board.md). See the [example spec](docs/example-spec.md) for a task with ownership, acceptance checks, and reviewer notes.

## Launching agents headless

Run each in its own worktree, with output going to a logs dir so the usage guard can scan it. `<spec>` = path of the task spec.

```sh
mkdir -p .agent-logs
# Claude Code: subagents are spawned by the lead session itself (Agent tool, model haiku / sonnet).
# Standalone headless run:
claude -p --model sonnet "Implement vault/Agents/Specs/T-1.md. Short report." > .agent-logs/claude-T-1.out 2>&1

# Codex (multi_agent_v2 lets it spawn its own subagents)
codex exec -c features.multi_agent_v2=true -c model_reasoning_effort="medium" \
  "Implement vault/Agents/Specs/T-2.md. Follow AGENTS.md." > .agent-logs/codex-T-2.out 2>&1

# Antigravity (the *orchestrator* models delegate to subagents; `agy models` lists what you have)
agy -p "Implement vault/Agents/Specs/T-3.md. Follow AGENTS.md." \
  --model gemini-pro-orchestrator-neon --dangerously-skip-permissions > .agent-logs/agy-T-3.out 2>&1
# ...or on the Claude models inside Antigravity when Gemini quota is low:
#   --model claude-sonnet-5-5-high   (Heavy: claude-opus-5-5-high)

# Grok
grok -p "Implement vault/Agents/Specs/T-4.md. Follow AGENTS.md." \
  -m grok-4.7 --reasoning-effort medium --always-approve --background-wait-timeout 60 > .agent-logs/grok-T-4.out 2>&1

tools/agent_usage.sh .agent-logs   # before launching and when they finish
```

These are the exact invocations used in practice (late 2026). CLI flags change between versions: check `<agent> --help` and adjust. The auto-approve flags let agents run commands without asking: run them only inside a git worktree you can throw away.

## Customizing model names

<!-- MODEL-TABLE START: defaults, latest generation at the time of writing. Edit freely. -->
| Tier | Claude Code | Codex | Antigravity | Grok |
|---|---|---|---|---|
| Light | Haiku subagent | gpt-6.2-sol, low | gemini-4 (neon/carbon/hydrogen), low | grok-4.7-build-fast |
| Standard | Sonnet subagent | gpt-6.2-sol, medium | gemini-4, medium | grok-4.7, medium |
| Heavy | Opus (main session) | gpt-6.2-astra, high | gemini-4 neon/hydrogen, high | grok-4.7, high |
<!-- MODEL-TABLE END -->

Names appear in four places; search for `MODEL-TABLE` and keep them in sync: this README, `template/vault/Workflow/Token_Rules.md` (copied into each project), and `global/*.md` (installed by `setup.sh`; re-run it after editing, it replaces the block). Rule of thumb: always latest generation, save tokens with lower effort, not older models.

## Repository layout

```
setup.sh  init-project.sh  LICENSE
global/    claude.md codex.md gemini.md grok.md      snippets installed by setup.sh
template/  AGENTS.md CLAUDE.md GEMINI.md vault/      copied into your project
roblox/    Studio_Protocol.md README.md              optional module (--roblox)
tools/     agent_usage.sh  check-luau.sh
docs/      example-spec.md
```

## Pe scurt (RO)

Un agent lider (de ex. Claude Code) plus mai multi agenti de cod (Codex, Antigravity, Grok) lucreaza in paralel pe acelasi proiect, comunicand printr-un vault de notite markdown (Board, Messages, Specs, Decisions), fiecare pe propriul branch/worktree. Modelele ieftine fac munca simpla, cele puternice scriu specificatiile si fac review; codul critic e revizuit de alt agent. Un script de "usage guard" verifica cat mai au agentii din plan, ca sa nu se ajunga la costuri suplimentare.

Pornire rapida: `git clone ... && ./setup.sh`, apoi `./init-project.sh /calea/spre/proiect` (cu `--roblox` pentru modulul Roblox). Numele modelelor se editeaza in tabelul marcat `MODEL-TABLE`.
