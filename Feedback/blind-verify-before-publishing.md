---
name: blind-verify-before-publishing
description: Before a sample output goes public as proof that an agent, skill or hook works, run the real thing on the same input with a fresh agent that has not seen the expected output, and run scripts and hooks for real. A hand-written "this is what it would find" had three mistakes in it the first time.
metadata:
  type: feedback
---

A sample output written by hand ("the agent would find these five issues")
is a guess about the code, not evidence of what the code does. The person
who wrote the agent is the worst judge of it, because they read their
intention into it.

**Why:** For the first public demo built from the real workspace, the sample
audit report was written by hand. Asked to "run it and check", a fresh
subagent got only the agent definition and the sample data, and was told
not to open the expected output. It found three mistakes in the hand-written report: two checklist
points that the definition did not contain at all, and one FAIL finding for
which the data did not exist (the agent correctly said "blocked"). Later
rounds found the same kind of gap in other ways: a demo command in a README
that created files which then broke the tests in the next README step, and a
checker with 166 green tests and two false PASS results that a fresh agent
writing its own hostile inputs found in four minutes.

**How to apply:** For anything published as proof that it works:
1. Scripts and hooks: run them for real on the sample input and paste the
   actual output. `node .claude/hooks/style-guard.js < payload.json` beats any
   description of what it does.
2. Agent and skill output: a fresh agent with no shared context gets the
   same input a real user would, and nothing else.
3. Give the fresh agent the README to follow literally in a clean clone, in
   the order written, and for a checker, ask it to write its own nasty inputs
   instead of only running the tests.
4. Compare, fix, and run the second round on the agent's own reproductions
   before publishing. Then [[release-not-just-push]].

Also search the result for names, IDs, home folder paths and anything that
points at one real person or client, and ask the fresh agent what in it
"looks like someone's private work". A list of names does not catch a
combination of small details that together point at one family or one
client.
