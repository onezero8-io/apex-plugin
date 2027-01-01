---
name: get-started
description: Take someone from nothing to a finished piece of brand media on apex, covering the whole process of brand, template, then piece. Use when someone is new to apex, asks how it works or what to do next, wants media for a brand with no applied version or no templates yet, or is stuck partway.
---

# From a brand to a finished piece

Three things, always in this order. Each needs the one before it.

| | What it is | How often | Made with | Ready when |
|---|---|---|---|---|
| **Brand** | Colours, fonts, logos, voice and rules | Once, then new versions | `create_brand` | a person applies it |
| **Template** | The layout for one kind of piece, such as a three-step Reel | Once per format | `chat` (or `propose_template`) | a person applies it |
| **Piece** (apex calls it an asset) | A template filled with words and images, rendered to files | Every time | `create_asset` (or `chat`) | it renders |

Brands and templates are proposals until a person decides. **A new brand has no templates**, so its first piece
always needs a template first, unless the brand offers built-in formats (`formats` in `get_brand`).

## Find where they are

Don't ask the person; look, then start at the first step that isn't done.

1. `list_brands`. No brand, or none for this work: start at step 1. Several: ask which.
2. The brand isn't ready: it has no applied version. Find its proposal with `list_proposals`, show the brand sheet
   and ask for a decision.
3. `list_templates` for the brand. None applied that fits the format they want: start at step 2. One waiting in
   `list_proposals`: show its sample and ask for a decision.
4. An applied template fits: go to step 3.

Then tell them in a sentence where they are and what is left, for example: "Your brand is ready. Next we need a Reel
template, then I can make the Reel."

## The steps

**1. Brand.** Follow `set-up-brand`. Finish with the brand sheet and the question: apply it, or change something?

**2. Template.** Follow `new-template`. Make the template for the piece they actually want, not a set of them. If
they only said "a post about our sale", suggest one format and what would change each time, and check that with them.
Finish with the sample and the question: apply it, or change something?

**3. Piece.** Follow `make-media`. Gather what it needs first: the message, the call to action, any date or price,
and an image if the template takes one. The words can be theirs, yours or apex's. Finish with the preview link and
the file links.

**4. Check and revise.** Before calling it done, look at the result: is every name, date and price right, is any
optional text missing, does each image match its words? Fix what is wrong, then ask the person what they would
change. Revise until they say it is right. Earlier versions are kept.

It is finished when the person is happy with it and has the preview link and the files (`file_urls` in the result).
apex doesn't post it for them.

## Keep it moving

- End every step with what was made, the link to look at, and the one thing you need from them next.
- Apply a proposal only when the person clearly says to apply that one. Asking for a piece is not a yes to its
  template. Once applied, carry straight on to the next step.
- Say before a template or a long video that it can take a few minutes. If `chat` returns `status: "working"`, wait
  and call `get_thread`; don't send the request again.
- Renders and conversation use credits. `get_credits` says what is left.
- The next piece in the same format starts at step 3. Say so once the first is done.
