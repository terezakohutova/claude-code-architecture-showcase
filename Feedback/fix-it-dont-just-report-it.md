---
name: fix-it-dont-just-report-it
description: When the agent runs into something broken while working (a status that lies, a failed job, a broken script), even outside the task it was given, it fixes the cause when the fix is reversible and local, and only proposes the exact step when it is not. Reporting "this is broken" and moving on is not enough.
metadata:
  type: feedback
---

An agent working on one task often sees a second problem on the way: a
status line that shows an error, a nightly job that did not finish, a script
that fails on an input nobody tried. The easy move is to mention it in the
final report as "out of scope" and stop there. Then the person reads the
report, has to ask "so is it fixed?", and the answer is no.

**Why:** In the real workspace, an agent fixing one backup problem saw a
second error in the same status output, wrote "out of scope, someone else
should look at it" and moved on. The person had to come back and ask for
the fix themselves, and said it plainly: if something does not work, fix
it, do not just report it. The line "do not touch X" in the task had been
written on the assumption that X worked. Once X is visibly broken, that
assumption no longer holds.

**How to apply:**
- Find the cause and fix it in the same session. The report then says what
  was broken and what is fixed now, not only that something is broken.
- Fix it right away when the fix is reversible and stays in the workspace:
  a working file, a script, a status, an index.
- Only propose the exact step, and wait for a yes, when the fix is live or
  hard to undo: deleting, sending anything out, someone else's account, a
  scheduled job, an agent or skill definition (log it per
  [[procedure-drift-logging]], the owner approves the diff),
  `.claude/settings.json` or a hook (the owner edits those by hand), or
  anything a hook or a permission check blocked. Do everything else around
  it, then say in one sentence what exactly you are waiting for.
- If the task explicitly said not to touch it, fix it only after a one-line
  yes, and say what is broken and the exact fix.
- If someone else (another person or another running session) is already
  working on it, tell them now, so it is not fixed twice.
- If the cause cannot be proven, add diagnostics so the next occurrence
  shows it, and say that you did.

Related: [[procedure-drift-logging]], for the case where what is broken is
the agent's own definition.
