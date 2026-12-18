---
name: pr-merge-ready
description: Check whether a pull request is ready to merge - unaddressed comments, the QA checkboxes in the description, and anything in memory about the PR that is still open. Use when Mel asks if a PR is ready to merge, what is left before merging, or what is blocking a PR.
argument-hint: <pr-number-or-url> (defaults to the current branch's PR)
---

Answer one question: can this PR be merged now, and if not, what is left?

This skill only reads. Never reply to or resolve a thread, tick a checkbox, edit the description, approve, or merge. If something needs one of those, list it as left to do.

## 1. Load the PR

Use the PR in the argument, or the current branch's PR when there is none.

```bash
gh pr view <pr> --json number,title,url,author,body,state,isDraft,headRefName,baseRefName,mergeable,mergeStateStatus,reviewDecision,latestReviews,statusCheckRollup,comments,reviews
```

Stop and say so if the PR is already merged or closed.

## 2. Unaddressed comments

Review threads, with their resolved state (`gh pr view` doesn't return it):

```bash
gh api graphql -F owner=<owner> -F repo=<repo> -F number=<number> -f query='
query($owner: String!, $repo: String!, $number: Int!) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $number) {
      reviewThreads(first: 100) {
        pageInfo { hasNextPage endCursor }
        nodes {
          isResolved
          isOutdated
          path
          line
          comments(first: 50) { nodes { author { login } body url createdAt } }
        }
      }
    }
  }
}'
```

If `hasNextPage` is true, fetch the remaining threads with `after:` before judging.

Read every unresolved thread, plus the top-level comments and review bodies from step 1. A comment is addressed when one of these is true:

- Its thread is resolved.
- The PR author replied last, and the reply either says what changed or gives a reason for not changing. For a change, check that the diff really contains it (`gh pr diff <pr>`).
- It asks for nothing: praise, an FYI, a bot status or summary comment.

Everything else is unaddressed, including:

- A thread where the reviewer spoke last, e.g. a follow-up question after the author's reply.
- A CodeRabbit comment with no reply. A wrong one still needs a reply with the reason (root `AGENTS.md`), so "it's wrong" doesn't make it addressed.
- A request in a top-level comment or a review body that nobody answered.
- A review that still stands at "changes requested".

An outdated thread (`isOutdated`) is not addressed just because the code moved. Check whether the new code does what was asked.

## 3. QA checkboxes

In the PR body, find the two boxes under "How to QA":

- `Author - QA OK`
- `Reviewer - QA OK`

Both must be `[x]`. Report each one that is unchecked or missing. Also report a "How to QA" section with no steps.

Ignore checkboxes inside HTML comments. If the author uncommented the "Release checklist", report its boxes separately: environment variables must be added before deploying, so an unchecked one blocks the merge; migrations run after deploying, so list them as a reminder only.

## 4. Memory

Compare what memory knows about this PR with the PR as it is now.

1. Search the memory index (`MEMORY.md`) and the memory files for the PR number, the Linear ticket id, the branch name and the feature's name. Read every file that matches, not just its index line.
2. If a memory points to a plan or handoff file, read that too.
3. Report anything that is still open against the PR:
   - A hold: "merge held until…", "held pending <person>", a PR that must merge first.
   - A decision the PR's diff or description contradicts.
   - Work the memory says is planned for this PR and isn't in the diff.
   - A follow-up, question or review finding that was deferred and has no ticket or reply.
4. Memories can be stale. Before reporting one, check it against the PR, the code or the ticket. If it no longer holds, say it looks stale instead of calling it a blocker, and don't edit the memory.

If nothing in memory mentions the PR, say that in one line.

## 5. Merge state

From step 1, with no extra calls, also report: draft, failing or still-running checks (name each one), missing approval, merge conflicts, branch behind base.

## 6. Report

Lead with the verdict in one line: **Ready to merge** or **Not ready: N things left**.

Then one numbered list of what is left, most blocking first. For each item say what it is, who needs to act, and link the comment or check. Keep things that don't block (reminders, stale memories, resolved-but-worth-a-look threads) in a separate short list after it, continuing the numbering.

Only call the PR ready when steps 2 to 5 found nothing blocking. If a step couldn't be checked (e.g. `gh` failed), say so and don't call it ready.
