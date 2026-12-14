---
name: principle-build-the-lever
description: "Apply to work that repeats, or to a check a reviewer must rerun: edits, migrations, analyses, checks. Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand. The tool is the artifact a reviewer can rerun."
disable-model-invocation: true
---

Read the **maxims** skill (`../maxims/SKILL.md`) before you start, unless you read it in this session. Its rules apply to this work and to each subagent that this skill starts. If the file does not exist, say so and continue.

# Build the Lever

When the work repeats, or a reviewer must rerun the check, build the tool that does it (a codemod, script, generator, or rerunnable check) instead of doing it by hand. Skip the tool for a few obvious edits, and for one-time work that is faster by hand.

- Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. Make it safe to rerun.
- A deterministic tool beats fan-out. When you do fan out, write the recipe, the verification contract, and the fences as one skill the delegates read and cannot edit.
- Applying this produces a file. No script, codemod, generator, or delegate skill in the diff means you didn't apply it. Commit it when the work outlives the session.
- Build the smallest script that does or proves the job, never a framework.
- The tool serves the product. Do not write tests or more tools for the tool itself.
