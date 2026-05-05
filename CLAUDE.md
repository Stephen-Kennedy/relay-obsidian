# Context for Claude Code sessions

This file gives a future Claude session enough context to pick up cold. Read it before suggesting an architecture or running scaffolding tools.

## Where this came from

This repo was spun off from a session in `~/PycharmProjects/relay/` on **2026-05-05**. The user had just finished a long performance + UX + visual redesign pass on Relay (the Express backend) and asked: "How would we leverage an Obsidian plugin for this? Would we roll out a different GitHub repository?"

The answer was: **yes, separate repo, thin client of the existing Relay backend**. Don't port Relay's logic — render Relay's HTTP responses inside Obsidian and write the daily briefing into the vault.

## The user

- Stephen Kennedy (`medicup@gmail.com`) — heavy Obsidian user, runs a hand-tuned vault with PARA-style numbered folders and a custom warm-cream theme. The Relay redesign that just shipped was inspired by his Obsidian aesthetic.
- Hardware: M2 MacBook Air, 24 GB RAM. Constrains local-LLM choices in Relay; doesn't really constrain anything in this plugin.
- Working style: collaborative, plan-first, commits small lock-in steps, prefers bundled-PR refactors over many tiny ones for the same area.

## The parent project (Relay)

`~/PycharmProjects/relay/` — Node + Express. Runs locally on `http://localhost:3000`.

- Multi-provider mail: Gmail (`googleapis`), Microsoft Graph (personal MSAs only — work account `sumtercountyfl.gov` is admin-consent walled), Apple Mail bridge via `osascript` (used for ProtonMail and any IMAP via Mail.app)
- Local LLM via Ollama: `qwen2.5:3b` for triage, `llama3.1:8b` for briefing/drafts
- Performance is good as of 2026-05-05: 24h briefing across 6 accounts runs in ~3-4 minutes after the metadata-only fetch + parallel fan-out optimizations. Don't blame Relay's speed.
- Anthropic API swap is on the roadmap but explicitly parked until reliability is proven.

Endpoints this plugin will hit (all JSON, all on localhost):

```
POST /api/briefing              { hoursBack, accountIds }
GET  /api/briefing/status       returns { status, progress, ...result fields when complete }
GET  /api/emails                triaged lists
POST /api/archive               { emailIds }
POST /api/summarize-email       { emailId }
POST /api/draft-reply           { emailId, userContext }
POST /api/save-draft            { emailId, draftBody }
POST /api/save-todos            { items }
POST /api/extract-action-items  uses last briefing
```

Source of truth for shapes: `~/PycharmProjects/relay/src/routes/api.js`.

## Why thin client (don't re-port)

Relay's backend owns:
- OAuth redirect flows (Gmail, Microsoft) — needs a localhost listener at a fixed port
- On-disk token storage (one JSON per account)
- Apple Mail bridge (osascript shell exec)
- Multi-account parallel fetch + LLM serialization

Porting any of that into an Obsidian plugin doubles the maintenance surface and gains nothing — Relay already runs on the user's machine.

The plugin's value is **vault integration**: writing the briefing as a daily note, treating todos as `- [ ]` task lines, making email subjects into `[[wikilinks]]` to per-email notes for permanent record.

## Three sizes (do them in order, stop early if good enough)

**Phase 1 — Minimum viable, ~200 lines of TypeScript**
- Sidebar button "Run Briefing"
- Pulls `POST /api/briefing` then polls `/briefing/status` (live progress line already exists server-side — show it in a notice or status bar)
- On complete: write `Daily/YYYY-MM-DD.md` with the briefing markdown, append todos to a configured capture file
- Settings tab: Relay base URL (default `http://localhost:3000`), daily-note folder, todo capture path

**Phase 2 — Medium**
- Dedicated Obsidian tab/view for the categorized panels (Inbox, Newsletters, For Closer Review, Auto-archived)
- Archive / restore buttons calling existing endpoints
- Per-email "Summarize" / "Draft Reply" via existing endpoints
- Email subjects rendered as wikilinks; per-email notes get auto-created in `Mail/Inbox/<sender>-<subject>.md` when first opened

**Phase 3 — Big**
- Full Relay UI rebuilt in Obsidian's component primitives
- localhost:3000 webpage retired as user-facing (backend keeps running headless)
- Out of scope until Phases 1 and 2 prove the workflow

## Critical: don't start Phase 1 by writing code from scratch

Use the official Obsidian sample plugin as the starting template:
- `https://github.com/obsidianmd/obsidian-sample-plugin`
- Already has esbuild config, manifest.json, hot-reload setup, types

Clone that into a temp dir, copy the relevant files in (don't make the user fight a broken toolchain), then start replacing the sample logic with Relay calls.

## What "done" looks like for Phase 1

The user can:
1. Open Obsidian in the morning
2. Click a sidebar icon
3. See a notice update with progress lines ("Fetching 6 accounts…", "Triaging…", "Generating briefing (LLM)…")
4. End up with `Daily/2026-05-05.md` containing the briefing they would have read on `localhost:3000`
5. End up with the day's todos appended to their existing capture note

If that workflow displaces the localhost tab from his morning routine, the plugin is earning its keep. If he still opens the tab, scope Phase 2 from observation.

## Things to ask the user before coding

- Daily-note folder path? (probably already standardized in his vault)
- Todo capture file path? (Relay has this config server-side too — see `~/PycharmProjects/relay/src/features/todoCapture.js`)
- Hotkey or ribbon icon or both?
- Behavior if Relay backend isn't running — silent fail with notice, or surface a clear "start Relay" prompt?

## Things to NOT do

- Don't try to make this work without Relay running. The whole point is leveraging the existing backend.
- Don't add OAuth flows here. They live in Relay.
- Don't duplicate Relay's UI 1:1. Obsidian's affordances are different — daily notes, wikilinks, task syntax — lean into those.
- Don't pre-commit to Phase 2/3 architecture before Phase 1 is in real-world use.

## Anti-patterns from the Relay session worth remembering

- Don't use truthy-OR for numeric defaults. `parseInt(x) || 24` collapses 0 to 24 silently. Use `Number.isFinite` checks.
- Don't crank concurrency to "fix" perceived slowness without measuring. Real bottlenecks are usually data size or downstream throttling, not concurrency limits.
- Performance work that ships in three small commits beats one big commit, even when the diff is the same. Lets the user verify each step.
