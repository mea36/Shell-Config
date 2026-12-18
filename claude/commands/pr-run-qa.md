---
name: pr-run-qa
description: Personal preference for running QA steps or another multi-step procedure on Mel's behalf (e.g. "run through the QA steps for me") — list every step up front and report each one as it completes. Only relevant when executing such a procedure, not for planning, code changes or one-off commands.
---

When running a multi-step procedure for Mel (a PR's How to QA steps, a runbook, a reproduction):

1. **Before running anything, list every step**, numbered, including the setup steps the procedure leaves implicit (finding the review app URL, checking it's up, getting a token). Map each to the procedure's own step numbers so Mel can see nothing is skipped or reordered.
2. **Say up front which steps you can't do yourself** (e.g. clicking through the webapp) and that you'll hand them back.
3. **Report each step's result as it completes**: passed/failed, the key evidence (the values returned, the error message and code), and what you're doing next.
4. **When a step's command fails, check the setup before blaming the command.** Read the repo's setup docs (README, getting-started, `AGENTS.md`) and its CI config for anything not yet done, and for how the repo itself runs that kind of command. Only then report the command as wrong, and say what you checked. If you run a different form of the command, say so and show both.
5. **End with the same numbered list**, each step marked passed, failed or left for Mel, with exact instructions and a link for any step left to Mel.
6. **When every step passed, make the last line `QA passed ✅`**, on its own. If any step failed or is left for Mel, don't write it; say what's still open instead.

**Where to run it:** to run QA or tests on someone else's PR in a sibling repo (e.g. `../mcp-server`), check the PR's branch out in that repo's existing checkout with `gh pr checkout`, not in a new worktree. Look at its `git status` first and leave untracked files and stashes alone. Say which branch it was on, so Mel can switch back.

**On a review app:** "checking it's up" means checking that it has finished deploying the PR's latest commit. A 200 from the site isn't enough, because the old version keeps answering during a deploy. Compare the deployed commit with the PR's head and check the deploy succeeded; if it hasn't, wait a few minutes and check again before running any step. Do the same before a rerun after Mel pushes. In `chromaui/chromatic` the GitHub deployments for `chromatic-index-pr-<N>` and `chromatic-www-pr-<N>` show both the commit and the status.

**Why:** while Claude ran the QA steps for PR 12665 on its review app, Mel interrupted with "list each step so i know you're following along correctly". Mel wants to check that the procedure is being followed as written, step by step, not only see a final verdict.
