# Decisions

<!--
Log a decision when it's hard to reverse, easy to forget WHY in a month, or
something you'd re-litigate next session. Don't log routine choices. When a
decision is replaced, DON'T delete it — set Status to `superseded by <date>` and
append the new one. The graveyard is the point. Newest entries at the bottom.
Format: see the template header. Some tools add Area/Source lines — ignore them.
-->

## 2026-05-14 — Sync via a plain Git repo, not a hosted server
- **Why:** Tempo's whole pitch is "no account, no cloud." Developers already have
  Git and already push it everywhere. Reusing it means zero infra for us and zero
  new trust for the user — their data never leaves machines they control.
- **Alternatives considered:** A hosted sync server (recurring cost, an account to
  create, a privacy story to defend); Dropbox/iCloud folder sync (works, but no
  merge semantics — last-writer-wins silently eats entries).
- **Status:** active

## 2026-05-16 — Store time entries in a single entries.json file
- **Why:** Simplest possible store. One file to read, one to write, trivial to
  parse. Ships the CLI in a weekend.
- **Alternatives considered:** SQLite (real queries, but a binary file Git can't
  merge and users can't diff); one file per entry (clean merges, but thousands of
  tiny files clutter the repo).
- **Status:** superseded by 2026-06-09

## 2026-05-22 — All timestamps stored in UTC, converted only for display
- **Why:** Entries sync across machines in different time zones. Storing local time
  makes "when did this happen" ambiguous the moment two laptops disagree. UTC in
  storage, local at the edge, is the only version that survives travel and DST.
- **Alternatives considered:** Store local time + offset (works, but every reader
  has to remember to apply the offset; someone eventually won't).
- **Status:** active

## 2026-06-09 — Switch the store to an append-only NDJSON log
- **Why:** entries.json turned every sync into a merge conflict — two machines both
  rewrote the whole file, so Git couldn't reconcile them and we lost entries. An
  append-only log (one JSON entry per line, never rewritten) means concurrent edits
  are just different appended lines. Git merges them cleanly with no conflict.
- **Alternatives considered:** Teach the CLI a three-way JSON merge (complex, and a
  bug there silently corrupts data); go back to SQLite (still unmergeable). The log
  is the only option where Git's line-based merge does the work for free.
- **Status:** active
- **Supersedes:** 2026-05-16

## 2026-06-30 — Edits and deletes are new log lines, never in-place changes
- **Why:** Follows directly from the append-only decision — if we ever rewrite a
  past line we reintroduce the merge conflicts we just escaped. So an edit appends
  an `{op: "amend", targets: <id>}` line; a delete appends a tombstone. The current
  state is computed by replaying the log. Never mutate history.
- **Alternatives considered:** Allow in-place edits for "small" fixes (there's no
  safe subset — any rewrite breaks conflict-free merging).
- **Status:** active
