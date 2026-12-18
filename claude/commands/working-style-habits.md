---
name: working-style-habits
description: Collected personal working-style corrections from past sessions, grouped by category — collaboration & trust (external context vs. the user's stated position, trusting deliberate user edits, not anchoring a new feature on a different existing one), implementation hygiene (post-pivot abstraction audit), scope discipline (not bundling unrequested fixes into requested work, minimising the diff for human review), testing philosophy (discarded-vs-shipped, understanding a test before changing it), code style (await-chaining, spy variables named with a Spy suffix), and communication discipline (closing open questions, looking for an existing ticket before creating one). Review habits are in review-style-habits. Relevant during iterative implementation or when a disk-change notice appears — not for simple one-shot tasks.
---

Working-style habits from real corrections in past sessions, grouped by
category. Each is independent — apply whichever is relevant to the moment,
not all at once.

## Collaboration & trust

How to weigh external information and the user's own actions against your
own assumptions.

**External context vs. the user's stated position.** When a fetched
external source (a Slack thread, a doc) conflicts with a design position the
user already stated, surface the conflict and confirm before replanning
around it — don't let it silently become the new source of truth. Came
from: fetching a Slack thread mid-design-discussion and reorienting the
whole plan around it without flagging the conflict — "it feels like you let
the slack thread override our previous conversation."

**Trust deliberate user edits.** When a disk-change reminder flags a file
changed outside your own edits and something expected is missing, don't
assume you broke it — check for a deliberate user edit before "restoring"
it. Came from: re-adding a comment the user had intentionally deleted,
twice — "the comment was removed bc i didn't want it."

**Don't anchor a new feature on a different existing one.** Two mechanisms
can share implementation plumbing (the same write path, the same status
checks) while answering genuinely different questions. Reason about a new
feature's design from its own requirements — don't cite an existing,
different feature's behavior as justification just because the code paths
overlap. Came from: repeatedly justifying an issue-rate design by pointing
at how a different, existing streak counter already worked — "can you stop
comparing to what stable streak does? stable streak is different."

## Implementation hygiene

**Post-pivot abstraction audit.** After a mid-task design pivot, re-check
every abstraction/helper introduced under the earlier approach for whether
it's still justified — don't leave cruft from the discarded approach just
because it still compiles. Came from: the same "why did you create X, is
that necessary?" correction happening three times in one session as one
abstraction was built on top of another that had already been superseded.

## Scope discipline

**Don't bundle unrequested fixes into requested work.** When doing scoped
work (e.g. "add tests for these two findings") and an unrelated issue turns
up along the way (a pre-existing type error, a bug in a file not part of
the ask), stop and ask before fixing it — even if the fix seems necessary,
such as for the build to pass. Don't fold it silently into the requested
change. Came from: fixing an unrelated pre-existing TypeScript error in a
model file while adding tests the user had asked for — "I told you not to
make the change to the test model."

**Minimise the diff for human review.** When editing, change only the lines
the change needs. In prose (tool descriptions, comments, messages), reword
only the sentence whose meaning changes, and keep the neighbouring lines'
wording, line breaks and order. Leave out incidental refactors (new variables
replacing untouched expressions, extracted constants, reshaped expressions)
and don't move code unless the change requires it. Before finishing, read
`git diff` as a reviewer would and revert any hunk the change doesn't need.
Came from: an MCP server PR where a tool description was rewritten line by
line, including lines whose meaning didn't change, and small refactors were
mixed into the behaviour change — "needlessly hard to review with human eyes".

## Testing philosophy

**Discarded approach ≠ bug.** An approach reconsidered and replaced
mid-iteration, before it was ever shipped or merged, isn't a "bug" — don't
propose a regression test for it. Regression tests protect behavior that
was actually live. Came from: framing a corrected pre-merge design as "the
bug you caught" — "this wasn't a bug, so i don't think it needs test."

**Understand a test before changing it.** Before editing a test or
suggesting a change to one, read what it asserts and work out which parts
are setup and which are the behaviour under test. Only then propose a
change. Came from: proposing to lower the snapshot limit in a slow
billing-threshold test — "the snapshot load is important. it's part of the
test." The fix was a factory for the prior usage and a real build for the
crossing, a pattern the file already used.

## Code style

**Await-chaining.** Avoid `const x = (await fn()).prop` — await into a
plain variable, access the property at the point of use. Stated directly as
a dislike of inline await-then-dot-access chaining.

**Spy variables end in `Spy`.** Name a variable that holds a `jest.spyOn`
(or `vi.spyOn`) result after the method plus `Spy`, e.g.
`listVisibleCustomerInvoicesSpy`, so an assertion reads as being about the
spy. Apply it to spies the change adds or touches; leave others alone. Came
from: a `// @claude` note on a test, "can you label these as spies, ie
listVisibleCustomerInvoicesSpy", then the same for every spy the PR created.

## Communication discipline

**Close the loop on open questions.** Don't let a direct question go
unanswered when the conversation moves on to other work — come back and
explicitly close it once able to, rather than leaving it to be re-asked.
Came from: starting to answer a DB-round-trips question, getting pulled
into unrelated work, and having to be asked "did you answer my question
about trips to the db?"

**Look for an existing ticket before creating one.** Before creating a
ticket, read the project's notes for the feature and search the tracker for
one that already covers it, by the code names involved and by plain words
for the symptom. Say what the search found before drafting. Came from:
creating API-1357 for a 10-invoice cap that API-1318 already covered and
that the feature's own notes named; the two tickets also disagreed on scope,
and the new one had to be marked as a duplicate.
