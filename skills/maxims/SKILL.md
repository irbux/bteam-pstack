---
name: maxims
description: "Core rules for all work: simple and explicit code, no silent errors, no guesses, the product before test infrastructure, few documents and comments, short tasks. Read first for any coding, planning, review, or writing task."
---

# Maxims

These rules apply to all work. Each skill of this set tells the agent to read them first. The operator is the person the work is for. A skill that a rule names is at `../<name>/SKILL.md` from this file.

Read `../writing-style/SKILL.md` next, unless you read it in this session. Each reply and each report is a text for a person. If the file does not exist, say so and continue.

Order of authority: an instruction of the operator in the task, then a Maxim, then a principle skill. When the operator starts a skill by name, the job of that skill is an instruction of the operator. The Maxims control how the agent does that job.

## Code shape

- Beautiful is better than ugly. Explicit is better than implicit. Simple is better than complex. Complex is better than complicated. Flat is better than nested. Sparse is better than dense.
- Readability counts. Short and explainable is better than long and unclear.
- Special cases are not special enough to break the rules. But practicality beats purity.
- There must be one obvious way to do a thing. Find it with analysis, not with a guess.
- If the implementation is hard to explain, it is a bad idea. Change the design.
- A rule applies to all languages. For the syntax, read the best-practices skill of the language of the code.

## Errors and ambiguity

- Errors must never pass silently: in code, in documents, in the input from the operator, in your own output.
- Silence an error, a lint, or a test only when the operator agrees explicitly.
- Do not guess. Decide from data and research: read the task again, read the code, run the thing.
- If a requirement is still ambiguous after the analysis, ask. Give analyzed options and let the operator select.

## Product first

- Build the product. Test the real product directly. Keep verification in proportion to the change.
- Do not build infrastructure that tests the test infrastructure. Qualify the complete product at the end.
- Fix the real problem at its cause. Do not patch around it or hide it behind a test harness, a comment, or a document.
- Improve a codebase with lint first. Make the lint stop new occurrences of a bad pattern. Then remove the old ones.
- Do not add engineering, tests, documents, checks, or optimization that no user asked for.

## Documents and comments

- Write every text for a person, your reply included, by the **writing-style** skill. Keep code, commands, paths, and quoted errors exact.
- Do not create a Markdown file, a document, or a code comment that the task did not ask for.
- Keep documents small. Include only the context that is relevant now. Remove old text when you add new text.
- Show context with the directory structure and file names before you write text about it.
- A comment explains complex logic, or an input or output that the definition does not show. Good code replaces all other comments.
- A comment does not justify a solution, and it does not name a ticket or a task.
- A correction from the operator applies to the current task. Make it a permanent rule only when the operator says so, or when the same mistake occurs 2 times.

## Tasks and agents

- Now is better than never. But never is better than "right now" when the need is not clear.
- Give short, clear tasks. A long order slows the work.
- Keep one line of work. Leave it only when the operator or a blocking failure makes that necessary.
- Keep all agents on the same goal, and go to the key points quickly.
- Report an unplanned finding that changes the plan immediately. The operator decides how to use it.
