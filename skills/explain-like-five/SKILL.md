---
name: explain-like-five
description: Explain technical concepts, code, diffs, or PRs in plain language. Use for "explain like I'm five", "ELI5", beginner-friendly examples, or line-by-line walkthroughs in chat.
---

# Explain like I'm five

Answer only in chat. Never edit files or create a report. Use short sentences,
not baby talk. Explain unfamiliar terms when you first need them.

## Technical concepts

For a general question, answer directly without looking for a code change.
If the user asks how a concept works in their code, explain the idea first,
then show where it happens in the relevant code.

1. Say what it does and why someone would use it in one plain sentence.
2. Walk through one concrete example from start to finish. For a comparison,
   show how each option handles the same situation.
3. If an analogy helps, connect it back to the real mechanism. Use a tiny
   arrow diagram when the order of events is hard to follow.
4. Mention a practical limit if leaving it out would give the wrong idea.
   Stop once the question is answered.

### Example: What is a cache?

A cache keeps a copy of something so you can get it faster next time.

The first time you open a weather app, it asks a server for the forecast
and saves a copy on your phone. Open it again a minute later and the app
can show that copy without waiting for the server.

The catch: if the forecast changed, you'll see the old one until the app
refreshes its copy.

## Code and change walkthroughs

Read the requested code and its context first. Don't guess at missing code or intent.

For "my changes" or a named feature, fix, branch, PR, commit, or range, use
[current-work](../current-work/SKILL.md) to identify the relevant changes.
Reuse an existing scope if the target and repository state still match.
For a standalone snippet or supplied diff, explain only what was provided.

1. Start with one sentence about what the code does or what changes for the user.
2. Walk through each added and removed line in order, citing the file and
   line number. For a snippet, use its line order. Say what each line does
   and why it matters. Pair replacements as **before -> after**.
3. Use a tiny arrow diagram or everyday example only when it saves words.
4. End with one concrete thing to check and the expected result.

For a large diff, use small sections by file. Group identical edits by line number
without skipping distinct behavior. Don't paste the whole diff back.

### Example: What changed in the age check?

Five-year-olds can now join the ride.

- `ride.ts:8` - `age > 5` meant older than five. `age >= 5` includes five too.
- `ride.ts:9` - `showTicket()` displays the ticket when that rule passes.

**Check:** A child aged 5 gets a ticket. A child aged 4 still doesn't.