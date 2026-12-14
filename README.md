<!-- fork:start — this top section is specific to the fork irbux/bteam-pstack. Everything after fork:end is the README of backnotprop/pstack, without the rows of the 2 skills that the fork deleted and without its Cursor text. To sync with upstream, follow MIRROR.md. -->
# bteam-pstack

A fork of [`backnotprop/pstack`](https://github.com/backnotprop/pstack), which mirrors [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack) by Poteto.

The fork has 2 goals. The skills must not be specific to TypeScript. All work must follow one short set of core rules, the Maxims.

## Install the fork

```bash
npx skills add irbux/bteam-pstack
```

Where the text below this block says `backnotprop/pstack`, use `irbux/bteam-pstack`.

The mappings for Claude Code, Codex, and Antigravity come from upstream. Mappings for Kimi Code, Qwen Code, Qoder, and ZCode are planned and not written yet.

## The most useful skills

Start a skill by its name: `/<name>` in Claude Code, `$<name>` in Codex. `maxims` and `writing-style` load with each skill, so you do not start them.

| Skill | When to use it |
| --- | --- |
| `poteto-mode` | Each real task: a bug fix, a feature, a refactor. It restates the goal, selects a playbook, applies the principles, and verifies the result. |
| `in-your-own-words` | Before work that is not trivial. The agent says what it thinks you want, so you catch a wrong reading before it writes code. |
| `how`, `why` | Before you change code that you do not know. `how` explains how it operates. `why` explains its shape from commits and pull requests. |
| `architect` | Before code that crosses a function boundary. It sketches the types, the signatures, and the modules first. |
| `rust-best-practices`, `python-best-practices`, `typescript-best-practices` | When the agent writes or reviews code in that language. |
| `no-comments` | Before a review. It removes comments and lint suppressions that are not necessary. |
| `correct` | When agents repeat a mistake. It makes the mistake impossible with architecture, a type, a lint, or a test. |
| `ketchup`, `recall` | `ketchup` after a long run: what changed and what you must decide. `recall` before you continue old work: where it stopped. |

Run `setup-pstack` one time before the first `poteto-mode` session. `arena`, `swarm`, `interrogate`, and `figure-it-out` start many agents and use many tokens, so use them only for large or disputed work. If you do not know which skill fits a task, ask `poteto-help`.

### In a large repository with many Markdown files

The risk is context. The agent reads too much text, and old documents disagree with the code.

1. Install the skills for your user, so they add no files to the repository: `npx skills add irbux/bteam-pstack -g`.
2. Start `no-prose` on the agent files first: `AGENTS.md`, `CLAUDE.md`, and the rule folders. It deletes text that repeats the code, changes rules into types, lints, or tests, and makes the root files short. Name a folder to limit the scope. Ask for "audit only". Then it stops before its step 3, which runs 9 or 18 full agent sessions to measure the text that stays.
3. Start `how` on a subsystem before each change in code that you do not know. A read-only subagent reads the files, so the main session keeps a small context. Start `why` when the reason for the shape of the code is not clear.
4. Start `poteto-mode` with the task. Name the files or the folder in the task. Do not tell the agent to read all documents.
5. Start `blast-radius` before you merge a change that other parts depend on. Start `no-comments` before the review.
6. Start `correct` when agents repeat a mistake. It puts the rule into the code, not into one more Markdown file.

### In a new repository

The risk is a wrong shape at the start, and documents that grow before the product does.

1. Start `in-your-own-words` with the idea, to agree on the goal. Start `reframe` if you do not know the expert terms for the problem.
2. Start `architect` for the first types, signatures, and modules, before any code.
3. Put the lint gate of the language skill in the first commit. For Rust: `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings`. For Python: `ruff check`, `ruff format --check`, and a type checker. A lint from the first day has no old violations to remove.
4. Start `poteto-mode` for each feature. For a design question that only a trial can settle, tell it to prototype. It builds throwaway variants, compares them, and gives a recommendation.
5. Keep one short `AGENTS.md`. Show the structure with folder names and file names. The Maxims tell the agent not to create a document that you did not ask for.
6. When the product runs, start `create-verification-skill`. It makes a project skill that operates the product as a user does.

## Use with Orca

Orca starts an agent program, such as Claude Code or Codex, in a worktree for each task. The skills operate as they do in that agent program. This section comes from the agent guide of the Orca CLI, version 1.4.309. It is not tested in Orca.

- **Install for your user.** A new worktree has only the files that Git tracks. A project install that is not committed is missing there. Use `npx skills add irbux/bteam-pstack -g -a claude-code codex`.
- **An agent that you start.** In a terminal agent, type the skill as in that program: `/poteto-mode <task>` in Claude Code, `$poteto-mode <task>` in Codex. A skill name in an Orca chat is not verified.
- **An agent that another agent starts.** Most skills load only when a person types them, so a prompt cannot start them by name. Begin the prompt with the path of the worker rules. They tell the new agent to read the Maxims:

  ```bash
  orca worktree create --name <task> --agent claude --prompt "Read ~/.claude/skills/poteto-mode/worker.md before anything else. <task>"
  ```

- **Parallel work.** `swarm` and `arena` use the subagent tool of the agent program, not Orca worktrees. If you want to see each attempt as an Orca agent, say so in the task: the coordinator must start each one with `orca worktree create --parent-worktree active`.
- **Old sessions.** `recall` reads only the sessions of the current worktree path. For work in a different worktree, use `orca search "<exact phrase>"`. It operates only when session history is on in the Orca settings.

## When to use TLA+ or Lean

You never have to use them. Use one only when a bug would be very expensive, and tests cannot find it because it depends on the order of events or on all possible inputs.

| | TLA+ | Lean |
| --- | --- | --- |
| What it checks | A model of the design, not the code. A model checker tries each possible order of events. | A mathematical proof that a property is true for all inputs. |
| Problem type | Concurrency and distributed state: retries, crashes, timeouts, 2 workers that act at the same time. | Algorithms and arithmetic: a parser, a serializer, a numeric calculation, cryptography. |
| Typical question | "Can an order be sent 2 times if the process stops after the send and before the save?" | "Does `decode(encode(x))` give `x` for each `x`?" |
| Effort | More than a test. | More than a TLA+ model. |

TLA+ is worth the effort when these 3 conditions are all true:

1. The state has many paths: a state machine with retries and cancels, a lock protocol, a job queue with several workers, or a data migration with 2 writers.
2. The bug is expensive: it loses money or data, or it does an action 2 times that you cannot undo.
3. A test cannot force the timing: the failure occurs only with one rare order of events.

Lean is worth the effort only when the property is mathematical and one wrong input is not acceptable, for example in a compiler step or in cryptographic code.

Try these tools first. They check the real code. A TLA+ model is a second description of the design, and it can become different from the code.

- Types that make the wrong state impossible: the `architect` skill and the best-practices skills.
- Property tests: `proptest` for Rust, Hypothesis for Python.
- Concurrency in Rust: `loom` tries the possible thread orders of real code. `kani` is a model checker for Rust code.

If one area needs formal verification, start [`create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md). It selects the code where a bug costs the most and tests reach the least. [`statechart`](./skills/statechart/SKILL.md) then checks the model and reports the shortest path to a failure.

## What this fork changes

Added skills:

| Skill | What it does | Also install |
| --- | --- | --- |
| `maxims` | Core rules for all work. Each skill tells the agent to read it first. | `writing-style` |
| `writing-style` | Plain technical English for every text that a person reads. | `maxims` |
| `rust-best-practices` | Rust rules with compiled examples. | `maxims` |
| `python-best-practices` | Python rules with type-checked examples. | `maxims` |

Install `maxims` with each skill that you install. Without it, a skill says that the file is missing and continues, and the Maxims do not apply.

Removed skills: `make-bot-ui`, `ketchup-video`.

Removed Cursor parts. The operator does not use Cursor, so no skill gives an instruction that only Cursor can follow:

- `automations/`, the automation pack for Cursor Automations, and `.cursor-plugin/`, the Cursor plugin manifest.
- Install text that installs from `cursor/plugins`. It installs upstream, not this fork.
- Cursor-only features: cloud agents, Custom Modes, Projects, the built-in PR tool, `/visualize`, and the Plan Mode note.
- Cursor paths: `.cursor/skills/`, `.cursor/rules/`, `.mdc` settings files, and the Cursor transcript folder.

Changed upstream files. At a merge conflict in one of these files, take the new upstream meaning and apply the fork change again.

| File | Fork change |
| --- | --- |
| Each `skills/*/SKILL.md` | 1 new line between the frontmatter and the title: read `maxims` first. The Maxims then apply to the job of the skill and to its subagents. |
| `agents/comment-sicko.md`, and its copy in `skills/no-comments/references/` | Names the suppressions and formatter directives of Python and Rust too. Keeps text that the toolchain reads, and an invariant that code can't show. Kills links to our own tickets. |
| `skills/no-comments/SKILL.md` | The audit step covers all languages. New file `references/suppressions.md`. |
| `skills/poteto-mode/SKILL.md` | 3 new trigger lines: a Maxim wins over a principle, ask about an ambiguous requirement, use `writing-style`. New wording of the Build the Lever line. |
| `skills/poteto-mode/worker.md` | 2 new lines: read `maxims`, and send an ambiguous task back with both readings. |
| `skills/principle-never-block-on-the-human/SKILL.md` | 1 new line: an ambiguous requirement is product direction, so ask. |
| `skills/principle-build-the-lever/SKILL.md` | The bar is repeated work or a check that a reviewer must rerun, not all work that is not trivial. No tools for the tool. |
| `skills/figure-it-out/SKILL.md` | Rigor in proportion to the change. Use the checks that the product has before you build a harness. |
| `skills/unslop/SKILL.md`, `skills/teach/SKILL.md`, `skills/technical-writing/SKILL.md` | Permit one everyday comparison in an explanation. `technical-writing` points to `writing-style`. |
| `skills/principle-type-system-discipline/SKILL.md` | Points to the 3 language skills. |
| `skills/typescript-best-practices/` | 2 new rules with examples: errors and suppressions. |
| `skills/blast-radius/SKILL.md` | Step 3 names timing risks of all languages, not only of web frameworks. |
| `skills/poteto-help/SKILL.md` | Rows for the 4 new skills, no rows for the 2 removed skills, and the install command of the fork. |
| `docs/guide/05-build-and-clean.md`, `09-make-it-yours.md`, `10-recipes-and-pitfalls.md` | The language section names 3 skills. The text about the 2 removed skills is gone. |
| Each file that named a Cursor tool or subagent field | General terms: your subagent tool, a general subagent, a read-only subagent, your question tool, and a local agent in its own worktree. The Harness section of `poteto-mode` and `docs/harness/` map each term to the tool of the harness. |
| Each file that named a Cursor tool for slop cleanup, app control, or skill authoring | The fallback is now the rule: reread the diff and cut AI slop, drive the app with Playwright, a CDP browser, tmux, or a PTY, and use `skill-creator`. |
| `skills/poteto-mode/references/review-bot-triage.md` | New name of the triage file for the Cursor review bot. The file now names a general review bot. |
| Each file that names a default model, and `skills/setup-pstack/SKILL.md` | A role value is `<model> <effort>`. The model is named as its provider names it: the Claude Code alias for Anthropic, the id that Codex lists for OpenAI, and the Google id for Google. No name has `-fast`. `setup-pstack` writes `# defaults: 4` and converts old one-word names with a table. |
| `skills/poteto-mode/scripts/watch-pr/` | The detection of the Cursor review bot is gone, with its 2 fields in each review thread. The watcher no longer counts the review passes of a bot. |
| Each file that named the `auto` alias | `inherit-parent` is the only alias. `setup-pstack` converts an old `auto` value to `inherit-parent`. |
| `skills/poteto-mode/scripts/package.json`, `bun.lock`, `skills/statechart/scripts/package.json` | The private packages are `pstack-poteto-mode-tools` and `pstack-statechart`. The old names had a Cursor scope. |
| `README.md` | This block. 3 rows of the removed skills are gone from the tables below. The Cursor text is gone from the text below. |
| `MIRROR.md`, `SYNC-LOG.md`, `.gitattributes` | The sync method and the log of the fork. |
<!-- fork:end -->

<!-- mirror:start — this top section is specific to the mirror. Everything after mirror:end is the upstream README from cursor/plugins/pstack, unchanged. To sync with upstream, follow MIRROR.md. -->
<h1 align="center">pstack — standalone mirror</h1>

<p align="center">
  <a href="https://github.com/cursor/plugins/tree/main/pstack">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="mirror-assets/header-dark.svg">
      <img src="mirror-assets/header-light.svg" width="100%" alt="cursor/plugins/pstack is kept in sync with this mirror, backnotprop/pstack. npx skills add backnotprop/pstack installs it into Claude Code, Codex, Pi, Cursor, OpenCode, Antigravity, and other agents.">
    </picture>
  </a>
</p>

<p align="center">
  <b>Mirror</b> of cursor/plugins/pstack by Poteto — kept in sync for standalone use. Sponsored by Plannotator.
</p>

<p align="center">
  <a href="https://github.com/backnotprop/plannotator"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="mirror-assets/sponsor-plannotator-dark.svg">
    <img src="mirror-assets/sponsor-plannotator-light.svg" width="48%" alt="Sponsored by Plannotator">
  </picture></a>
  <a href="https://plannotator.ai/inbox/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="mirror-assets/sponsor-inbox-dark.svg">
    <img src="mirror-assets/sponsor-inbox-light.svg" width="48%" alt="Try Plannotator Inbox today">
  </picture></a>
</p>

<p align="center">
  Poteto's Bro Skill was created by me, <a href="https://github.com/backnotprop/bro">backnotprop/bro</a>
</p>

## Install

pstack is a folder of plain [Agent Skills](https://agentskills.io) (`skills/<name>/SKILL.md`). The [`skills` CLI](https://skills.sh) installs them into Claude Code, Codex, Pi, OpenCode, Antigravity, and other agents:

```bash
npx skills add backnotprop/pstack
```

The CLI shows every skill in a list you can search. Select the skills you want, then select your agents.

In Antigravity, you can also install pstack as a plugin. Then you type skills as `/pstack:<name>`:

```bash
agy plugin install https://github.com/backnotprop/pstack
```

The [Antigravity adapter](./docs/harness/antigravity.md) maps pstack's general terms to Antigravity's tools, models and paths.

## Skills

The upstream README is [further down this page](#pstack).

These skills don't call other pstack skills, so each one works alone:

`unslop`, `bro`, `how`, `why`, `tdd`, `typescript-best-practices`, `arena`, `swarm`, `interrogate`, `reflect`, `show-me-your-work`, `figure-it-out`, `automate-me`, `correct`, `benchmark-checklist`, `in-your-own-words`, `sharpen`, `reframe`, `statechart`

Some skills call other skills. Install these together:

| Skill | Also install |
|---|---|
| `teach` | `how`, `why` |
| `technical-writing` | `unslop` |
| `architect` | `arena` |
| `blast-radius` | `arena`, `how`, `why`, `unslop` |
| `create-verification-skill` | `maintain-verification-skill` |
| `create-formal-verification-skill` | `maintain-formal-verification-skill`, `statechart` |
| `no-prose` | `poteto-mode`, `principle-encode-lessons-in-structure` |
| `ketchup` | `bro` |
| `poteto-mode` | all `principle-*` skills and most of the other skills |
| `poteto-help` | the skills you want help with |

Skills that spawn subagents point to the Subagents section of `poteto-mode` to pick each subagent's effort. Without `poteto-mode`, they use the default effort.

## What this mirror changes

Many skills have been rewritten to work in any harness.

Codex ignores the `disable-model-invocation: true` mark that keeps most pstack skills from running unless you call them. So each marked skill also gets an `agents/openai.yaml` that tells Codex the same thing. The skill stays out of Codex's startup prompt, and `$skill` still runs it. ([#26](https://github.com/backnotprop/pstack/issues/26))

The mirror also carries two community fixes that aren't upstream yet:

- `no-comments` keeps a comment about an outside rule (a dependency, platform, or protocol) when it can't check the rule, and marks it for review instead of deleting it. A rejected review no longer stops the whole run. ([#14](https://github.com/backnotprop/pstack/issues/14))
- `watch-pr` no longer adds a pull request from a fork to a watched stack, so a fork's review comments stay out of the agent's context, and it strips control characters from review paths, authors and comment text before printing them. Patch from [cursor/plugins#1194](https://github.com/cursor/plugins/pull/1194). ([cursor/plugins#1193](https://github.com/cursor/plugins/issues/1193))
<!-- mirror:end -->

---

# pstack

[See Pstack Blog](https://x.com/poteto/article/2094457600259842065?lang=en)

i'm [poteto](https://x.com/poteto). i'm also on the react core team where i help build and maintain react compiler.

there's a growing sense that ai writes too much slop code. i agree. i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. if you want to go fast, go deep first. 

**pstack is my answer.** the goal is not to maximize loc, in fact it's the opposite. pstack helps you write less, but higher quality code.

**pstack gives you fearless parallelism.** when you can go deep on one agent and trust it to write good, verifiable code, you can truly parallelize with confidence. start multiple agents up with `poteto-mode` and trust that they'll apply rigorous engineering principles to their work.

every frontier model has its strengths and weaknesses. use any model with pstack. in fact, many of my skills use multi-model workflows to take advantage of each model's unique strengths.

fork it. improve it. make it yours. PRs are welcome! 

## get started

two steps:

1. run [`/setup-pstack`](./skills/setup-pstack/SKILL.md), pick a reasoning budget, and choose which models you want.
2. use [`/poteto-mode`](./skills/poteto-mode/SKILL.md) whenever you're doing anything that requires rigor.

new here? the [pstack guide](./docs/guide/README.md) walks you through a first real task, from setup and prompting through verification and overnight runs. stuck, or unsure which skill fits? ask [`/poteto-help`](./skills/poteto-help/SKILL.md).

that's it. the other skills are situational, and the mode skill uses them for you as needed. out of the box, code delegates (feature, refactoring, bug fix, perf, hillclimb), prose, and judgment go to opus 5.5 at xhigh, and no role runs above xhigh. outside a review panel, fable 5.2 runs only when you name it or after two opus 5.5 runs of the same brief fail. the default panel is fable 5.2 / opus 5.5 / gemini 4 neon. [`/setup-pstack`](./skills/setup-pstack/SKILL.md) changes any of it.

## usage

use [`/poteto-mode`](./skills/poteto-mode/SKILL.md) at the start of a task. it reads your request, picks from a set of playbooks, and runs the other skills as the steps need them.

### just use [`/poteto-mode`](./skills/poteto-mode/SKILL.md)

this skill is the main shortcut. i use it whenever i need the agent to do rigorous engineering work. it comes with twenty-two playbooks:

```
/poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even when idle. repro
first, then fix and verify.
```

```
/poteto-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by
morning.
```

<details>
<summary>the twenty-two playbooks</summary>

| playbook | for |
|---|---|
| [investigation](./skills/poteto-mode/playbooks/investigation.md) | a read-only question. how does x work, why was y built this way, are we sure. |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.md) | reproduce a defect, root-cause it, and fix with runtime evidence. |
| [perf](./skills/poteto-mode/playbooks/perf-issue.md) | trace a measured slowness and improve it against a baseline. |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.md) | sustained, scientific improvement of one metric against a target, looping hypotheses with before/after measurement and one commit per accepted win. |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.md) | diagnose a live symptom (leak, idle-cpu spin, glitch) from instrumentation. |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.md) | diagnose a captured profiling artifact (cpuprofile, trace, spindump, heap snapshot). |
| [feature](./skills/poteto-mode/playbooks/feature.md) | new or changed behavior, built from a named data shape. |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.md) | a behavior-preserving change to structure or shape. |
| [prototype](./skills/poteto-mode/playbooks/prototype.md) | a throwaway sketch to make a design or behavioral decision cheaply, or to settle an empirical fork by observing it. |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.md) | pixel-exact ui equivalence between two implementations. |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.md) | writing or editing a SKILL.md. |
| [eval](./skills/poteto-mode/playbooks/eval.md) | test how a skill or prompt change affects agent behavior, blinded. |
| [babysit](./skills/poteto-mode/playbooks/babysit.md) | drive a pr or a stack to merge-ready: conflicts, review threads, ci. |
| [shipping](./skills/poteto-mode/playbooks/shipping.md) | independently verify a green stack, then land the contiguous verified run bottom-up through github by default or origin when available. |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.md) | drive a long task to completion without stopping. |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.md) | run independent prs to merged with one owner per pr. a swarm verifies each code-ready head, and every later change to the patch gets a fresh check. |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.md) | autopilot-full without the merge. build and verify prs for the operator to review and land, stacking a pr only on a pr it builds on. |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.md) | resume or take over a prior agent's in-flight work. |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.md) | suspend in-flight work cleanly so it can be resumed later. |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.md) | work that spans phases or stacked PRs. |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.md) | reclaim disk by pruning merged or abandoned worktrees and stale ios simulators, safety-gated. |
| [opening a pr](./skills/poteto-mode/playbooks/opening-a-pr.md) | open a ready pr from small ordered commits with a conventional commits title and a briefing-style body. invoked at the end of every other playbook. |

</details>



when invoked it:

1. matches your task to a [playbook](./skills/poteto-mode/playbooks/) and opens a todo list whose first items are its steps, copied in verbatim.
2. routes to the other skills as the steps fire.
3. writes unslopped replies framed for the consumer and the maintainer.

the full rules and playbooks live in [`skills/poteto-mode/SKILL.md`](./skills/poteto-mode/SKILL.md).

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) works extremely well with a `/loop` command. you can make the agent work for many hours without sacrificing rigor.

## skills

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) runs most of these for you when a step needs them (`why`, `architect`, `arena`, `swarm`, `interrogate`, `unslop`, `no-comments`, `technical-writing`, `tdd`, and the principles). the table below is for when you want one directly:

```
/how do we cancel runs? do we have an n+1 when we look up every run to cancel?
```

```
/interrogate review this pr.
```

<details>
<summary>all skills</summary>

| skill | use it when |
|---|---|
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | default entry point for any non-trivial task. |
| [`/poteto-help`](./skills/poteto-help/SKILL.md) | you're new to pstack, or unsure which skill, playbook, or principle fits. finds out what you're trying to do, answers that part, and hands you a prompt to type. runs only when you type `/poteto-help`. |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | you want the agent to play back your goal and the problem before it starts. runs only when you type `/in-your-own-words`. |
| [`/sharpen`](./skills/sharpen/SKILL.md) | you want a prompt made deeper, not bigger, before you send it: what a top professional would do that you didn't ask for, the raw material they'd start from, their methods and tools, and an outside check that the result is right. hands back the rewritten prompt, which asks the agent to prototype any choice an experiment can settle and leaves product and preference choices to you. doesn't do the task. runs only when you type `/sharpen`. |
| [`/reframe`](./skills/reframe/SKILL.md) | you can't name what you're building, so you can't ask an agent for it clearly. starts from your files and your own words. if they could describe more than one problem, it lists the two or three it could be, with the sign that tells each apart, and picks the likeliest. then it gives 8 to 12 expert terms ranked by how much they'd change what you build, each tied to the part of your description it names and to a real project whose link it checked. borrows terms from 2 or 3 neighboring fields that solved the same problem under other names, says where each analogy breaks, then rewrites your description with the new words. runs only when you type `/reframe`. |
| [`/how`](./skills/how/SKILL.md) | you want a walkthrough of how a subsystem works. |
| [`/why`](./skills/why/SKILL.md) | you want to know why something was built this way. answers from the record, not the code: the commits and pr discussions that introduced it and each later change, and other sources when that trail is thin. cites what the authors wrote, marks its own inferences, and says what the record does not answer. |
| [`/recall`](./skills/recall/SKILL.md) | you're starting or resuming work and want your recent context on a topic rebuilt from your own chat history and the shared record, handed back as a tight current-state brief. |
| [`/ketchup`](./skills/ketchup/SKILL.md) | you want what changed in this chat since your last message, in plain words and small visuals, with every item waiting on you listed and decidable from the reply alone, even when that makes the reply long. |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | you have a small-looking change and want to know what else it could break, with the one fact it's safe because of proven by running code, not asserted. |
| [`/architect`](./skills/architect/SKILL.md) | you're about to write code that crosses a function boundary and want the caller's usage, types, and module shape settled first. |
| [`/arena`](./skills/arena/SKILL.md) | you want N parallel attempts at the same thing, then to grab the best parts of each. |
| [`/swarm`](./skills/swarm/SKILL.md) | you want N parallel workers across different slices or races, then one aggregated report. |
| [`/interrogate`](./skills/interrogate/SKILL.md) | you have a diff and want different models to try to break it, keeping only findings a run proves. |
| [`/automate-me`](./skills/automate-me/SKILL.md) | you want your own `-mode` skill, drafted from how you've actually worked. |
| [`/setup-pstack`](./skills/setup-pstack/SKILL.md) | you want to pick which models pstack uses per role. detects your models and writes a config rule. |
| [`/reflect`](./skills/reflect/SKILL.md) | a long task landed and you want the recipe captured as a skill edit. |
| [`/correct`](./skills/correct/SKILL.md) | you keep correcting agents for the same mistakes. mines history for mistake classes, fixes each at the highest level that works (architecture, then types, lint, and ci, then tests, with docs last), and keeps a table pairing each rule with what enforces it. |
| [`/no-prose`](./skills/no-prose/SKILL.md) | you want to cut agent-facing markdown bloat. inventories docs, rules, and skills, replaces enforceable claims with code, types, lints, or tests, deletes dead prose, and drops surviving text that fails blinded ablation. |
| [`/teach`](./skills/teach/SKILL.md) | you want to actually understand a change or subsystem, not just have it summarized. runs how + why and weaves one plain explanation, built up diagram by diagram. |
| [`/tdd`](./skills/tdd/SKILL.md) | you're fixing a bug and there's a cheap local test path. write the failing test first, then the fix. |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | you ran a benchmark or measured a speedup or regression. vets the number (limiter, tuning, errors, repeat runs, end-to-end relevance) before you report or act on it. |
| [`/no-comments`](./skills/no-comments/SKILL.md) | strip comments before review; spawns Comment Sicko, fixes accepted findings, offers encodings for claimed constraints. |
| [`/typescript-best-practices`](./skills/typescript-best-practices/SKILL.md) | you're reading or editing typescript. grounds the type-system-discipline principle in syntax. |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | no bundled playbook fits. designs a rigorous, auditable playbook for the task. |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | you want a reviewable decision trail. logs decisions to a tsv you can commit. |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.md) | your project has no scripted way to prove app behavior. generates a project-local verify skill with a feature map, for any language or platform. |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | your verify skill's feature map has drifted from the app. source wave + one live pass, at most one PR of proven corrections. |
| [`/create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | tests can't reach the case that breaks a race, retry, state machine, parser, or unsafe code. verifies one property with the tool that fits and generates a project-local skill to recheck it on every change. |
| [`/maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | code your formal verification covers has changed since it was last checked. updates the model, harness, or properties to match the code, reruns, and says whether each failure is drift in the verification or a bug in the code. |
| [`/statechart`](./skills/statechart/SKILL.md) | someone who owns the behavior or proof needs to see it, not read a spec. checks a tla+ model or a lean 4 proof, draws it as mermaid, marks each rule break or unproven gap, and gives the shortest path to each one. |
| [`/unslop`](./skills/unslop/SKILL.md) | you're cleaning up writing. removes AI tells. |
| [`/bro`](./skills/bro/SKILL.md) | you want the last message restated in plain human language, no jargon. |
| [`/technical-writing`](./skills/technical-writing/SKILL.md) | layered doc standard (Diátaxis + Google developer style + STE + Global English) for docs, RFCs, readmes, PR descriptions, commit messages. |

</details>



### examples

mostly i type [`/poteto-mode`](./skills/poteto-mode/SKILL.md) at the start of a task and let it route to a playbook. the other skills fire as the steps need them. a few i reach for directly.


<details>
<summary>all the examples</summary>

```
bug fix:           /poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even
                   when idle. repro first, then fix and verify.
perf:              /poteto-mode a big list takes a second or two to load even though we virtualize.
                   run a cpu trace and tell me why.
feature:           /poteto-mode build a small feature behind a feature flag. verify it really works.
prototype:         /poteto-mode build two prototypes of the markdown renderer so we can compare.
                   spawn an agent for each.
multi-phase:       /poteto-mode open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     /poteto-mode i'm going to bed. land the stack even if ci flakes. i want
                   everything merged by morning.
babysit:           /poteto-mode check on pr 123. anything outstanding?
visual parity:     /poteto-mode the row spacing is too tall when this flag is on. the second image
                   is correct. repro and fix until it matches.
figure it out:     /poteto-mode i'm stepping away. migrate every caller from the synchronous store
                   to the new async one, keeping behavior identical. i want to trust it was done
                   right when i'm back.
how:               /how do we cancel runs? do we have an n+1 when we look up every run to cancel?
why:               /why is this feature flag not on yet?
architect:         design this instrumentation to be high signal with no false positives. /architect
                   this first.
arena:             /arena take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
swarm:             /swarm check every package under packages/ against its check.sh. one worker per
                   package. one report.
interrogate:       /interrogate review this pr.
tdd:               /tdd implement
unslop:            can we unslop and tighten the new changes?
reflect:           /reflect that took too long. capture what we learned so the next run doesn't
                   repeat it.
correct:           /correct
no-prose:          /no-prose
show-me-your-work: /show-me-your-work keep a decision trail i can review when i'm back.
automate-me:       /automate-me
help:              /poteto-help which skill should i use to review this branch?
```

</details>

## the `poteto-agent` and Comment Sicko subagents

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) runs in the chat that receives it. that chat owns the playbook, the todo list, and every subagent spawn.

pstack also ships [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md) as the wrapper for delegates spawned during a run. it reads `poteto-mode` in full, including its inline principles index, before doing any work. substituting a general subagent skips that read and drifts. do not spawn `poteto-agent` to run the playbook itself.

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) and [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md) route through the same wrapper.

pstack also ships [Comment Sicko](./agents/comment-sicko.md), a read-only comment reviewer available as `subagent_type: "comment-sicko"`. usually invoke it through [`/no-comments`](./skills/no-comments/SKILL.md), not directly.

## principles

twenty-four short skills, one principle each. `poteto-mode` indexes them inline and reads that index at task start. the standalone files are there so other skills can reference a principle by name, and so the index can point at the full rule for each.

<details>
<summary>all twenty-four principles</summary>

| principle | group | rule |
|---|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | core | Bias toward deletion and the smallest change that solves the problem. |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | core | Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature work, asking what concurrent actors share. Get the data structures right so downstream code becomes obvious. |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | core | Redesign as if the requirement had been a foundational assumption from day one, instead of bolting it on. |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | core | Apply when two or more fixes that share one premise have failed the same gate. Write the premise down and test it directly before you write another fix that assumes it. |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | core | Remove dead weight, redundant validators, and stub references first, then build on the simpler base. |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | core | Count layers between question and answer, and hidden state in the reader's head; collapse one-caller wrappers and shrink mutable scope. |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | core | Apply during planned rewrites and migrations with explicit phase boundaries. Converge on the target architecture; don't preserve smooth intermediate states with throwaway compatibility code. |
| [experience-first](./skills/principle-experience-first/SKILL.md) | core | Choose user delight over implementation convenience; ship fewer polished features over more rough ones. |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | core | Build 2-3 competing prototypes and compare side by side before committing. |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | core | Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks. Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand. The tool is the artifact a reviewer can rerun. |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | architecture | Encode the domain in a structure instead of scattered conditionals. |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | architecture | Concentrate guards at system boundaries (CLI, config, network, external APIs); trust internal types and keep business logic in pure functions. |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | architecture | Make illegal states unrepresentable, brand semantic primitives, parse external data at boundaries, exhaust variants, derive from authoritative schemas. |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | architecture | Converge to the same end state regardless of partial prior runs. |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | architecture | Migrate callers and delete the old API in the same wave instead of preserving compatibility layers. |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | architecture | Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant. |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | verification | Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'. |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | verification | Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate. |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | verification | Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs. Break work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself to a reviewer. |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | verification | Apply when you write, change, or keep a test. Assert what the code's users can observe, so the test fails when that behavior breaks and keeps passing when only the internals change. |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | verification | Apply before you trust, report, or act on a number you measured: a speedup, a regression, a throughput, a latency, or an eval result. Find what limits it, and rule out that it measured something other than the work you think. |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | delegation | Route bulk to subagents; keep summaries in the main thread, not raw payloads. |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | delegation | Proceed, present the result, let the human course-correct after the fact; reserve confirmation for irreversible actions. |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | meta | Encode the rule as a lint, metadata flag, runtime check, or script instead of more text. |

</details>

## why are there no planning skills?

personally, i don't believe in planning. the best spec is code. if you do want to make a plan, [`/poteto-mode`](./skills/poteto-mode/SKILL.md) covers it, but it's not a default. 

## make it yours

`poteto-mode` is my style. you may not want exactly that.

type [`/automate-me`](./skills/automate-me/SKILL.md). it mines your recent transcripts, drafts a `<your-name>-mode` skill from how you've actually worked, and routes through pstack underneath. you keep pstack as the base and end up with your own routing skill alongside `poteto-mode`.

models are configurable too. type [`/setup-pstack`](./skills/setup-pstack/SKILL.md). it detects the models you have access to and writes a small settings file mapping each role (code, judgment, the review panels) to a model. every skill reads it and falls back to sensible defaults when the file is absent, so you override only what you want.

when a default changes, a rule written before the change still pins the old default until you run `/setup-pstack` again. that run replaces the old defaults it recognizes and keeps any other role whose model differs from the default. to drop a pin it does not recognize, delete that role's line or the file first.

## license

MIT
