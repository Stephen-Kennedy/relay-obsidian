# relay-obsidian

An Obsidian plugin that surfaces [Relay](https://github.com/Stephen-Kennedy/relay)'s daily briefing, action items, and email triage inside the Obsidian vault — so the vault becomes the single starting place for the day instead of a separate browser tab.

## Status

**Not yet implemented.** This repo currently holds the design framing and conversation context from the parent Relay project (see `CLAUDE.md` for the full backstory). The next session here picks up from that plan.

## What it is

Relay (the parent project) runs locally as a Node/Express service on `http://localhost:3000`. It pulls email from Gmail, Microsoft Graph, and Apple Mail, runs local Ollama models for triage and briefing generation, and produces a daily briefing plus categorized inbox panels.

This plugin is intended as a **thin client** of that existing backend — not a port of its logic. The plugin calls Relay's HTTP endpoints, renders the results inside Obsidian, and writes the briefing as a real note in the vault so it's searchable, linkable, and archived forever.

## Why a separate repo

- Different ecosystem: TypeScript + Obsidian plugin API + esbuild, distributed via the community plugins registry
- Different release cadence and versioning concerns (compatibility with Obsidian releases)
- Different install story: users install through Obsidian, not by cloning
- Keeps the Express backend's repo clean and focused

## Why thin client, not port

Relay's backend already owns the parts that are hardest to do inside Obsidian:

- OAuth flows for Gmail / Microsoft Graph (need a localhost redirect listener)
- Token storage on disk per account
- Apple Mail bridge via `osascript` shell exec
- Long-running LLM calls and parallel account fetches

Porting any of that into the plugin doubles the code surface for no functional gain. The plugin's job is rendering and write-to-vault.

## Roadmap (rough)

1. **Minimum viable** — sidebar button "Run Briefing" → calls Relay's `/api/briefing` → writes the markdown to a daily note (`Daily/YYYY-MM-DD.md`) and todos to the existing capture file. Probably ~200 lines of TypeScript.
2. **Medium** — dedicated panels in an Obsidian tab (Inbox, Newsletters, For Closer Review) with archive/restore actions calling Relay's existing endpoints. Email subjects become wikilinks to per-email notes.
3. **Big** — full Relay UI rebuilt in Obsidian's component system; the localhost:3000 webpage is retired as a user-facing surface.

Don't pre-commit to phase 2 or 3. Ship phase 1, live with it for a week, scope further work from observation.

## Relay backend endpoints this plugin will use

| Endpoint | Purpose |
|---|---|
| `POST /api/briefing` | Start a briefing run; body: `{ hoursBack, accountIds }` |
| `GET /api/briefing/status` | Poll for progress and completion |
| `GET /api/emails` | Triaged email lists by category |
| `POST /api/archive` | Archive emails by id |
| `POST /api/summarize-email` | Per-email summary on demand |
| `POST /api/draft-reply` | LLM-generated draft for a single email |
| `POST /api/save-draft` | Save draft to provider (Gmail/Graph/Apple) |
| `POST /api/save-todos` | Append extracted todos to Obsidian capture file |
| `POST /api/extract-action-items` | Extract todos from the current briefing |

All return JSON. Auth is implicit (the user's localhost server has tokens for them).

## License

TBD.
