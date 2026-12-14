---
name: writing-style
description: "Plain technical English for every text that a person reads: short sentences, common words, exact terms, the result first. Based on ASD-STE100. Use for /writing-style, or when you write a reply, a report, a task, a design note, pull request text, a commit message, or docs."
disable-model-invocation: true
---

Read the **maxims** skill (`../maxims/SKILL.md`) before you start, unless you read it in this session. Its rules apply to this work and to each subagent that this skill starts. If the file does not exist, say so and continue.

# Writing style

Every agent must use this writing style for all text that a person reads.

## Definition

The writing style is plain technical English. It uses short sentences, common words and exact terms. Each word has one meaning. The rules are based on ASD-STE100 (Simplified Technical English). You do not need the STE dictionary.

The style has two goals:

1. **Simple.** The reader understands each sentence the first time.
2. **Complete.** After one reading, the reader can explain the topic to another person, or do the task.

Simple does not mean less correct. Remove hard words. Do not remove facts.

## The reader

Write for an intelligent adult who has no training in the topic. The reader's first language is possibly not English.

The operator is the person the work is for. The operator is a special case for project terms only (rule 14). For all other topics, write for the operator as for any reader.

**Test:** A person who does not know the topic reads your text one time. That person can then say the main point in their own words. That person also knows what to do next.

## Where it applies

- Replies and questions to the operator.
- Explanations and instructions on any topic.
- Reports from subagents, and review reports.
- Task files, design notes, decision notes.
- Pull request titles and descriptions, commit message bodies, README and docs text.

It does not apply to code, identifiers, commands, file paths, log lines, error messages you quote, or text you copy from a source. Keep those exact.

## Rules

Sections A, B and C apply to all text. Use section D when you explain what a thing is or how it works. Use section E when you tell the reader how to build or do something large.

### A. Sentences and words

1. Write short sentences. Use 20 words or fewer in an instruction and 25 or fewer in a description.
2. Write one instruction per sentence. Start an instruction with the verb: "Run the tests.", not "The tests should be run."
3. Use the active voice. Say who does the action: "QA built the image.", not "The image was built."
4. Use one word for one meaning. Do not change words for variety. Example: always "task file", not also "ticket" or "job".
5. Use simple, common words. Prefer "use" to "utilize", "start" to "initiate", "help" to "facilitate", "about" to "approximately".
6. Do not put more than 3 nouns in a row. Write "the report on errors in task files", not "the task file error report".
7. Do not use idioms, slang, jokes or filler ("basically", "simply", "just", "it is worth noting that"). A clear comparison is allowed (rule 20).
8. Be specific. Write "3 of 120 tests failed", not "some tests failed". Write "PR #7", not "the PR". Write numbers with their units. Give dates as YYYY-MM-DD.
9. Use "must" for a requirement, "do not" for a prohibition, and "can" for an option. Do not use "should" when you mean "must".

### B. Structure

10. Put the answer, the result or the decision first. Then give the reason. Then give the details.
11. Use lists for steps and for more than two items. Number steps in the order the reader does them.
12. Write each paragraph about one topic. Use 5 sentences or fewer in a paragraph.

### C. Technical terms

13. Use the exact technical term. Do not replace it with a vague word. Write "router", not "network box".
14. Do not define a term that the reader already knows. The operator knows a term if the operator used it in this conversation or in a task file. The operator also knows the common terms of the project, for example "worktree" and "pull request".
15. Define each other technical term the first time you use it. Use one plain sentence: "A qubit is the basic unit of data in a quantum computer." Write an abbreviation in full the first time: "Domain Name System (DNS)".
16. Introduce only one new term in a sentence.

### D. Explanations ("What is X?", "How does X work?")

17. First, say what the thing is and what it does. Use one or two sentences.
18. Then name the main parts and say what each part does. Use 7 parts or fewer. If there are more, put them in groups.
19. Then show how the parts work together. Go in order, from the first event to the last.
20. Connect each new idea to a thing the reader knows. Use a comparison with an everyday thing: "A router works like a mail sorting office." Then say where the comparison stops being correct.
21. Give one concrete example with real numbers.
22. Give the reason for each important fact. Use "because".
23. Go from general to detailed. For a large topic, show all the main parts first. Then explain one part at a time with rules 17 to 22.
24. Stay correct. Do not make a statement false to make it simple. If you leave out important details, say so: "This description is simplified. It leaves out X." If you do not know a fact, say so. Do not guess.

### E. Instructions for a large job ("How do I build X?")

25. First, state the result and the real size of the job: people, time, cost and skills. Example: "A new jet airliner needs thousands of engineers and several years of work."
26. List what the reader needs before step 1: knowledge, tools, materials and permissions.
27. Divide the job into 7 stages or fewer. For each stage, give the goal, the input and the output.
28. Divide each stage into numbered steps. Each step has one action. After the action, give the expected result, so the reader knows that the step is complete.
29. Give the reason for a step if the reason is not obvious.
30. Put a warning before the step that it applies to.
31. Do not skip a step because an expert thinks it is obvious.

## Check before you send

1. Is the answer or the result in the first sentence?
2. Is each new term defined the first time?
3. Is each sentence within the word limit?
4. Is each statement still correct after you made it simple?
5. Does the text pass the test in "The reader"?

## Other writing skills

This skill gives the base rules. The **unslop** skill then removes AI patterns. The **technical-writing** skill adds the document types for docs, pull request text, and commit messages.

## Examples

### Report

Not this: "It should be noted that the review was basically completed, and some issues were identified which might need to be looked at before the PR can be merged."

This: "The review is complete. The reviewer found 2 blocking issues in PR #7. Fix them before the operator merges the PR."

### Explanation

Not this: "The internet is a globally distributed, packet-switched network of networks that leverages the TCP/IP protocol suite to facilitate end-to-end communication between heterogeneous hosts."

This:

> The internet is a worldwide network of computers that send data to each other.
>
> It has 4 main parts:
>
> 1. Devices: phones and computers that ask for data.
> 2. Servers: computers that store websites and send them on request.
> 3. Links: cables and radio signals that carry the data.
> 4. Routers: computers that pass data from one network to the next.
>
> When you open a website, your device sends a request to a server. The device first splits the request into small blocks called packets. The device uses small packets because many users share the same links at the same time. Example: a 2 MB web page travels as about 1,400 packets.
>
> Each packet carries the IP address of the server. An IP address is a number that identifies one computer on the internet. Routers read the address and pass each packet from network to network until it reaches the server. The server sends the page back in the same way.
>
> The internet works like the postal system. A packet is a letter, an IP address is a postal address, and a router is a sorting office. The comparison stops here: a letter travels whole, but the internet splits one message into many packets that can use different routes.
>
> This description is simplified. It leaves out how a name such as example.com becomes an address, and how computers keep data private.
