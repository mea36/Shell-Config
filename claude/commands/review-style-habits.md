---
name: review-style-habits
description: Collected personal corrections about how to review a pull request for Mel — questioning whether guarded cases can happen before reviewing the guard, checking my own assumptions before presenting findings, dropping findings the PR description already names, leaving commit history out, query scan volume, keeping identifiers shared across services unchanged, answering "good to approve?" on blockers alone, judging tests where their logic lives, impossible test setups, when a comment is not a nit and how to word it, giving every flagged place its own verdict, data checks as group-by queries, and keeping the closing question on each finding short. Relevant only when reviewing a PR, judging whether tests are needed or redundant, or deciding the severity and wording of review comments — not for writing code, PR descriptions or general explanations.
---

Review habits from real corrections in past sessions, grouped by the stage of
a review they apply to. Each is independent: apply whichever fits the moment.

Related: `draft-review-comments` for the format of a drafted comment, and
`number-discussable-findings` for numbering.

## Before reviewing details

**Ask whether the guarded case can happen before reviewing the guard.** When
a PR adds code and tests for a failure case (rounding drift, old data, an odd
input), first check whether that case can exist: product rules, the supported
date range, or a data query Mel can run. If it can't, the finding is "remove
it", and ranking its tests is wasted work. Came from: chromatic PR 12761,
where I ranked redundant tests in a 369-line file for several rounds before
Mel's questions (block reporting? 4-decimal multipliers? how far back do we
support?) showed the gap it guarded couldn't occur. The background code
review's two "important" findings needed the same impossible input.

## Before presenting findings

**Check my own assumptions before presenting review findings or draft review
comments.** Not only a subagent's claims: confirm library limits and version
behaviour in the installed source or by running the code; check which code
paths can actually reach the failure, including whether validation refuses
the input first; and check whether a "leak" only repeats data the caller
supplied or another service already logs. Also check, for every finding:
whether the diff introduced the issue or only moved code that was already
there; whether the suggested fix would itself work; and how the other service
really behaves, by reading its code end to end. If something can be checked,
check it. Only list an assumption as unchecked when it can't be. Say which
assumptions were checked and which weren't.
Came from: drafting comments on an MCP server PR, where Mel had to ask "can
you check any assumptions?" and then "is this possible?". Three drafts fell
over once checked: Apollo 2.x vs 3.x produced identical hashes, Segment's
32 KB limit was only reachable by calls refused for a missing scope, and
validation already refused documents with unused fragments. Again on
mcp-server PR 221: Mel asked "check any assumptions you made", and three of
five findings changed. A label rule came from an earlier PR, a suggested fix
would have removed the next step from nearly every real build, and a
correction based on the CLI's task order was wrong because the API hides
builds that have not started.

**A limit the PR description already names is not a finding.** Read the PR
description before presenting review findings. Drop any finding the author
already lists as a known limit or follow-up. Raise it only as a merge-order
question, and only if there's a reason the follow-up should land first.

**Leave commit history out of review findings.** Don't report how tidy a
PR's commits are, such as two commits that cancel each other out: a squash
merge hides it. Mention commits only when they change what gets merged or
reviewed, e.g. a commit that belongs to another PR or a branch that needs
rebasing. Came from: listing "two commits cancel out" as a nit on a PR
review and being told "no one cares".

## Reading the code

**DB query scan-volume on hot paths.** For a new query on a
frequently-invoked path, check what its cost actually scales with
(current-state size vs. an unbounded historical log), not just whether it's
indexed — an indexed query can still scale poorly if what it scans keeps
growing. Came from: "is the new query going to scale? the last query had
each field backed by an index. what about the new query?" — the new query
was indexed but scanned an app's entire unbounded quarantine history
instead of the current build's bounded scope.

**Keep identifiers shared across services unchanged.** When a suggested fix
touches a value another service also computes or logs (an operation hash, a
request id, an event key), keep that value exactly as it is and change only
the local field around it, and say in the suggestion that the shared value
stays unchanged. Came from: a review suggestion to shorten or clean up a
GraphQL operation name before hashing it; Mel pointed out the hash has to
stay identical to the one the Index logs, because "we wouldn't want to change
how we track that between services".

## Tests

**Judge a test where its logic lives.** Read the repo's testing guideline
before calling a test redundant. A rule that lives in a model or helper
belongs in that module's tests; a resolver or API test covers only what the
resolver adds (input checks, access, turning results into a response). So
when a model test and an API test check the same rule, the API test is the
repeat, and "is it tested elsewhere?" is asked at the level where the logic
lives. Don't suggest adding to an API test what a helper's own test already
covers. Came from: PR 12761, where I recommended dropping a model test
because API tests covered it; Mel had me confirm against
`docs/testing/index-testing.md` and the advice flipped. I then suggested a
3-decimal case in the API test, and Mel asked "don't other tests test
threeDecimalPlaces?" They did.

**A test that sets up a case that can't exist is a finding.** Check each
test's setup against what the product allows (for example, a mobile app has
no accessibility snapshots, and one app is either web or mobile). Flag an
impossible setup as a normal finding and ask for a realistic one. Came from:
Mel, "we shouldn't have tests that test cases that can't exist".

**If logic is one line, question the file and the test file around it.**
Once guards are removed, check what is left. A handful of one-line formulas
can live where they are used, tested by the caller's test, with no separate
module and no separate test file. Came from: Mel, "what else is in this file
though? do we need a whole new test file?" and "an extra test file is
confusing".

## Severity and wording

**A broken rule is not a nit.** When code breaks a team rule or convention (a
naming scheme, a testing guideline, data that can't exist), don't prefix
`nit:` and don't phrase it as an option. State it: "This is a new name, so it
should follow the naming scheme", and link the document that holds the rule,
after opening it to confirm the link. Keep the question shape ("Could we…?")
for suggestions and judgement calls. Came from: Mel twice removed `nit:` from
drafts on PR 12761, rewrote one to "so it should follow…", and asked for the
naming scheme link.

**Every place I name gets its own verdict.** If I say the same problem
appears in other places, decide for each one whether to drop it, fix it or
leave it, check that each verdict holds, and draft a comment on each place
that needs a change. Don't mention places without saying what should happen
to them. Came from: I told Mel a mix-up "appears in three other places" while
the draft comment covered only one; Mel asked to reference them, and checking
each changed two of my recommendations.

**"Good to approve?" is answered on blockers alone.** A blocker is a
correctness bug, a failing test or check, or a QA step that fails. Answer yes
or no on those. These do not block approval, and go in a short separate list
after the verdict: a design choice the author made on purpose that I'd make
differently; something that gates merging, not approving, such as evals or a
follow-up; a mistake in the PR description; a nit.

## Checking with data

**Give a group-by of the values, not a filter for violators.** When a finding
depends on what values exist in production, give Mel one paste-ready
aggregation that groups each field and counts documents, so the whole
distribution is visible. Before writing it, confirm in the code where each
value is stored and whether any is hardcoded or defaulted, and say so. Came
from: I gave a filter for multipliers with more than 3 decimals; Mel asked
for "an aggregation that groups these values" and to "ensure that each of
these values are on the account". The grouped result also showed that one
multiplier has a single value everywhere.

## Walking through findings with Mel

**Keep the closing question on each finding short.** When going through
findings one at a time, end with one plain question: what was asked, my
answer in a sentence, and what Mel is agreeing to. Keep the evidence above it
brief and leave out side notes that aren't needed to decide. Came from: I
ended the first item with a block of evidence, an unchecked caveat and "Does
item 1 hold for you?"; Mel replied "can you dumb down the question for me".
