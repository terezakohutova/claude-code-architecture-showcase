---
name: release-not-just-push
description: A git push to a public repo notifies nobody. GitHub notifies for releases, issues, pull requests, discussions and @mentions, and watching is a setting on the reader's side. When a change should reach people, publish a release and check who actually watches before promising anyone they will hear about it.
metadata:
  type: feedback
---

Pushing commits creates no notification for anyone, watchers included.
GitHub sends mail and dashboard events for releases, issues, pull requests,
discussions and @mentions only. Watching is a setting on the reader's side: people
with push access are usually watching by default, everyone else has
to switch it on, and anyone can switch it off.

**Why:** In the real workspace, a program got an update that someone was
waiting for. The question was "how will they find out?", and the
honest answer was: they won't. The repo had 0 watchers, so even a release
would have reached nobody. Without checking, the agent would have promised
a notification that could never arrive.

**How to apply:**
- Check before promising: `gh api repos/<owner>/<repo> --jq .subscribers_count`
  and the collaborator list. Zero watchers means the only way out is an
  @mention or a message outside GitHub.
- Publish a release, not only a push: a tag and notes are at once the
  notification for watchers, a permanent changelog and a download point. If
  the repo has no release yet, tag the version people actually use too, so
  the notes show what changed for them.
- Write the update steps into the notes, not just the list of changes. For a
  one-file program the step people miss is "keep your settings file, then
  restart", because the running copy keeps the old code.
- The first ping still goes outside GitHub (or as an @mention in an issue)
  and asks for Watch, Custom, Releases, so it is the last manual ping.
- Respect branch protection. If a direct push answers with "Bypassed rule
  violations", say so, and next time go through a branch, a pull request and
  a review request, which also notifies the reviewer.

Related: [[blind-verify-before-publishing]], the step before this one.
