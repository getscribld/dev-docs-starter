# Dev-Docs Starter Kit

Four small markdown files that stop an AI-assisted project from quietly forgetting
itself — its decisions, its dead ends, its context. Drop them into any repo and use
them for months. Nothing to log into, nothing that expires.

AI coding assistants have a fragile memory: compaction drops your history, every
`/clear` resets the session to zero, and nothing durable records *why* you decided
what you decided — so you re-argue it next week. These files put the knowledge
somewhere the context window can't take it with it: in the repo.

## What's in the pack

| File | Fights | What it is |
|------|--------|------------|
| [`templates/DECISIONS.md`](templates/DECISIONS.md) | Decision re-litigation | Append-only log of decisions worth remembering — with a stated bar for what counts and a never-delete "graveyard" rule for superseded calls. |
| [`templates/HANDOFF.md`](templates/HANDOFF.md) | Session amnesia | A snapshot for your next session (or next AI), including the most-skipped, highest-value field: **dead ends** you already tried. |
| [`templates/CONTEXT.md`](templates/CONTEXT.md) | The cold-start tax | A portable primer that gets any AI tool up to speed — carrying only what the code can't tell it. |
| [`templates/before-you-clear.md`](templates/before-you-clear.md) | The above, going stale | A one-page checklist to run before every `/clear` or `/compact`. Printable, pinnable. |

Every template ships with a filled-in [example](examples/) using one coherent
project (a CLI time-tracker called Tempo) so you can see them cross-reference — the
CONTEXT points at the DECISIONS, the HANDOFF names a dead end, the whole thing hangs
together.

## Quick start

1. **Copy the templates into your repo:**
   ```
   cp templates/DECISIONS.md templates/HANDOFF.md templates/CONTEXT.md \
      templates/before-you-clear.md  your-project/
   ```
2. **Add this to your `CLAUDE.md`** (or `AGENTS.md`, or your tool's standing-
   instructions file) so your AI keeps the files current for you:
   ```md
   ## Project docs — keep these current
   - When we make a decision that fits the criteria in DECISIONS.md, append it
     there (date, decision, why, alternatives, status) before moving on.
   - When I say "wrap up" or before a /clear, update HANDOFF.md.
   - Treat CONTEXT.md as the source of truth for how this project is set up.
   ```
3. **Read [`before-you-clear.md`](templates/before-you-clear.md)** once, then run it
   before you compact or end a session. That's the habit that keeps the rest alive.

## Learn more

- **[The guide](guide.md)** — why AI projects rot, how each file fights a specific
  failure, the `CLAUDE.md` wiring in full, when to graduate to tooling, and an honest
  take on where the manual approach stops paying off.
- **[Examples](examples/)** — all four files, filled in for one real-feeling project.

## About

Built by [Scribld](https://scribld.io) — persistent, searchable project memory for AI
power users. Keeping these four files current by hand is, roughly, Scribld done
manually: the difference is that Scribld's memory stays live instead of drifting, is
searchable across every project instead of one repo, and is shared across every AI
tool through one MCP server instead of pasted between them. The templates are useful
on their own, forever. If maintaining them by hand starts feeling like a chore, that
chore is the thing Scribld automates.

Updates to this kit (new templates, refined snippets) are announced on the
[scribld.io](https://scribld.io) list — optional, no gate. Watch or star the repo to
follow along.

MIT licensed — see [LICENSE](LICENSE). Use them, fork them, ship them.
