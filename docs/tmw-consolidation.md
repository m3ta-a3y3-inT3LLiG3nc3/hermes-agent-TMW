# Hermes TMW Consolidation Map

**Date:** 2026-09-14
**Decision:** `KINDdom-m3TA/hermes-agent-TMW` is the canonical Hermes repo.
All M3ta-specific Hermes work consolidates here under `tmw/`.
Upstream Hermes Agent files are untouched by this consolidation.

## Source → destination

| Source repo | Merged into | Files | Notes |
|---|---|---|---|
| `KINDdom-m3TA/Hermes-Bot-Mode-tmw` | `tmw/bot-mode/` | 23 | Bot Mode desktop plugin (`plugin.js`) + M3ta Machine Control MCP (`m3ta-machine-control-mcp/`: MCP at `127.0.0.1:7337/mcp`, WebMCP Mission Control at `/mission-control`, launchd + local installers, security model + tests) |
| `KINDdom-m3TA/hermes-agency-tmw` | `tmw/agency-profiles/` | 660 | 83 professional agent profiles, bundled skills, routing metadata, evals, sources, install/validate tooling |
| `Kingdom-UV-M3ta/hermes-studio-m3ta-way` | `tmw/dashboard-studio/` | 1,503 | Vue/TS dashboard monorepo (packages: client, desktop, ekko-agent, esp32-c3, server, skills, website): multi-platform AI chat, session management, scheduled jobs, usage analytics |
| `Kingdom-UV-M3ta/hermes-webui-tmw` | `tmw/dashboard-webui/` | 1,632 | Python API + web UI (`api/`, `static/`, `server.py`, docker-compose): use Hermes Agent from web/phone |
| `Kingdom-UV-M3ta/M3taz-hermes-agent` | not merged | — | Older upstream snapshot (commits through 2026-07-05), no unique content; fully superseded by this repo's newer upstream snapshot. Kept as-is on GitHub for history; no merge needed. |

## Guarantees

- Zero changes to upstream Hermes Agent files in this consolidation. Verify:
  `git diff --stat main` should show only `tmw/**` and this file.
- `tmw/` is additive-only: upstream pulls (`git fetch upstream`) stay clean.
- Per-repo provenance preserved: each `tmw/<name>/` keeps its source README,
  LICENSE, and docs; the table above records the mapping.

## Still open

1. Push to `KINDdom-m3TA/hermes-agent-TMW` — needs M3ta's approval.
3. Optional later: archive the emptied source repos on GitHub (Bot-Mode,
   agency, studio, webui) with a pointer to this canonical repo. M3taz-hermes-agent
   stays as historical snapshot unless M3ta says otherwise.
4. Optional: `bb-scaffold` this repo (CLAUDE.md/AGENTS.md skills block +
   `docs/agents/`) after the merge lands — draft first, M3ta reviews before writing.
