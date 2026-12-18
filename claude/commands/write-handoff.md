---
name: write-handoff
description: How to write a handoff doc so another agent can pick up in-progress work. Use only when Mel asks for a handoff doc or handoff notes for another agent (e.g. "write a handoff doc for my implementation agent"), not for PR descriptions, plans, status updates or summaries in chat.
---

When Mel asks for a handoff doc for another agent:

**Where it goes.** Write one file, `.claude/<ticket>-<topic>-handoff.md`, in the repo's main checkout, next to the other handoff and plan files, e.g. `.claude/api-1288-review-comments-handoff.md`. It is a working file, not something to commit.

**Check the state first.** Before writing, look at the worktree and the PR as they are now: branch, last commit, what is uncommitted, staged or pushed, and whether the PR head matches. Don't describe the state from memory of earlier in the session.

**Sections, in this order.** Leave out a section that would be empty.

1. **Title and one line of context.** The date, who it is for, and the PR or ticket with a link. If this handoff replaces an older one, name the older file and say what it is still good for.
2. **Where things are.** The worktree path, the branch, the last commit, what is uncommitted or unpushed, and the state of the PR (draft, approved, deployed commit).
3. **Rules.** Carry over the standing rules the next agent must follow in this repo. Always include:
   - Commit, stage or push only when Mel asks for that exact action.
   - Post to GitHub, Linear, Slack or Notion only when Mel asks for that exact post.
   - Any command quirk found during the session that the agent would otherwise trip over.
4. **What changed and why.** One subsection per change: the problem it solves, what the code does now, the files, and the tests added. Say which new tests were checked to fail without the fix.
5. **Verification done.** The commands that ran and their results. Say plainly what was not run.
6. **Still to do.** A numbered list. For each item, say whether it needs Mel's go-ahead first.
7. **Open decisions.** Things Mel hasn't decided, with the options, what each would take, and any recommendation already given. Tell the agent to ask before acting on them.
8. **Drafts.** Replies, ticket text or commit messages that are written but not posted, each in a fenced block, with where it goes.
9. **Facts established.** Things found out during the session that the agent shouldn't have to re-derive, with how they were confirmed.
10. **Decided: don't reopen.** Earlier decisions and dropped findings, one line each, so the agent doesn't raise them again.

**Write it for a reader with none of this session's context.** Use full paths, real ids and links. Define any name coined during the session or don't use it. Say what was observed separately from what was inferred.

**After writing, tell Mel in chat:**

- the file's full path, and what each section covers in a line
- which statements in the doc are your reading rather than something Mel said, so Mel can correct them before handing it over
- anything left out on purpose

Came from: Mel asking four times in one session for "a handoff doc for my implementation agent" on PR 12719. The structure above is the one those handoffs settled on. Mel confirmed the commit rule: the next agent commits and pushes only when asked.
