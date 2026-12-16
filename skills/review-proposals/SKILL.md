---
name: review-proposals
description: Review what is waiting for a decision on apex (new brand versions, templates and standing guidance) and apply or reject each one when the person decides. Use when someone asks what needs approving, wants to see pending proposals, or says to apply or reject one.
---

# Review proposals on apex

apex never changes a brand on its own. Brand versions, templates and standing guidance arrive as proposals, and a
person on the team decides. Your job is to make each decision easy, not to make it.

1. Call `list_proposals` (for one brand, or all the person's brands).
2. For each, show what it is and what it changes, with its sample render or brand sheet link. For a template,
   name its props; for guidance, quote it; for a brand version, say what differs from the one in use
   (`get_brand`).
3. Ask the person to decide. Call `apply_proposal` or `reject_proposal` **only on their explicit decision** for
   that proposal; pass their reason when rejecting.
4. After applying, say what is now in use: the new brand version, the template that can now be used, or the
   guidance the engine will follow from now on. Then offer the next step: after a brand, its first template
   (`new-template`); after a template, a piece made from it (`make-media`).
5. Pass the person's reason, and `on_behalf_of` when you act for someone, on apply as well as reject: apex
   records who decided, when and why, and shows it as each proposal's `decision`.

When someone asks who changed a brand or template, or when, read the `history` from `get_brand` or `get_template`:
each version carries the `decision` on its proposal (applied or rejected, by whom, when and the reason).
