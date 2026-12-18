---
name: check-notifications
description: Check what is new for Mel on GitHub (PRs to review, reviews and comments on Mel's PRs, mentions, replies to Mel's comments), Linear (unread inbox: assignments, comments, mentions, status changes) and Notion (new comments on Mel's pages, replies, mentions). Use when Mel asks to check notifications, what's new, or whether anything needs their attention.
argument-hint: [since, e.g. "2d" or "2026-12-08"] [github|linear|notion] (defaults to all three, since the last check)
model: sonnet
---

Answer one question: what happened since Mel last looked that they need to act on or know about?

This skill only reads. Never mark a notification as read, reply, react, resolve a thread, approve, or edit a page or issue. Don't offer to either.

## 1. Time window

GitHub and Linear track what is unread, so they need no window. Notion has no read state through the connector, so it needs a cutoff:

1. Use the `since` argument when there is one.
2. Otherwise read the timestamp in `~/.claude/check-notifications-last-run`.
3. If that file doesn't exist, use 7 days ago.

Say which cutoff you used in the report. After reporting, write the time this run started (UTC, ISO 8601) to that file, unless Notion was skipped or failed.

## 2. GitHub

Get the login once, then the unread notifications. Watched-repo noise (`subscribed`) is most of the list, so drop it here.

```bash
gh api user --jq .login

gh api --paginate 'notifications?per_page=50' --jq '.[] | select(.reason != "subscribed") | {id, reason, type: .subject.type, repo: .repository.full_name, title: .subject.title, url: .subject.url, updated_at, last_read_at}'
```

Fetching these doesn't mark anything as read. Never call `PATCH` or `DELETE` on a notification thread.

`reason` says why Mel is subscribed to the thread, not what just happened, and it sticks: a PR Mel wrote can show `comment`, and a PR Mel already reviewed still shows `review_requested`. So look at each PR before sorting it. The PR number is the last part of `url`. Use `last_read_at` as `<since>`; when it's null, use the cutoff from step 1.

```bash
gh pr view <number> -R <repo> --json title,url,author,state,isDraft,reviewDecision,reviewRequests,reviews,comments --jq '{title, url, author: .author.login, state, isDraft, reviewDecision, reviewRequests: [.reviewRequests[] | (.login // .slug // .name)], reviews: [.reviews[] | select(.submittedAt > "<since>") | {who: .author.login, state, submittedAt, body: .body[0:300]}], comments: [.comments[] | select(.createdAt > "<since>") | {who: .author.login, createdAt, url, body: .body[0:300]}]}'

gh api 'repos/<repo>/pulls/<number>/comments?since=<since>&per_page=100' --jq '.[] | {who: .user.login, created_at, path, in_reply_to_id, html_url, body: .body[0:300]}'
```

Run these for several PRs in one Bash call. For an issue or discussion, use `gh issue view` or the notification's `url` the same way.

Ignore anything Mel wrote. Drop a draft PR Mel didn't write, unless a new comment on it mentions Mel. Then put each thread in the first group it fits:

1. **Review needed**: Mel, or a team Mel is on, is in `reviewRequests`, and the PR is open. If Mel already reviewed and was asked again, say "re-review".
2. **Activity on my PRs**: Mel is the author. Report each new review (approved, changes requested, commented) and each new comment, with who and a one-line gist. Fold a bot's comments (CodeRabbit, Greptile and the like) into one line per bot with a count, unless one is a reply to Mel.
3. **Mentions**: a new comment or review body contains `@<login>`, or the reason is `mention` or `team_mention`.
4. **Replies**: someone commented after Mel in a thread on a PR Mel didn't write. For inline comments, `in_reply_to_id` ties a reply to its thread.
5. **Other**: whatever is left that isn't noise, e.g. `assign`, `security_alert`, a PR Mel reviewed that was merged or closed. One line each.

Drop a thread with nothing new from anyone else, e.g. a merged PR where the only activity was the merge of Mel's own PR.

Then catch review requests whose notification Mel already opened:

```bash
gh search prs --review-requested=@me --state=open --draft=false --json number,title,url,repository,author,updatedAt
```

Add any PR not already in group 1 under a "Still waiting on my review" list, oldest request last. Keep bot-authored PRs at the bottom of it.

## 3. Linear

Call `get_notifications` with `unreadOnly: true` and `limit: 50`. While `hasNextPage` is true, pass the `cursor` for the next page. Never call `mark_notification`.

Drop these:

- Every `pullRequest*` type (`category: "reviews"`). Linear mirrors GitHub's PR notifications, and step 2 already covers them.
- Snoozed ones (`snoozedUntilAt` in the future) and archived ones.

Group the rest by issue, so an issue with three notifications is one item, and sort each item into the first group it fits:

1. **Assigned or asked**: assigned to Mel, a mention, a triage or review request on an issue or document.
2. **Comments and replies** (`category: "commentsAndReplies"`): the `subtitle` holds who wrote and the start of the comment. When it's cut off or the item needs the thread to make sense, read it with `list_comments`. Give comments by the `linear` agent or another bot one short line.
3. **Status changes and the rest**: completed, cancelled, reopened, priority or due date changed, subscribed by someone else. One line each.

## 4. Notion

The connector can't read the Notion inbox, so this rebuilds it from comments. Say in the report that it can miss a mention on a page Mel has never edited, and updates that only the inbox shows (page invites, reminders, property changes).

1. Call `notion-get-self` for Mel's user id.
2. Find the pages Mel works on. Run two `notion-search` calls with an empty query, `sort: "last_edited"`, `page_size: 25`, `max_highlight_length: 0`: one with `filters.edited_by_user_ids: ["me"]` and one with `filters.created_by_user_ids: ["me"]`. Keep pages edited in the 30 days before the cutoff or later. Drop databases and duplicates.
3. Call `notion-get-comments` on each page, several per message. Leave `include_resolved` off.
4. Keep a comment when its `datetime` is after the cutoff, it lacks `by-you="true"`, and one of these is true:
   - Mel created the page.
   - The same discussion has a `by-you="true"` comment (a reply to Mel).
   - The comment mentions Mel's user id.
5. Report pending suggested edits (`kind="suggested_edit"`) on pages Mel created the same way.
6. For mentions in page bodies, run one `notion-search` for Mel's first name with `filters.last_edited_date_range.start_date` set to the cutoff date and `sort: "last_edited"`. Report a hit only if the highlight plainly refers to Mel and the page isn't already covered above. Put these in their own "Possible mentions" list, because the search can't tell who wrote the text or when.

If a search filter is dropped for plan reasons, or the connector isn't available, say so and report the other sources.

## 5. Report

Lead with one line of counts, e.g. **3 to review, 2 PRs with new feedback, 1 mention, 4 Linear updates, 1 Notion reply**. If nothing is new anywhere, say that in one line and stop.

Then one numbered list across all sources, in this order: review needed, activity on my PRs, GitHub mentions, GitHub replies, Linear assigned or asked, Linear comments and replies, Notion comments and replies, still waiting on my review, Linear status changes, other, possible Notion mentions. Use a short bold label where the group changes.

For each item give the title as a link, who acted, what they did or asked in one line, and when. Link straight to the comment when there is one. Quote a short comment instead of paraphrasing it.

State every time in the report, the cutoff included, in Mel's local timezone, never UTC. Get the timezone from `date +%Z` on this machine; if that fails, use US Pacific. Write times like "today 8:07am PST" or "Dec 10 12:00pm PST". The sources return UTC, so convert them. Queries and the last-run file stay in UTC.

Name every Linear issue by its identifier and title, e.g. [API-1251: Support the `iss` parameter in OAuth responses](https://linear.app/...), never the identifier alone. This holds when several issues share one line, such as a list of completed issues.

End with the Notion cutoff used and anything that couldn't be checked.
