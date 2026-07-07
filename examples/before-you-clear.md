# Before You `/clear` — worked example

<!--
This is the checklist filled in for a real session (the Tempo `http-api` work — see
the other example files). It shows what "done" looks like: not just ticked boxes,
but the one-line note that proves each check actually happened. The blank template
is templates/before-you-clear.md.
-->

End of the `tempo serve` session. Running the list before wiping context:

- [x] **HANDOFF.md — updated?**
      Yes. Goal, current state (SSE not done yet), and a concrete next step are all
      in HANDOFF.md.

- [x] **Dead ends — captured?**
      Yes — the big one. fsnotify file-watching breaks on `git pull --rebase`
      (inode swap). Wrote it down with *why*, plus the long-polling dead end. Next
      session will not re-try fsnotify because HANDOFF.md now says not to.

- [x] **DECISIONS.md — anything to append?**
      Checked. The localhost-no-auth choice is a restatement of the existing
      "no hosted server" decision, not a new one, so nothing appended — noted that
      reasoning in HANDOFF.md so it isn't re-questioned.

- [x] **Next step — concrete?**
      Yes: prototype the API-driven SSE stream (event bus, emit on append, `GET
      /events`, point the plugin at it). Specific enough to start cold.

- [x] **The gut check: does anything important live ONLY in the chat?**
      The reason fsnotify failed lived only in the debugging scrollback — moved it
      into HANDOFF.md's Dead ends. Nothing else load-bearing is stuck in the chat.

---

All five checked. Safe to `/clear` — tomorrow's session starts from HANDOFF.md, not
from memory.

<sub>Part of the Dev-Docs Starter Kit · scribld.io</sub>
