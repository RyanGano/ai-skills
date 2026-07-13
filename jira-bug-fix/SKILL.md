---
name: jira-bug-fix
description: Pick the next human-approved Jira bug in a project, fix it with an agent sized to the bug's difficulty using the investigation plan attached to the issue, push the fix to GitHub as a Draft PR, and label the issue `ai-fixed` with a comment linking the PR. Use when the user asks to "fix the next bug", "work the approved bug queue", "fix Jira bugs", or runs it under /loop to work through approved bugs. Requires the Atlassian Rovo MCP tools for reading and editing Jira issues.
---

# Jira Bug Fix

Fix one approved Jira bug end-to-end: read the issue and its attached fix plan, implement the
fix with an appropriately sized agent, verify it, push it as a Draft PR, and report back on
the issue.

This is the implementation counterpart to `jira-bug-investigate`, which produces the plan
this skill consumes.

## Inputs

- **Project key** — taken from the invocation arguments (e.g. `/jira-bug-fix FEAT`).
  Default to `FEAT` if none is given.
- **Repos** — the fixer may need one or more local repositories. Use whatever repos are
  available in or near the current workspace. If the plan references a repo you don't have
  locally, stop and tell the user rather than guessing — do not partially fix a
  multi-repo bug.

## Prerequisites

- The Atlassian Rovo MCP tools must be connected (tools for searching, reading, commenting
  on, and editing Jira issues — names vary slightly by version; use ToolSearch to find and
  load them). If they are not available or not authenticated, stop and tell the user how to
  connect them; do not simulate Jira access.
- The `gh` CLI (or equivalent GitHub tooling) must be authenticated for pushing branches and
  opening PRs on github.com.

## Step 1 — Find the next approved, unfixed bug

Search the project with JQL. A bug is eligible when a human has approved the fix plan
(label `human-approved`) and no fix has been produced yet (no `ai-fixed` label).

```
project = <KEY> AND issuetype = Bug
  AND statusCategory != Done
  AND labels = "human-approved"
  AND labels NOT IN ("ai-fixed", "ai-fix-blocked")
ORDER BY priority DESC, created ASC
```

(`ai-fix-blocked` marks bugs this skill already attempted and could not fix — see Steps 2
and 5. A human removes the label to re-queue the bug after resolving the blocker.)

Take the first result. If there are none, report that there are no approved bugs waiting for
a fix and stop (under /loop, sleep and re-check per the loop's cadence).

Read the full issue: summary, description, comments, linked issues, and attachments.

## Step 2 — Retrieve the fix plan

The issue should have a markdown fix plan attached (typically
`<ISSUE-KEY>-investigation.md`, produced by `jira-bug-investigate`). Download it to the
scratchpad directory and read it in full — it drives the implementation.

If the tools can't retrieve attachments, look for the plan inline in the issue comments.
If no plan can be found at all, post a comment on the issue saying the fix was skipped
because no plan was attached, add the label `ai-fix-blocked` (so the issue is excluded from
future searches instead of being retried forever), and move on (or stop, if not looping).
Do **not** label it `ai-fixed`. A human re-queues the bug by attaching a plan and removing
the `ai-fix-blocked` label. This skill implements approved plans; it does not invent them.

## Step 3 — Assess difficulty and choose the fixer model

Use the difficulty rating recorded in the plan when present; otherwise judge from the issue
and plan content:

- **Simple** — a localized change in one repo: string/copy changes, color or styling tweaks,
  an off-by-one, a missing null check, a config value. → fixer runs on **Sonnet**.
- **Complex** — cross-cutting, touches several services/repos, concurrency, data migration,
  or anything requiring architectural judgment. → fixer runs on **Opus**.

When unsure, choose Opus.

## Step 4 — Implement the fix

Spin up a fixer agent with the chosen `model`, giving it:

- The full issue text (key, summary, description, relevant comments).
- The full plan file contents.
- The paths of the repos it should work in.
- The branch, commit, and PR requirements from Step 5 below.

Instruct it to follow the attached plan; if the plan turns out to be wrong or infeasible, it
should stop and report back rather than improvising a different fix.

If the fix spans multiple repos or independent areas, use `/orchestrate` (if available) to
fan out one sub-fixer per repo and coordinate their work; otherwise run additional fixer
agents yourself, one per repo. Each repo gets its own branch and PR (Step 5), and the Jira
comment (Step 6) links all of them.

Style rules for the fixer:

- Match the surrounding code's conventions — naming, formatting, idiom.
- Any code comments must follow the comment style of the file they're in, and be limited to
  what the plan or code genuinely needs.

## Step 5 — Verify, commit, push, and open a Draft PR

In each affected repo:

1. **Build** the project using its standard build command.
2. **Test** — run the relevant test suite; add or update tests where the plan calls for them.
3. **Verify** the fix end-to-end where possible (run the app, exercise the affected flow).
   If direct verification isn't possible, say so explicitly in the PR description.
4. **Commit** on a new branch (e.g. `[UserName]/<ISSUE-KEY>-<short-slug>`), never on the default
   branch. The summary line of each commit must match the existing commit style and end with the case ID, e.g.:

   ```
   Correct null handling in invoice totals (FEAT-123)
   ```

5. **Push** the branch to the repo's github.com remote.
6. **Open a Draft PR** targeting the default branch. The PR description should state the
   issue key, summarize the fix per the plan, and report build/test/verification results
   honestly — including anything that could not be verified.

Do not merge anything; the PR stays a draft for human review. If the build or tests fail and
the fixer cannot get them green, do not push broken work as a fix — post a comment on the
issue describing what was attempted and what failed, add the label `ai-fix-blocked` so the
bug isn't retried on the next pass, and surface it to the user. A human removes the label to
re-queue the bug once the blocker is addressed.

## Step 6 — Comment and label the issue

Add a comment to the Jira issue containing:

- A 2–3 sentence summary of the fix.
- Link(s) to the Draft PR(s) — one per repo touched.
- Build/test/verification status.

Then add the label `ai-fixed` (preserve existing labels — add, don't replace). Do this
**only after** the PR(s) exist and have a successful build/test/verification and the comment is successfully posted, so a failed run leaves the bug eligible for retry.

## Wrap-up

Report to the user: the issue key and title, a one-line summary of the fix, the Draft PR
link(s), and verification status. If invoked under /loop or asked to continue, go back to
Step 1 for the next bug.

## Guardrails

- Only work bugs labeled `human-approved`; never fix an issue whose plan hasn't been
  approved by a human.
- Follow the attached plan; if it's infeasible, report back instead of improvising.
- Never commit to a default branch, never merge a PR, and never open a PR as ready-for-review
  — drafts only.
- Never label an issue `ai-fixed` unless the Draft PR exists and the comment linking it was
  actually posted.
- When a bug can't be fixed (no plan, or build/tests can't be made green), label it
  `ai-fix-blocked` with an explanatory comment so it isn't picked up again — never leave a
  failed bug in a state where the loop will retry it indefinitely.
- Never transition issue status or change assignees.
- If Jira or GitHub writes fail, surface the error to the user instead of silently moving on.
