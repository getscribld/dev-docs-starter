# Handoff

## Goal
Ship the `tempo serve` local HTTP API so a VS Code plugin can show the currently
running timer in the status bar and update it live. Working on the `http-api` branch.

## Current state
- `GET /status` and `POST /start`, `POST /stop` are implemented and passing tests —
  they read/write the same NDJSON log the CLI uses. Bound to 127.0.0.1 only.
- The VS Code plugin (in `plugins/vscode/`) can hit `/status` on a 5-second poll and
  renders the timer in the status bar. This works, but polling feels laggy.
- The live-update mechanism (how the plugin learns the timer changed the instant it
  changes, without polling) is NOT done. That's the open thread — see Dead ends.

## Decisions this session
- The HTTP API stays localhost-only with no auth, and I wrote that constraint into
  CONTEXT.md and appended nothing new to DECISIONS.md yet because it's really a
  restatement of the "no hosted server" decision, not a new one. If it grows past
  localhost it becomes a real decision and goes in the log.

## Dead ends
- **Watching log.ndjson with fsnotify to push live updates — abandoned.** Plan was:
  API watches the log file, pushes a Server-Sent Event when it changes, plugin
  updates instantly. It half-worked, but `git pull --rebase` during a sync rewrites
  the file's inode, and fsnotify silently stops firing after the rewrite — so the
  plugin goes stale exactly when data changed the most (a sync). Watching the parent
  directory instead sort-of fixes it but fires a storm of events per Git operation.
  Conclusion: file-watching a Git-managed file is fighting Git. DON'T re-try fsnotify.
- **Long-polling `/status` — tried, worse than plain polling.** Held the request open
  until change; but with no file-watch to trigger "change," it just became a timer
  in a trench coat. No reason to keep it.

## Open questions
- Live updates: leaning toward the plugin subscribing to an SSE stream that the API
  drives off its OWN write path (emit an event whenever the API itself appends to the
  log), and accepting that changes made by the raw CLI won't push instantly — the CLI
  is rarely running while the plugin is. Need to confirm that tradeoff is acceptable
  before building it. Do NOT go back to watching the file.
- Should `tempo serve` auto-start with the plugin, or be a manual `tempo serve`? Leaning
  manual for v1 — auto-spawning a background daemon is a support surface I don't want yet.

## Next step
Prototype the API-driven SSE stream: add an in-process event bus, emit on every
successful append in the `/start` and `/stop` handlers, expose `GET /events` as SSE,
and point the plugin at it. Explicitly ignore CLI-originated changes for now.
