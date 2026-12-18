---
name: slack-reply-drafts
description: Personal style preference for Slack messages and thread replies drafted for this user to send under their own name — no pleasantry opener, numbered lists instead of bullets, no clauses the thread already makes obvious, team-priority suggestions phrased as "we should consider". Only relevant when drafting a Slack message or reply, not for PR descriptions, docs, or chat answers.
---

When drafting a Slack message or thread reply for the user to send:

1. Start with the substance. Don't open with a pleasantry or acknowledgement
   such as "Yes, happy to" or "Sure thing".
2. When the message has a list, use a numbered list (1., 2., 3.), not
   bullets.
3. Cut any sentence or clause the reader can already infer from the thread
   or from the rest of the message. If a ticket is described as blocked by
   another one, don't also spell out that it can't merge until that one
   lands.
4. When suggesting work that depends on how the team prioritises, phrase it
   as a suggestion for the team ("we should consider fixing X"), not as the
   user's own commitment ("I'd fix X in the meantime").

This came from one drafting session (2026-12-03) where the user asked for
all four changes to a single thread reply: dropped the "Yes, happy to"
opener, swapped bullets for numbers, removed "it can't merge until
<ticket> switches the views over" as obvious from context, and rewrote the
closing "I'd fix <ticket> on its own in the meantime" as "we should
consider fixing <ticket>". Item 4 rests on that single wording change.

The scope is Slack drafts. Whether the numbered-list preference extends to
other writing has not been confirmed by the user.
