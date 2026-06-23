---
description: Full read-only design-QA pass on the live Framer project; writes a dated REPORT-<project>-<date>.md (fixes run separately via /framer-fix)
---

You are running a design-QA audit on the active Framer project. **READ-ONLY in the
audit phase — make no canvas changes until the user confirms.**

**Get the project from CLAUDE.md first.** Read CLAUDE.md (and `projects.md` if it
points there) for the active project's **name**, **project ID**, and **session URL**.
Use those everywhere below in place of `<project name>`, `<projectId>`, and
`<project URL>`. If CLAUDE.md names no active project, ask the user which one and stop.

Source of truth for every check: `${CLAUDE_PLUGIN_ROOT}/framer-audit-prompts.md`
(39 numbered prompts, ships with this plugin). Use the exact criteria there; don't
invent new ones.

## Connecting to the project (no MCP)

This project is driven through the **framer skill agent CLI**, not the Framer MCP.
Before auditing:
1. Run `npx @framer/agent@latest setup` and let it finish.
2. Load the `framer` skill, then `npx @framer/agent@latest session new "<project URL>"` (retry once if it returns "Vekter not ready" — the project must be open in Framer). Note the printed session id.
3. Load the project skill `framer-project-<projectId>`.

A live session id (instead of a green MCP light) is the precondition for every read/edit below.

## Phase 1 — Audit (parallel, read-only)

Spawn these 6 audit groups as parallel subagents (Agent tool, single message).
Each subagent opens **its own** framer session (run `session new` on the project
URL above, retry once on "Vekter not ready", then load `framer-project-<projectId>`)
and reads via `npx @framer/agent@latest exec -s <id> -f <file>` / `read-project` /
`docs`. Reads only, so parallel sessions are safe. Each subagent uses the listed
sections of `${CLAUDE_PLUGIN_ROOT}/framer-audit-prompts.md` and returns a markdown table: **issue ·
page/layer location · severity (Critical/High/Nice-to-have) · suggested fix**.

- **Styles** — Styles & tokens (1–2), Interactions & motion (12–14)
- **Structure** — Components (3–5), Housekeeping (26–30), Performance & assets (34–36)
- **Responsive** — Layout & spacing (6–11), Pre-launch cross-breakpoint (38)
- **Content & SEO** — Content & SEO (15–19), Forms (37)
- **CMS** — CMS (20–23)
- **Accessibility & links** — Accessibility (24–25), Links & navigation (31–33)

Note in the report any item the agent can't fully verify (analytics, true image
byte weight, tab order, localization) per the caveats in the prompts file.

**Never flag for removal (out of scope — skip silently, don't list as findings):**
- **Custom/uploaded fonts** — even if they read as 0-usage. Leave custom fonts alone.
- **Elements positioned outside a frame / free on the canvas** — these are often
  slider slides, animation states, or how-to / instructional notes. Never propose
  deleting them.

## Phase 2 — Merge, then STOP

Combine all six into one deduped report. Name the file with a slug of the project name
and the audit date so reports don't overwrite each other:

```
framer-audit/REPORT-<project-slug>-<YYYY-MM-DD>.md
```

Use a lowercase-hyphenated slug of the project name from CLAUDE.md and today's date
(e.g. `framer-audit/REPORT-fenwick-author-template-2026-06-23.md`).
Group findings under the six area headings exactly as named below (Styles, Structure,
Responsive, Content & SEO, CMS, Accessibility & links) — `/framer-fix` matches on these
headings. Under each, write findings as GitHub checkboxes, one per line, so fixes can be
ticked off later. `/framer-fix` ticks each box and appends `— done: <what changed>` as it
applies fixes, so the report becomes the running record of what was actually done:

```
## Styles
- [ ] **Critical** · <issue> · <page/layer location> · fix: <suggested fix>
- [ ] **High** · ...
```

End with a prioritized **Next steps** list: Critical → High → Nice-to-have.

This command stops here — it makes **no canvas changes**. Fixes are applied one area at
a time in their own session via `/framer-fix <area>`, which keeps each fix run in a
fresh context hydrated from the latest dated report rather than the whole audit. Tell the
user the report path and list the area names they can pass to `/framer-fix`.
