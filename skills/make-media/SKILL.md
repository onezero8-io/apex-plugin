---
name: make-media
description: Make or revise brand media with apex, such as a Reel, story, carousel, post, card or email GIF, from a brand's own templates. Use when someone asks for a piece of social or email media for a brand on apex, or asks to change one apex already made.
---

# Make media with apex

apex renders brand media from a brand's applied templates. You never draw the piece yourself: you choose a
template, fill in its props, and apex renders it in the brand's colours, type and voice.

## Find the brand

1. Call `list_brands`. If the person has more than one brand and did not name one, ask which.
2. If the brand is not ready (no applied version), stop and say so: a person must apply its brand version first
   (see the `set-up-brand` skill).

## Choose how to make it

- **Let the engine do it (default).** Call `chat` with the brand id and the request in the person's own words,
  for example "A Reel announcing our spring sale, ends Sunday". The engine picks the template, writes the props,
  checks the brand's rules and renders. Pass `thread_id` from the reply to continue, and `asset_id` when the
  request is about an existing piece.
- **Fill a template yourself** when the person has given you exact wording or you need precise control:
  1. `list_templates` for the brand; pick the one whose kind and size fit (Reel or story 1080x1920, portrait post
     1080x1350, square 1080x1080, email 600x400).
  2. Build the spec: `{"template": "tpl_...", "template_version": n, "props": {...}}`, with every required prop and
     no prop longer than its `max_chars` or `max_items`.
  3. For an image prop, upload the image first with `upload_image` and use the returned `img_...` id.
  4. Call `check_spec`. Fix every problem it reports and check again; never argue with a brand rule.
  5. Call `create_asset` with a name the person can find it by.

## Revise a piece

1. `get_asset` to read the current spec. Change only what was asked.
2. `check_spec`, then `revise_asset` with a short note of what changed. Earlier versions are kept.
   Or call `chat` with the `asset_id` and the change in plain words.

## Reply

- Say what you made and give the preview link from the result. One or two sentences.
- If the person states a lasting preference ("always", "never", "from now on"), make the change on this piece, then
  call `propose_guidance` and tell them it was proposed for a person to apply, not applied.
- Renders cost credits (image 1, GIF 2, video 1 per second). If apex refuses for lack of credits, say so and give
  the billing link from `get_credits`; don't retry.
- If apex gets in the way (an error you can't fix, a result that's wrong, something it can't do) or the person has
  an idea, offer to send it to the apex team with `send_feedback`: `kind` (bug, idea, praise, other), the `message`
  in their words with the error text for a bug, and `about` (the tool, brand or asset). Send it only if they agree.
