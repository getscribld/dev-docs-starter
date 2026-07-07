# Context — Tempo

> HOW TO USE THIS FILE: You are an AI assistant being cold-started on this project.
> Read this top to bottom before answering. It carries the decisions and constraints
> you can't infer from the code — it does NOT replace the code. When you need
> implementation detail, read the actual files. Treat everything below as current
> as of the last-updated date at the bottom; if that looks stale, say so and ask
> me to refresh it.

## What this project is
Tempo is a self-hosted CLI time-tracker for developers. You run `tempo start`,
`tempo stop`, and `tempo report` from the terminal; your data syncs across machines
through a plain Git repo you own. No account, no cloud, no server we operate.

## Stack
Go 1.22 · single static binary · data stored as NDJSON in a Git repo · optional
local HTTP API (net/http, localhost only) for editor plugins · no external services.

## Architecture (mental model)
- The source of truth is an append-only log: `~/.tempo/log.ndjson`, one JSON entry
  per line, committed to a Git repo the user controls.
- Current state (open timers, totals) is COMPUTED by replaying the log, never stored.
  There is no separate "database" — the log is the database.
- Edits and deletes are new log lines (an `amend` op, or a tombstone), never in-place
  rewrites. This is what keeps concurrent syncs conflict-free.
- Sync is just `git pull --rebase && git push`, run by the CLI. We add no sync
  protocol of our own — Git's line-based merge does the reconciliation.
- The optional HTTP API (`tempo serve`) is a thin read/write shim over the same log,
  bound to localhost only, so editor plugins can talk to Tempo without shelling out.

## Conventions
- All timestamps are stored in UTC, converted to local time only at display. Never
  store local time. (See DECISIONS.md 2026-05-22.)
- Every entry has a stable `id` (ULID). Amends and tombstones reference it — never
  reuse or reassign an id.
- Nothing mutates a past log line, ever. If you're editing history, you're doing it
  wrong; append instead.
- The CLI must stay usable offline. Sync is a separate, explicit step, never a
  precondition for `start`/`stop`.

## Active decisions & constraints
- The append-only log is load-bearing, not a style choice — it's the ONLY reason
  Git can merge two machines' edits without losing entries. Do not "simplify" it
  back into a single rewritten file. (Full story + the dead JSON approach it
  replaced: DECISIONS.md.)
- No hosted server, by design. The moment we add one we inherit accounts, privacy
  obligations, and cost — the exact things Tempo exists to avoid.
- The HTTP API binds to 127.0.0.1 only. It has no auth precisely because it's never
  reachable off-machine; keep it that way, or it needs a whole auth story.

## Current focus
Building the editor-plugin HTTP API (`tempo serve`) on the `http-api` branch. Goal
is a VS Code plugin that shows the running timer in the status bar. Open thread:
how the plugin learns the timer changed — see HANDOFF.md for the file-watching dead
end and where that landed.

## Glossary
- Entry: one line in the log — a start, stop, amend, or tombstone.
- Amend: a log line that edits an earlier entry by referencing its id (we never edit in place).
- Tombstone: a log line that marks an earlier entry deleted (again, by id).
- Replay: computing current state by reading the whole log top to bottom.

---
_Last updated: 2026-07-06. This is a snapshot — refresh it after major changes so
a cold tool isn't reading yesterday's project._
