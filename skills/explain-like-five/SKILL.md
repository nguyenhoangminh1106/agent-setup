---
name: explain-like-five
description: Explain code, a diff, or a PR in simple words for review. Use for "explain like I'm five", "ELI5", or a beginner-friendly line-by-line walkthrough in chat.
---

# Explain like I'm five

Answer only in chat. Never edit files or create a report. Read the requested
code and its context first. Don't guess at missing code or intent.

For "my changes" or a named feature, fix, branch, PR, commit, or range, use
[current-work](../current-work/SKILL.md) to identify the relevant changes.
Reuse an existing scope if the target and repository state still match.
For a standalone snippet or supplied diff, explain only what was provided.

1. Start with one sentence about what changes for the person using it.
2. Walk through each added and removed line in order, citing the file and
   line number. For a snippet, use its line order. Say what each line does
   and why it matters. Pair replacements as **before -> after**.
3. Use a tiny arrow diagram or everyday example only when it saves words.
4. End with one concrete thing to check and the expected result.

Use short sentences, not baby talk. Explain unfamiliar terms once. For a
large diff, use small sections by file. Group identical edits by line number
without skipping distinct behavior. Don't paste the whole diff back.

## Example

Five-year-olds can now join the ride.

- `ride.ts:8` - `age > 5` meant older than five. `age >= 5` includes five too.
- `ride.ts:9` - `showTicket()` displays the ticket when that rule passes.

**Check:** A child aged 5 gets a ticket. A child aged 4 still doesn't.