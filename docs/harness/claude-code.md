# pstack in Claude Code

pstack skills use general terms for tools and subagent fields. In Claude Code, read this file once per session, then map each term in a skill with the tables below. `<pstack>` means the folder that holds `skills/` and `docs/`. If a field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| pstack term | Claude Code |
| --- | --- |
| Your subagent tool | `Agent` |
| Your question tool | `AskUserQuestion`. In `-p` mode it is absent, so ask in plain text. |
| Open a todolist, or copy steps into the todolist tool | Use `TodoWrite` if the session offers it. Otherwise keep the list in your reply and update it at each phase. |
| Run another pstack skill (`/name` or "the **name** skill") | `Read` `<pstack>/skills/<name>/SKILL.md` and follow it. The `Skill` tool refuses most pstack skills. When you tell the user to type it, write `/pstack:<name>`. |

## Subagent fields

| pstack term | Claude Code |
| --- | --- |
| A general subagent | `subagent_type: "general-purpose"` |
| `poteto-agent`, `comment-sicko` | `pstack:poteto-agent`, `pstack:comment-sicko` |
| The `model:` line in `poteto-agent`'s file | It holds `opus` and no effort. Pass `model` and `effort` on every `Agent` call that spawns `pstack:poteto-agent`, mapped with the Models table. |
| A read-only subagent | `subagent_type: "Explore"`. It keeps `Bash`, so the brief also says "do not edit files", and you check `git status` afterward. |
| A subagent that is not read-only | `general-purpose`. It keeps the session's MCP servers. |
| A local agent in its own worktree | `isolation: "worktree"`. Name the branch or commit the worker checks out. |
| `run_in_background: true` | Omit. Subagents run in the background by default and notify you when they finish. |

## Models

| pstack term | Claude Code |
| --- | --- |
| A role value `<model> <effort>`, such as `opus high` | `model: "opus"` and `effort: "high"`. `model` takes only `opus`, `sonnet`, `haiku`, `fable`. |
| A role value with a model from another provider, such as `gemini-4-neon xhigh` | Omit `model` so the agent runs on the session model, and say so. |
| `auto` or `inherit-parent` | Omit `model`. |
| The pstack settings file | `~/.claude/rules/pstack-models.md`. Claude Code loads it into every new session, so its role lines are already in context. If they are not, read the file. If the file or the role's line is missing, use the skill's default value. |

## setup-pstack

Claude Code loads every `.md` file in `~/.claude/rules/` into each new session, so `setup-pstack` writes its rule there. Follow its steps with these changes:

- Detect. The detected models are the `model` values that the `Agent` tool schema lists, each with an effort from its `effort` values. Write a real model as `<model> <effort>`, such as `opus xhigh`. The effort is the last token, so the budget step works as written.
- Defaults. The `opus` and `fable` defaults stay as they are. `gemini-4-neon xhigh` is `inherit-parent`.
- Write. Write `~/.claude/rules/pstack-models.md` with no frontmatter, then the comment lines, the `# budget` line, and one line per role from step 5. Overwrite the whole file. Never put the role lines in `CLAUDE.md` or `AGENTS.md`.

## Paths

| pstack term | Claude Code |
| --- | --- |
| Your harness's user plugin and skill folders | `~/.claude/plugins/`, `~/.claude/skills/` |
| `https://github.com/irbux/bteam-pstack/blob/main/<path>` | `<pstack>/<path>` when that file exists. The plugin ships the skills, `docs/guide/`, and `README.md`. Read the local copy and never fetch it. Give the user the URL when they need a link. |
| The session directory of this workspace | `~/.claude/projects/<slug>/<session>.jsonl`. The slug is the workspace path with each `/` and `.` changed to `-`, so `/Users/you/proj` is `-Users-you-proj`. The newest `.jsonl` directly in that folder is the current session. Its `<session>/subagents/` folder holds subagent transcripts. Read only this workspace's folder. |
