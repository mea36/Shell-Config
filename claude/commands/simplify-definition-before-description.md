---
name: simplify-definition-before-description
description: Only for when writing or workshopping an API field description that has started listing exceptions or caveats. Look for a simpler definition of the field before adding more wording.
---

When a field's description needs a list of exceptions ("…including X, except Y and Z, and not W until…"), the field's definition is probably the problem, not the wording.

1. Write down what the field actually counts or returns today, from the code.
2. Look for a definition that needs no caveats: drop an overlapping part into its own field, or exclude the case that needs explaining. Example: a `buildCount` that included skipped builds needed caveats about billing, reruns and skipped builds. Defining it as "the number of builds counted towards billing", with skipped builds only in `skippedBuildCount`, made the description one sentence, and the two counts add up to the old total.
3. Check what the change breaks: other callers of the same value (change it in the resolver, not shared code, if others rely on it), tests, comparisons people make (QA steps, "matches the report" claims), and the proposal or spec text.
4. Offer the redefinition alongside the best caveat-based wording, and let Mel choose.
