---
name: split-into-reviewable-commits
description: Only for when Mel asks to break uncommitted or committed work into small commits to review one at a time. Lays out each commit in the working tree for review before it's committed; Mel commits.
---

Mel reviews each commit in the working tree **before** it's committed, then commits it themselves.

1. Propose the split first: a numbered list of commits (title, files, and which hunks when a file spans commits). Each commit should build and pass its own tests. Wait for approval.
2. Put only the first commit's changes in the working tree, unstaged. Hold every later commit back with `git stash push -u -m "<ticket> commit <n> (<title>), held back for review" -- <paths>`, and record the hash straight away (`git rev-parse stash@{0}`). If a file spans commits, stage or stash by hunk (`git hash-object -w` + `git update-index --cacheinfo`) rather than whole files.
3. Show the commit: files, what changed, test/typecheck/lint results, and a suggested commit message (no co-author trailer).
4. Wait. Mel may leave `// @claude` notes: grep the worktree for them and answer each one before anything else.
5. When Mel says "committed", check `git log`, then bring out the next commit with `git stash apply <hash>`, and drop only that entry (find its `stash@{n}` by hash). Never use a bare `git stash pop`: every worktree shares one stash list.
6. If Mel's editor reformatted unrelated lines, revert just those hunks before they commit.
7. Never commit, stage or push yourself unless Mel asks for that specific commit.
