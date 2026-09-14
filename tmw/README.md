# tmw/ — Th3 M3ta Way overlay for Hermes Agent

Everything under `tmw/` is M3ta's own layer on top of the upstream Hermes Agent
core. The upstream directories (`agent/`, `gateway/`, `skills/`, `plugins/`,
`web/`, …) stay as close to [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
as possible so upstream pulls remain clean. M3ta-specific work lives here,
never interleaved into upstream files.

## Contents

| Directory | Source repo | What it is |
|---|---|---|
| `tmw/bot-mode/` | `KINDdom-m3TA/Hermes-Bot-Mode-tmw` | Desktop plugin: named-bot roster, per-bot chats/avatars/routines, bot-to-bot messaging, @mentions — plus the **M3ta Machine Control MCP** server (`127.0.0.1:7337/mcp`) and **WebMCP Mission Control** (`/mission-control`) bridge for MetaHuman OS |
| `tmw/agency-profiles/` | `KINDdom-m3TA/hermes-agency-tmw` | 83 curated professional agent profiles with bundled skills, routing metadata, and collaboration rules for Hermes Agent |
| `tmw/dashboard-studio/` | `Kingdom-UV-M3ta/hermes-studio-m3ta-way` | Vue/TS web dashboard monorepo (client, desktop, server, skills, website): multi-platform AI chat, session management, scheduled jobs, usage analytics |
| `tmw/dashboard-webui/` | `Kingdom-UV-M3ta/hermes-webui-tmw` | Python API + web UI (`api/`, `static/`, `server.py`, docker-compose): use Hermes Agent from web/phone |

## Rules for this overlay

1. Upstream stays upstream. Patch upstream files only when unavoidable, and note
   every patch in `docs/tmw-consolidation.md`.
2. New M3ta capability? It goes in `tmw/<name>/` with its own README.
3. The consolidation map (`docs/tmw-consolidation.md`) is the source of truth for
   what came from where.

`M3taz-hermes-agent` is intentionally NOT merged: it is an older snapshot of the
same upstream (last commits 2026-07-05) with no unique content — fully
superseded by this repo's newer upstream snapshot.
