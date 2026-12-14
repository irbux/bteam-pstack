# pstack in Antigravity

pstack skills use general terms for tools and subagent fields. This reference covers Google Antigravity across Antigravity CLI (`agy`), Antigravity App, and Antigravity IDE. Read this file once per session, then map each term in a skill with the tables below. `<pstack>` means the folder that holds `skills/` and `docs/`. If a field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

Install pstack as a plugin or as standalone skills:

- Plugin install. Run `agy plugin install https://github.com/backnotprop/pstack`, or place the repo in `.agents/plugins/` for a workspace or `~/.gemini/config/plugins/` for a global install. Antigravity loads the root `plugin.json` directly. It registers the bundled skills and the `comment-sicko` agent, and skips `agents/poteto-agent.md` because its model value is not a valid Antigravity tier. Type plugin skills as `/pstack:<name>`.
- Standalone skill install. Run `npx skills add backnotprop/pstack` to install skills into `.agents/skills/` or `~/.gemini/config/skills/`. Type standalone skills as `/<name>`. Antigravity has a built-in `/swarm` command. Plugin installs avoid that collision with `/pstack:swarm`. On a standalone install, read `<pstack>/skills/swarm/SKILL.md` directly if the built-in `/swarm` takes precedence.

## Tools

| pstack term | Antigravity |
| --- | --- |
| Your subagent tool | `invoke_subagent` with `TypeName`, `Role`, `Prompt`, and optional `Model` and `Workspace`. Use `send_message` to message an active or idle subagent, `manage_subagents` to list or kill subagents, and `define_subagent` to create a transient subagent. |
| Your question tool | `ask_question`. In headless `agy -p` mode it is absent, so ask in plain text or follow autonomous-run rules. |
| Open a todolist, or copy steps into the todolist tool | Use `update_steps` for lists of 3 to 12 imperative steps. If the checklist has fewer than 3 or more than 12 items, keep the list in your reply and update it at each phase. |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` on `<pstack>/skills/<name>/SKILL.md` and follow it. When you ask the user to type a skill, write `/pstack:<name>` for a plugin install or `/<name>` for a standalone skill install. |
| `/loop` | `schedule` with `DurationSeconds` for a one-shot timer or `CronExpression` for a recurring cron, or the `/schedule` slash command. |
| Playwright or a CDP browser for web and Electron | Built-in `browser` subagent (`/browser`) for web UI checks, screenshots, and console or network inspection. Use Playwright or CDP where needed. |
| tmux or a PTY for a CLI | `run_command`. Use tmux or a PTY for interactive TUIs. |
| `skill-creator` | Built-in `agy-customizations` skill (`/agy-customizations`), or follow the Agent Skills format at agentskills.io. |

## Subagent fields

| pstack term | Antigravity |
| --- | --- |
| A general subagent | `TypeName: "self"`. It inherits the parent's toolset and system prompt. |
| `poteto-agent` | Antigravity's plugin loader skips `agents/poteto-agent.md` because `model: claude-opus-5-5-xhigh-fast` is not a valid Antigravity model tier (`inherit`, `flash_lite`, `flash`, `pro`). Spawn `invoke_subagent` with `TypeName: "self"`. Start `Prompt` with `"Read <pstack>/skills/poteto-mode/worker.md before anything else."`, then `"Read <pstack>/skills/poteto-mode/SKILL.md in full, including its Principles section, before any work."` |
| `comment-sicko` | On a plugin install, `comment-sicko` loads as a bundled agent (`TypeName: "comment-sicko"`). Otherwise spawn `TypeName: "self"` with `<pstack>/skills/no-comments/references/comment-sicko.md` verbatim, then the scope. |
| A read-only subagent | `TypeName: "research"`. It runs in a read-only sandbox with no network access. When the task needs MCP tools or network access without file edits, use `TypeName: "self"`, tell it not to edit files, and check `git status` afterward. |
| A subagent that is not read-only | `TypeName: "self"`. It keeps write tools, shell access, and MCP servers. |
| A local agent in its own worktree | `Workspace: "branch"` for an isolated clone, or `Workspace: "share"` for an isolated working copy that shares repository storage. Name the branch or commit the worker checks out. |
| `run_in_background: true` | Omit. `invoke_subagent` always runs in the background and notifies you when it finishes. Do not poll. |

## Models

`invoke_subagent` accepts only four `Model` tiers: `"inherit"`, `"flash_lite"`, `"flash"`, and `"pro"`. Never pass a Cursor slug or an `agy models` slug to `invoke_subagent`.

| Cursor | Antigravity |
| --- | --- |
| `auto` or `inherit-parent` | `Model: "inherit"`, or omit `Model`. |
| Frontier code, judgment, and prose (`claude-opus-*`, `claude-fable-*`, `gemini-4-neon-xhigh`) | `Model: "inherit"` when the parent runs a frontier model, or `Model: "pro"`. |
| Fast or lightweight sweeps, such as transcript slicing | `Model: "flash"` or `Model: "flash_lite"`. |
| The `pstack-models.mdc` rule, `~/.cursor/rules/pstack-models.mdc` | `~/.agents/pstack-models.md`. Read it at task start if it exists. Map each listed model to an Antigravity tier with the rows above. |

For review panels (`arena` and `interrogate`), `invoke_subagent` picks tiers rather than specific vendor slugs. Panel runs give independent perspectives, but they do not guarantee distinct model vendors or a cross-vendor judge. State that limitation and skip vendor-dependent cross-judging unless distinct models ran. Run `agy models` to list exact account model slugs. In headless CLI runs, pass a slug with `agy -p --model <slug> --effort <level>`. An explicit `/swarm` session supports per-worker `model` pinning through the `swarm` tool. Call `swarm` only when the user invoked `/swarm` or a swarm is active.

## setup-pstack

`invoke_subagent` selects a tier (`inherit`, `flash_lite`, `flash`, or `pro`), not an `agy models` slug. Follow `setup-pstack` with these changes:

- Detect. The detected values for `invoke_subagent` are the four tiers (`inherit`, `flash_lite`, `flash`, `pro`), plus `inherit-parent` and `auto`. Never write Cursor slugs or `agy models` slugs into the settings file.
- Defaults. Leave roles as `inherit-parent` so subagents inherit the session model, or map roles to tiers when the user wants tier overrides. Never claim that `~/.agents/pstack-models.md` pins specific vendors on `invoke_subagent`.
- Write. Write `~/.agents/pstack-models.md` with no frontmatter, then the comment lines, the `# defaults: 3` line, the `# budget` line, and one line per role from step 5. Overwrite the whole file.

## Paths

| pstack term | Antigravity |
| --- | --- |
| Your harness's user plugin and skill folders | `~/.gemini/config/plugins/` and `~/.gemini/config/skills/`. Antigravity CLI also reads `~/.gemini/antigravity-cli/skills/` and `~/.gemini/skills/`. |
| Custom subagents (`agents/*.md`) | `.agents/agents/<name>.md` for workspace agents, `~/.gemini/config/agents/<name>.md` for global agents, or `<plugin>/agents/<name>.md` for plugin agents. |
| `https://github.com/irbux/bteam-pstack/blob/main/<path>` | `<pstack>/<path>` when that file exists locally. Read the local copy and never fetch it. Give the user the URL when they need a link. |
| The session directory of this workspace | `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (compact) and `transcript_full.jsonl` (full). `<appDataDir>` is `~/.gemini/antigravity-cli` for Antigravity CLI or `~/.gemini/antigravity` for Antigravity App and Antigravity IDE. Run `agy conversations list` to list saved conversations. Read only the active workspace's sessions. |
