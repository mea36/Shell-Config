---
name: draft-review-comments
description: How to draft PR review comments for Mel to post themselves. Use only when Mel asks for draft comments on a PR (not when reviewing, summarising or posting).
---

When drafting PR review comments for Mel to post:

- **Anchor each one exactly.** Give the file path and line number on the
  PR's head branch, plus the code on that line, so Mel can find it in the
  GitHub diff. Look the line up; never estimate it. Prefer `git fetch origin
  <head-branch>` in the local checkout and `git show FETCH_HEAD:<file> | grep
  -n`, which doesn't use the GitHub API rate limit. Fall back to
  `gh api .../contents/<file>?ref=<head>` when there's no local checkout.
- **One fenced block per comment, ready to paste.** Only the comment text
  goes in the block; the location and any notes for Mel go outside it.
- **Write in Mel's voice.** Short and conversational: the concrete failure
  first, then a question-shaped suggestion ("Could we…?", "How about…?",
  "Should we…?"). Prefix minor ones with `nit:`. For non-blocking ones, end
  with something like "fine as a follow-up, just want to make sure it's
  covered somewhere". When unsure of the tone, read a few of Mel's recent
  review comments with `gh` first.
- **No terms coined during the review.** Describe the mechanism in words the
  PR author already uses (e.g. "when a call is refused for a missing scope",
  not "the scope-gate path").
- **Only comments that survive verification.** Check every assumption behind
  a comment before drafting it (see review-style-habits, "Check my own
  assumptions before presenting review findings or draft review comments"). Drop the ones that
  don't hold, and say why.
- **Fetch the head again before following up.** When the conversation picks
  up again or Mel asks whether comments still hold, fetch the PR head again
  and compare it with the commit last checked. Say which commits are new and
  which findings they fix or change.
- **Rate severity by what actually goes wrong.** A misleading message whose
  advice still leads to the right result is a `nit`, and so is a cost-only
  issue (extra calls, shorter waits) unless data shows it matters. If a case
  is rare, does little harm and would be costly to fix, say it may not be
  worth a comment rather than drafting one.
- **Never post.** Leave posting to Mel.

Came from: drafting comments on an MCP server PR, where Mel asked in turn
for "where should they go", "my tone", "so I can copy/paste it" and "what's a
scope gate path".
