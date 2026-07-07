# The Dev-Docs Starter Kit — Guide

Four small markdown files that keep an AI-assisted project from quietly forgetting
itself. This guide explains why they matter, how each one fights a specific failure,
how to wire them into `CLAUDE.md` so your AI maintains them for you, and when it's
time to stop doing this by hand.

If you just want the files, grab `templates/`, drop them in your repo, and read the
one-page `before-you-clear.md`. Everything else here is the reasoning.

---

## Why AI-assisted projects rot

Working with an AI coding assistant feels like it should give you a project with a
perfect memory. It's the opposite. The assistant's memory is the single most fragile
thing in your workflow, and it fails in three specific ways.

**1. Compaction eats your history.**
Long sessions hit the context limit. The tool compacts — it summarizes the
conversation so far and throws away the raw transcript to make room. Summaries are
lossy. The exact reason you rejected an approach, the precise error message that sent
you down a different path, the number you pasted in once — a lot of that doesn't
survive the squeeze. You don't get told what was dropped. You just find out later,
when the AI proposes the thing you already ruled out.

**2. Session amnesia resets you to zero.**
Every `/clear`, every new session, every fresh tool starts blank. The AI that spent
two hours yesterday learning your architecture remembers none of it today. You
re-explain. It re-derives. You re-explain again next week. The knowledge was real; it
just lived in a context window that no longer exists.

**3. Decision re-litigation burns the same hour twice.**
Because nothing durable records *why* you chose A over B, every new session is free to
re-propose B. "Why don't we just use a hosted server?" Because you decided not to, for
reasons that were good — but those reasons live nowhere the AI can see, so you argue it
again. And again. The cost isn't one bad suggestion; it's the tax of re-defending every
settled decision for the life of the project.

None of these is a bug you can file. They're the shape of the tool. The fix isn't a
better model — it's putting the durable knowledge somewhere the context window can't
take it with it when it goes: **in files, in the repo.**

---

## How each file fights a specific failure

The kit is four files. Each one targets one of the failures above. They're small on
purpose — a system you'll actually keep up is worth more than a thorough one you abandon.

### `DECISIONS.md` — kills re-litigation

A chronological, append-only log of the decisions worth remembering. Not every choice
— only the ones that are **hard to reverse**, whose **reason you'll forget**, or that
you'd **re-argue next session**. Each entry is a date, the decision, why, the
alternatives you weighed, and a status.

The two things that make it work — and make it better than the version in a hundred
blog posts:

- **A stated bar for what counts.** A decision log that logs everything is noise you
  stop reading. The header comment draws the line: if nobody would ever ask "why?",
  it's not a decision, it's typing. The discipline is the value.
- **The graveyard rule.** When a decision is replaced, you don't delete the old one —
  you mark it `superseded` and add the new one below. The crossed-out entries are the
  point. They're what stop you (and the AI) from re-proposing a rejected idea and
  re-learning why it was rejected the hard way. A log with nothing struck through
  hasn't been used; it's been tidied.

See `examples/DECISIONS.md` for a real chain: a project that stored data in one JSON
file, hit merge hell syncing it over Git, and moved to an append-only log — with the
dead JSON decision left standing, marked superseded, so nobody proposes it again.

### `HANDOFF.md` — kills session amnesia

A snapshot of where the work stands right now, written for a version of you (or the
AI) that remembers nothing. Goal, current state, decisions made this session, dead
ends, open questions, next step. You overwrite it each session; it's a snapshot of
*now*, not a log.

The load-bearing section is **Dead ends** — and it's the one everyone leaves blank.
Writing down what you *tried that didn't work, and why*, is the single highest-value
line in the file. Without it, your next session confidently re-attempts the exact
approach you already spent an hour disproving, because nothing in the code says "we
tried this, it doesn't work." The code only records what *did* work. The failures
live in the scrollback — until the scrollback is gone.

`examples/HANDOFF.md` shows this doing its job: a debugging session that discovered
file-watching a Git-managed file breaks on every sync, written down explicitly so the
next session doesn't rebuild the broken thing.

### `CONTEXT.md` — kills the cold-start tax

A portable primer that gets *any* AI tool — Claude, Cursor, ChatGPT, Codex, a fresh
session — up to speed on your project. You commit it, paste it into whatever tool you
switch to, and regenerate it when it drifts.

Its one rule is what keeps it useful: **include only what an AI can't infer by reading
the repo.** No file tours, no function summaries, nothing a `grep` would reveal. Just
the *why* behind decisions, the active constraints, the things that are true but
invisible in the code ("there's no auth here — on purpose"), what you're working on
now, and the project's private vocabulary. The length cap is the feature: if it runs
long, you're dumping the repo instead of carrying its non-derivable core.

Same section structure as the Context Passport skill (below), on purpose — so if you
later automate it, the tool writes the exact file you were writing by hand.

### `before-you-clear.md` — the ritual that keeps the other three alive

A one-page checklist you run before every `/clear`, `/compact`, or session end. The
files above only work if they're current, and they only stay current if updating them
is a habit. This is the habit, made concrete: update the handoff, capture the dead
ends, append any decisions, write the next step, and gut-check that nothing important
lives *only* in the chat that's about to vanish. Print it, pin it. It's thirty seconds
that saves tomorrow's twenty minutes.

---

## Wiring it into `CLAUDE.md` — the semi-automatic part

The kit works by pure discipline. It works far better if your AI does most of the
upkeep. Drop this into your project's `CLAUDE.md` (or `AGENTS.md`, or your tool's
equivalent standing-instructions file) so the assistant maintains the files as you go:

```md
## Project docs — keep these current
- When we make a decision that fits the criteria in DECISIONS.md, append it
  there (date, decision, why, alternatives, status) before moving on.
- When I say "wrap up" or before a /clear, update HANDOFF.md.
- Treat CONTEXT.md as the source of truth for how this project is set up.
```

That's the lever. With it in place, "we should log that" and "update the handoff"
stop being things you have to remember — the assistant offers, and often just does it.
You still own the judgment (what's a real decision, what's a dead end worth naming),
but the typing is handled. The checklist becomes a backstop for the things the AI
misses, not the whole job.

---

## When to graduate to tooling

Doing this by hand is genuinely good, and for a single project you tend actively, it
may be all you ever need. But there's a point where the manual version starts costing
more than it saves. You'll know you've hit it when:

- **The files drift.** You forget to update `CONTEXT.md`, and now a cold tool is
  reading last month's architecture. Manual upkeep depends on you never skipping the
  checklist — and you will skip it.
- **You have more than one project.** Four files times six repos is twenty-four files
  to keep current, and no way to search across them. "Didn't I solve this exact thing
  in another repo?" has no answer when each project's memory is a separate island.
- **The `CLAUDE.md` snippet only reaches one tool.** Wire it into Claude and Cursor
  still starts cold. The instruction lives inside one assistant; the knowledge should
  live above all of them.

When you hit that wall, the manual habit has a natural upgrade path — the same files,
generated and kept current for you:

- **Checkpoint** (`/checkpoint`) — a free Claude Code skill that writes the HANDOFF
  file for you before a `/clear` or `/compact`, and offers to resume from the latest
  one when you start the next session. It automates the ritual `before-you-clear.md`
  makes you run by hand.
- **Context Passport** (`/passport`) — a free Claude Code skill that studies your
  project and generates `CONTEXT.md` — same sections as the template here, so it's a
  drop-in upgrade. When it drifts, you regenerate instead of hand-editing.
- **Scribld's Decision Archaeologist** (`/dig`) — recovers decisions you *already
  made and forgot to log* by reading back through your past sessions, and writes them
  into `DECISIONS.md` in the exact format the template uses. It backfills the log you
  wish you'd been keeping.

Those cover the "keep the files current" chore. The deeper problem — memory that
drifts, can't be searched across projects, and lives inside one tool — is what
[Scribld](https://scribld.io) is built to solve.

---

## The honest pitch

Here's the part most guides wouldn't tell you: **maintaining these four files by hand
is Scribld's product, done manually.**

That's not a knock on the files. They're real, they work, and the walk-away value is
the whole point — you keep them whether or not you ever sign up for anything. But it's
worth being straight about the frictions you'll hit as you live with them, because
they're exactly the frictions Scribld exists to remove:

- **They drift.** Hand-maintained docs are only as current as your last burst of
  discipline. Miss a few updates and a cold tool is confidently reading a stale
  project.
- **They don't search across projects.** Each repo's memory is its own island. The
  answer you worked out in one project is invisible from the next.
- **You forget to update them.** The `CLAUDE.md` snippet helps, but it depends on you
  and on that one tool. The moment you're heads-down, the files fall behind.
- **They're stuck inside one tool.** Standing instructions live in Claude, or Cursor,
  or Codex — not above all of them. Switch tools and you're pasting `CONTEXT.md` by
  hand again.

Scribld is the version of this where the memory is live instead of a snapshot,
searchable across every project instead of one repo, and shared across every AI tool
through one MCP server instead of pasted between them. Same idea as these files —
persistent project memory for AI work — without the upkeep being your job.

Start with the templates. If the manual version starts feeling like a chore, that
chore is the thing worth automating. → [scribld.io](https://scribld.io)
