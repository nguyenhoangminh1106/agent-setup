---
name: review-flow
description: |
  Builds a newcomer-friendly guided walkthrough of the current LOCAL git changes,
  tracing execution flow file to file (entry point first) and explaining each
  file's role, what changed and why. Read-only. Use when the user asks to
  "walk me through my changes", "review my local changes as a flow",
  "explain this diff for a newcomer" or "make a review walkthrough".
  Do NOT use for one-line non-technical summaries (use summarize-changes),
  bug-hunting code review, or PR descriptions (use pr-description).
metadata:
  category: productivity
  icon: BranchFork
---

## Overview
Turns the uncommitted/staged changes in a git repository into a guided tour: it finds where execution
starts, follows the calls through the changed files in runtime order, and explains each stop so someone
new to the codebase understands both the code and the change. It never edits code.

## When to Use
- "Walk me through my changes" / "walk a newcomer through this diff"
- "Review my local changes as a flow"
- "Explain this diff for someone new to the codebase"
- "Make a review walkthrough" (optionally "…as a file")

## When NOT to Use
- Plain, short summaries for non-technical readers — use [summarize-changes](../summarize-changes/SKILL.md)
- Bug-hunting / correctness code review — use a code-review agent or ask for a review
- Writing a PR description — use [pr-description](../pr-description/SKILL.md)
- Explaining a committed feature, branch or PR as a whole with UI test steps — use [feature-summary](../feature-summary/SKILL.md)

## Quick Start
```
User: "Walk me through my changes"
1. Apply current-work with a local-only target, or reuse its still-current scope result
2. Read changed files + surrounding code (view, grep)
3. Find entry point(s), trace calls → execution order
4. Write the 7-section walkthrough in chat (markdown)
```

## Core Instructions

### Step 1: Establish local scope (read-only)
Apply [current-work](../current-work/SKILL.md) with an explicit local-only target:
staged, unstaged and relevant untracked changes in the current checkout.
Reuse its scope result when the target and repository state still match; refresh
it if either changed. If reusing a broader result, select only its local changes.

`current-work` owns Git evidence collection, feature grouping, baseline selection
and uncertainty handling. Committed changes and unchanged dependencies may explain
the local work, but are context only, not additional walkthrough changes.
Do not repeat completed discovery or expand to the whole branch or repository.
If there are no local changes in scope, say so and stop.
If the selected diff is huge (>~40 files), ask which area to walk through first.

Use the selected paths, hunks and flow owners for the steps below. Read any
remaining changed files, including relevant untracked files, plus enough callers,
callees, interfaces and DI registration to explain the flow. Keep unrelated
changes excluded and preserve separate feature groups from the scope result.

### Step 2: Find entry points and trace the flow
1. Among changed code, identify entry point(s): controller/route, handler, CLI command, event listener,
   scheduled job, message consumer, UI event handler.
2. Trace calls from each entry point through the changed files (grep for call sites and definitions)
   to build the execution order. Unchanged files on the path may appear as brief pass-through stops.
3. If changes touch several independent paths, produce **one walkthrough per path** (Goal through Step-by-step
   repeated per path; shared sections once at the end).
4. Changed files not on any main path go to **Supporting changes**.

### Step 3: Write the walkthrough
Use exactly these sections, in this order:

1. **Goal** — 2–3 plain sentences: the problem solved and what behaves differently now.
2. **Quick map** — table `File | Its role in the codebase | Change` (New / Modified / Deleted).
3. **Flow diagram** — a simple ASCII arrow chain, e.g.
   `Request → OrderController.Create() → RouteService.Apply() [CHANGED] → RetryPolicy.Execute() [NEW FILE] → PushClient.Send()`
   marking where the main changes are and which files are new.
4. **Step-by-step walkthrough** — one section per stop, in execution order, each with:
   - **Role** — what this file/function does in general
   - **What changed**
   - **Why** — the reason, inferred from code/names/comments; mark inferences
   - **Snippet** — diff excerpt, ≤10–15 lines, only the relevant lines
   - **Location** — file + function + line range
   - **Hands off to → Step N** (or "End of flow")
5. **Supporting changes** — config, DI wiring/registration, migrations, tests and what they cover.
6. **Things to look at closely** — risks, edge cases, behaviour changes, open questions.
7. **Glossary** — team/domain-specific terms used above, one line each.

### Format reference (one compact step)
````markdown
### Step 3 — `RouteService.Apply()`
**Role:** Applies a computed route to the device by pushing it to the routing backend.
**What changed:** The push call is now wrapped in `RetryPolicy` (3 attempts, exponential backoff).
**Why:** Transient backend timeouts previously failed the whole request; retries absorb them.
(Inferred from the new `TimeoutException` handling — confirm with the author.)
```diff
-  await _pushClient.SendAsync(route);
+  await _retryPolicy.ExecuteAsync(
+      () => _pushClient.SendAsync(route));
```
**Location:** `src/Routing/RouteService.cs` › `Apply()` › lines 42–51
**Hands off to → Step 4** (`RetryPolicy.ExecuteAsync()`)
````

### Step 4: Deliver
- **Default:** answer in chat as markdown.
- **If the user asks for a file:** save the walkthrough as `REVIEW_WALKTHROUGH.md` in the output folder
  (write to `working/`, then publish to `output/`), and give a short summary in chat.

## Writing Rules
- Follow **runtime order**, never alphabetical or diff order.
- Explain a file's general purpose **before** its change.
- Always explain **why**, not just what.
- Link every step to the next ("Hands off to → Step N").
- Plain language; define jargon on first use and add it to the Glossary.
- Keep snippets short — only lines that matter.
- Ground every claim in the actual code; never invent behaviour. Mark uncertainty explicitly
  ("Inferred:", "Unclear:", "Not verified:").

## Output
Markdown with the 7 sections above; a typical walkthrough is 1–3 screens per path.

## Guardrails
- **Read-only:** never modify, stage, commit, stash, reset or checkout anything; only read git state and files.
- Never fabricate call paths — if a link between files cannot be found, say so and list the file under
  Supporting changes or Open questions.
- Do not include secrets from diffs (keys, tokens, connection strings) in snippets; redact them.
- If not inside a git repository or there are no local changes, say so and stop.
