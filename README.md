# framer-audit

A Claude Code plugin that runs a **read-only design-QA audit** on a live Framer
project, then applies fixes one area at a time. The audit never touches your canvas —
it writes a dated, checkbox report you confirm before anything changes.

<!-- TODO: drop a 10–20s screen recording of /framer-audit running here. It's the
     single highest-converting thing in this README and your X post. -->
<!-- ![demo](docs/demo.gif) -->

## Install

```
/plugin marketplace add granqvistsanna-web/framer-audit-plugin
/plugin install framer-audit@framer-skills
```

## What you get

- **`/framer-audit`** — fans out 6 parallel read-only subagents across Styles,
  Structure, Responsive, Content & SEO, CMS, and Accessibility & links. Merges them
  into one deduped `framer-audit/REPORT-<project>-<date>.md` with severity-ranked,
  checkbox findings. Makes **no** canvas changes.
- **`/framer-fix <area>`** — applies the fixes for one area in a fresh session,
  ticking each box in the report and appending what actually changed. Run it per area
  so each fix run stays in a small, focused context.

See [`examples/REPORT-sample.md`](examples/REPORT-sample.md) for real output.

## Prerequisites

- The project open in **Framer** (the audit drives it through the
  `@framer/agent` CLI, not the Framer MCP).
- An **active project declared in your `CLAUDE.md`** — name, project ID, and session
  URL. Both commands read these from `CLAUDE.md`; they are not hardcoded. If no active
  project is declared, the command asks which one and stops.

## How the project is resolved

The commands look in `CLAUDE.md` (and `projects.md` if it points there) for:

- **name** → used for the report filename slug
- **project ID** → loads the `framer-project-<projectId>` skill
- **session URL** → `npx @framer/agent session new "<url>"`

## License

MIT — see [LICENSE](LICENSE).
