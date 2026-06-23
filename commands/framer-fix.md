---
description: Apply framer-audit fixes for ONE area, in its own session, reading from REPORT.md
---

Apply the audit fixes for a single area of the active Framer project. The area name is
in `$ARGUMENTS` — one of: **Styles**, **Structure**, **Responsive**, **Content & SEO**,
**CMS**, **Accessibility & links**.

**Get the project from CLAUDE.md first.** Read CLAUDE.md (and `projects.md` if it points
there) for the active project's **name**, **project ID**, and **session URL**. Use those
in place of `<projectId>` and `<project URL>` below. If CLAUDE.md names no active project,
ask the user which one and stop.

This command exists so each fix run starts in a fresh context hydrated from the latest
audit report, not from a whole audit. Do exactly one area per run.

## 0 — Load the work

Reports are named `framer-audit/REPORT-<project-slug>-<YYYY-MM-DD>.md`. Pick the most
recent one (`ls framer-audit/REPORT-*.md | sort | tail -1`) and read it. Take only the `## <area>` section matching `$ARGUMENTS`. The unchecked
`- [ ]` items there are your work list.

- If no matching report file exists → tell the user to run `/framer-audit` first. Stop.
- If `$ARGUMENTS` is empty or matches no heading → list the area headings found in the
  report and ask which one. Stop.
- If every item in the section is already `- [x]` → say the area is done. Stop.

## 1 — Connect (no MCP)

This project is driven through the **framer skill agent CLI**, not the Framer MCP.
1. Run `npx @framer/agent@latest setup` and let it finish.
2. Load the `framer` skill, then `npx @framer/agent@latest session new "<project URL>"` (retry once on "Vekter not ready" — the project must be open in Framer). Note the session id.
3. Load the project skill `framer-project-<projectId>`.

A live session id is the precondition for every edit below.

## 2 — Fix sequentially

Work the items **one at a time**, Critical → High → Nice-to-have. Every write hits the
same live project, so never parallelize. Apply edits through the one session
(`framer.agent.applyChanges`, then `framer.agent.reviewChanges`).

Follow the global rules in CLAUDE.md: color tokens only (no inline hex), every text node
mapped to a text style, the project spacing scale. Re-confirm before any deletion (the
agent cannot delete pages — those are removed in the editor by the user).

**Never delete (skip the item, note why):**
- **Custom/uploaded fonts** — leave them alone even if flagged unused.
- **Elements positioned outside a frame / free on the canvas** — they are often slider
  slides, animation states, or how-to / instructional notes. Don't delete them.

## 3 — Update the report after every fix

The report is the running record across sessions, so update it **as each item is applied
and review confirms it** — not in a batch at the end. For that item, in the same dated
report file:
1. Flip its `- [ ]` to `- [x]` (leave the original issue text intact).
2. Append `— done: <what you actually changed>` (the concrete edit, e.g. nodes/styles
   touched), so the report says what was done, not just that something was.

Skipped or blocked items: leave unchecked and append `— (skipped: <reason>)`.

When the area is finished, summarize what changed and which areas in the report still
have open items.
