# Syncing this fork

This repository is a fork of [`backnotprop/pstack`](https://github.com/backnotprop/pstack). That repository mirrors [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack). The fork merges only from the `main` branch of `backnotprop/pstack`.

The fork changes what skills tell the agent, so the mirror's rule "carry only bug fixes" does not apply here. Two rules apply instead:

- Each change of the fork must be in the list "What this fork changes" in `README.md`.
- Prefer a new file or a new line to an edit of an upstream line. Each edit of an upstream line can cause a conflict at the next merge.

## Setup

Do this one time in each clone:

```bash
git remote add backnotprop https://github.com/backnotprop/pstack.git
git config merge.ours.driver true
```

The second command lets `.gitattributes` keep the fork version of `MIRROR.md` and `SYNC-LOG.md` in each merge. Without it, Git reports a conflict in these 2 files. Then run `git checkout --ours MIRROR.md SYNC-LOG.md`.

## Steps

1. Get the upstream changes and see if there is something to merge:

   ```bash
   git fetch backnotprop
   git diff --stat main...backnotprop/main -- . ':!SYNC-LOG.md'
   ```

   If the second command prints nothing, upstream has no change. Stop.

2. Merge:

   ```bash
   git switch main
   git merge backnotprop/main
   ```

3. Solve each conflict with the rule for its file class:

   | File class | Files | On conflict |
   | --- | --- | --- |
   | Fork files | `MIRROR.md`, `SYNC-LOG.md`, the `fork` block of `README.md`, and the skills that the fork added | Keep the fork version. |
   | Deleted in the fork | `skills/make-bot-ui/`, `skills/ketchup-video/`, `automations/`, `.cursor-plugin/` | Delete again with `git rm`. Remove each new reference that upstream added. |
   | Cursor text removed in the fork | Each file that named a Cursor tool, field, path, model name, or feature. The list "What this fork changes" in `README.md` names the classes. | Take the new upstream meaning, then remove the Cursor part again. |
   | Upstream files with fork edits | The files in the list "What this fork changes" in `README.md` | Take the new upstream meaning. Then apply the fork edit again. |
   | The Maxims line | The line above the title of each `skills/*/SKILL.md` | Take the upstream text. Then add the line again between the frontmatter and the title. |
   | Generated files | `skills/*/agents/openai.yaml`, `skills/no-comments/references/comment-sicko.md` | Do not merge by hand. Step 4 writes them again. |

4. Run the checks:

   ```bash
   cp agents/comment-sicko.md skills/no-comments/references/comment-sicko.md
   python3 mirror-assets/codex-policy.py
   grep -rnE 'make-bot-ui|ketchup-video' skills docs agents
   grep -L -F '../maxims/SKILL.md' skills/*/SKILL.md
   git diff ORIG_HEAD HEAD -- skills agents docs | grep -nE '^\+.*(eslint|@ts-|prettier|TypeScript|Claude Code|Codex|OpenCode|[Cc]ursor|\.mdc|AskQuestion|generalPurpose|claude-(opus|fable|sonnet|haiku)-[0-9]|(x?high|medium|low)-fast|gemini-[0-9a-z-]+-(x?high|medium|low)|grok-)'
   ```

   The third command must print nothing.

   The fourth command must print only `skills/maxims/SKILL.md`. Each other file that it prints is a new upstream skill with no Maxims line. Copy the line from `skills/how/SKILL.md` and put it between the frontmatter and the title. Upstream does not change titles, so the line does not conflict there.

   Each line from the fifth command is new upstream text. Examine it for these 3 problems:

   - Text that names only JavaScript or TypeScript. Make it neutral, or name Python and Rust too.
   - A list that names harnesses one by one. Make sure that each harness that the fork supports can follow it.
   - Text that only a Cursor user can act on, or a model name in the Cursor format. Use the general term or the `<model> <effort>` form, as in the list "What this fork changes" in `README.md`.

5. Add a row to the top of `SYNC-LOG.md`. Add a row only when the merge changes a file other than `SYNC-LOG.md`, or when a conflict needs a decision.

6. Push:

   ```bash
   git push origin main
   ```
