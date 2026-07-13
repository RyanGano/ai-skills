---
name: jira-bug-investigate
description: Pick the next uninvestigated Jira bug in a project, investigate it with a plan-mode agent sized to the bug's difficulty, attach a markdown investigation report to the issue, and label it `ai-investigated`. Use when the user asks to "investigate the next bug", "triage Jira bugs", "plan a fix for a Jira bug", or runs it under /loop to work through a bug backlog. Requires the Atlassian Rovo MCP tools for reading and editing Jira issues.
---

# Jira Bug Investigation

Investigate one not-yet-investigated Jira bug end-to-end: read it, plan a fix (without
implementing it), report the findings back onto the issue, and mark it investigated.

## Inputs

- **Project key** — taken from the invocation arguments (e.g. `/jira-bug-investigate FEAT`).
  Default to `FEAT` if none is given.
- **Repos** — the investigator may need one or more local repositories. Use whatever repos are
  available in or near the current workspace; if the bug clearly concerns code you don't have
  locally, say so in the report rather than guessing.

## Prerequisites

The Atlassian Rovo MCP tools must be connected (tools for searching, reading, commenting on,
and editing Jira issues — names vary slightly by version; use ToolSearch to find and load
them). If they are not available or not authenticated, stop and tell the user how to connect
them; do not simulate Jira access.

## Step 1 — Find the next uninvestigated bug

Search the project with JQL. A bug counts as *investigated* when it carries the label
`ai-investigated`.

```
project = <KEY> AND issuetype = Bug
  AND statusCategory != Done
  AND (labels IS EMPTY OR labels NOT IN ("ai-investigated"))
ORDER BY priority DESC, created ASC
```

Take the first result. If there are none, report that the backlog is fully investigated and
stop (under /loop, sleep and re-check per the loop's cadence).

Read the full issue: summary, description, comments, linked issues, affected
version/components, and any attachments the tools expose. This context feeds both the
difficulty assessment and the investigator's prompt.

## Step 2 — Assess difficulty and choose the investigator model

Judge difficulty from the issue content before spinning anything up:

- **Simple** — likely a localized change in one repo: string/copy changes, color or styling
  tweaks, an off-by-one, a missing null check, a config value. → investigator runs on
  **Sonnet**.
- **Complex** — root cause unclear, likely cross-cutting, touches several services/repos,
  concurrency, data migration, or anything where the report will need architectural judgment.
  → investigator runs on **Opus**.

When unsure, choose Opus. Record the chosen difficulty (Simple/Complex) — it goes in the
report and the Jira comment.

## Step 3 — Investigate (plan mode, read-only)

Spin up a **Plan** agent (read-only architect agent) with the chosen `model`, giving it:

- The full issue text (key, summary, description, relevant comments).
- The paths of the repos it should look at.
- Instructions to: locate the root cause, identify the exact files/functions involved, and
  produce a step-by-step fix plan with risks and a test strategy. It must **not** make any
  edits.

If the bug spans multiple repos or independent areas, use `/orchestrate` (if available) to
fan out one sub-investigator per repo/area and merge their findings; otherwise run additional
Plan agents yourself, one per area, and synthesize the results. Keep every investigator
read-only.

## Step 4 — Write the report and post it to the issue

Write the findings to `<ISSUE-KEY>-investigation.md` in the scratchpad directory, structured
as:

```markdown
# <ISSUE-KEY>: <summary>

**Difficulty:** Simple | Complex
**Confidence:** High | Medium | Low
**Outcome:** Fix identified | Inconclusive

## Problem
<restatement of the bug in code terms>

## Root cause
<what's actually wrong, with file/line references>

## Proposed fix
<step-by-step plan, per repo if multiple>

## Risks & side effects

## Suggested tests
```

Attach the report to the Jira issue if the available tools support attachments. Then add a
comment containing:

- A 2–3 sentence description of the root cause.
- The difficulty rating.
- A pointer to the attached report — or, if attachments aren't supported by the tools, the
  full report body inline in the comment.

**If the investigation is inconclusive** — no root cause found, or no viable fix identified —
still write the report and post the comment. State plainly that the investigation did not
find a fix, summarize what was ruled out and where the investigation dead-ended, and note
what additional information (repro steps, logs, access to another repo) would help. The
issue still gets labeled in Step 5: the investigation happened, even if it didn't produce a
fix plan, and it shouldn't be endlessly re-picked.

## Step 5 — Label the issue

Add the label `ai-investigated` to the issue (preserve existing labels — add, don't replace).
Do this **only after** the comment is successfully posted, so a failed run leaves the bug
eligible for retry.

## Wrap-up

Report to the user: the issue key and title, the difficulty rating, a one-line root-cause
summary, and a link to the issue. If invoked under /loop or asked to continue, go back to
Step 1 for the next bug.

## Guardrails

- Never edit code, transition issue status, or change assignees — this skill investigates and
  plans only.
- Never label an issue `ai-investigated` unless the report comment was actually posted.
- If Jira writes fail (comment or label), surface the error to the user instead of silently
  moving on.
