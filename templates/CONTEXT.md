# Context — <Project Name>

<!--
WHAT THIS FILE IS
  A portable primer that cold-starts ANY AI tool on this project — Claude, Cursor,
  ChatGPT, Codex, a fresh session. It carries the knowledge that lives in your
  head, not in the filesystem. You commit it to the repo, paste it into whatever
  tool you switch to, and regenerate it when it drifts.

THE ONE INCLUSION RULE — everything below follows from it:
  Include only what a capable AI CANNOT infer by reading the repo.
  If the model could learn it by opening a file, running `grep`, or reading the
  README, it does NOT belong here — just tell the tool to read the code.

  INCLUDE: the WHY behind decisions, active constraints ("don't add long-held
    transactions"), things that are true but invisible in the code (deliberate
    omissions like "there is no user auth here — on purpose"), what you're working
    on right now, and project-specific vocabulary.
  EXCLUDE: file-by-file tours, function summaries, anything a grep reveals,
    restating the obvious ("uses React because there's a React import").

  The length cap IS the feature. If this file runs long, you're dumping the repo
  instead of carrying its non-derivable core. Aim for something a tool can read in
  one breath.
-->

> HOW TO USE THIS FILE: You are an AI assistant being cold-started on this project.
> Read this top to bottom before answering. It carries the decisions and constraints
> you can't infer from the code — it does NOT replace the code. When you need
> implementation detail, read the actual files. Treat everything below as current
> as of the last-updated date at the bottom; if that looks stale, say so and ask
> me to refresh it.

## What this project is
<One or two sentences: what it does and who it's for. The elevator line.>

## Stack
<The load-bearing technologies, one line. Language · framework · datastore ·
notable services. Skip the obvious dev-dependency noise.>

## Architecture (mental model)
<~10 lines. The mental model, NOT a file tree. How data flows, what the top-level
entity is, which component owns what, where the boundaries are. The picture
someone needs before the code makes sense.>

## Conventions
<The non-obvious rules a new contributor (or AI) would break without being told.
Timestamps in UTC? Errors in one shape? A required step before merge? List the
ones that aren't self-evident from the code.>

## Active decisions & constraints
<The load-bearing decisions and the guardrails. The "don't simplify this away —
here's why it exists" notes. For the full history and superseded chain, see
DECISIONS.md — this section is just the currently-active constraints.>

## Current focus
<What's being worked on right now and where (branch, area). What the immediate
blocker or open thread is. This is the section that goes stale fastest —
regenerate it often.>

## Glossary
<Project-specific terms an outsider wouldn't know — product words, internal
codenames, domain jargon. One line each.>

---
_Last updated: YYYY-MM-DD. This is a snapshot — refresh it after major changes so
a cold tool isn't reading yesterday's project._
