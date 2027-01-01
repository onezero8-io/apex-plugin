---
name: make-media
description: Make or revise brand media with apex, such as a Reel, story, carousel, post, card or email GIF, from a brand's own templates. Use when someone asks for a piece of social or email media for a brand on apex, or asks to change one apex already made.
---

# Make media with apex

apex renders brand media from a brand's applied templates. You never draw the piece yourself: you choose a
template, fill in its props, and apex renders it in the brand's colours and type.

## Find the brand

1. Call `list_brands`. If the person has more than one brand and did not name one, ask which.
2. If the brand is not ready (no applied version), stop and say so: a person must apply its brand version first
   (see the `set-up-brand` skill).
3. If no applied template fits the format asked for, the template comes first: say so and follow `new-template`.
   A new brand has no templates (some use built-in formats: `formats` in `get_brand`). For someone new to apex, `get-started` covers the whole way from brand to piece.

If you already hold an id, read that one record instead of the whole list: `list_brands` with `id` (`brd_...`), or
`list_assets` with `id` (`ast_...`, no `brand_id` needed). Both find archived records too, and return an empty list
when the id is not in the person's teams. `list_assets` needs `brand_id` or `id`; with both, the asset must be that
brand's.

## Choose how to make it

If it isn't clear which the person wants, write it yourself and show them.

- **Write it yourself** when the content comes from the person or from you: they gave you wording, asked you to write
  it, or have their own skills, brand voice or notes for it. Use those to write the piece, then have apex render
  it. What you put in the spec appears exactly as you wrote it. Read the brand's voice and guidance first
  (`get_brand`); if they disagree with what the person asks for, ask them.
  1. `list_templates` for the brand; pick the one whose kind and size fit (Reel or story 1080x1920, portrait post
     1080x1350, square 1080x1080, email 600x400). A piece that needs an image needs a template with an image
     slot: each template's `image_slots` lists the props that take one, whether each is required and what goes there.
  2. Build the spec: `{"template": "tpl_...", "template_version": n, "props": {...}}`, with every required prop and
     no prop longer than its `max_chars` or `max_items`. An optional prop you leave out renders empty, never as the
     template's sample, so give every optional prop the piece should show.
  3. For an image prop, use an image the brand already has (`list_uploads`) or upload one with `upload_image`, and
     use its `img_...` id. See "Images" below for where images come from.
  4. Call `check_spec`. Fix every problem it reports and check again; never argue with a brand rule.
  5. Call `create_asset` with a name the person can find it by.
- **Ask apex to come up with it** when the person has an idea but no content, and wants apex to do the creative work.
  Call `chat` with the brand id and the request in the person's own words, for example "A Reel announcing our spring
  sale, ends Sunday". The engine picks the template, writes the props, checks the brand's rules and renders. Pass
  `thread_id` from the reply to continue, and `asset_id` when the request is about an existing piece.
  If part of the wording is fixed, put it in quotes and say it is final: apex uses it as given.
  A long request (several pieces, or a new template) may come back with `status: "working"`. Don't send it again:
  call `get_thread` with the `thread_id` and `wait: 25`, up to three times, until the status is `done` (or `failed`);
  its reply, assets and previews are the turn's result. If it is still working after that, stop checking: tell the
  person what it is doing and that it can take several minutes, and check again when they next write. Every check
  uses up their allowance in this tool.
  Leave `effort` at medium. High can use up to 200 credits for one request and take many minutes, so use it only for
  complex work (custom illustration, many animated scenes), and only after telling the person that, and how many credits
  they have left (`get_credits`), and hearing yes.

If a render is refused with `Text does not fit`, the wording is too long for its box, even when `check_spec` passed
(it only counts characters). Shorten that text and try again; if the person gave exact wording, ask them first. If the
wording can't change, ask apex through `chat` to revise the template, which a person must then apply.

## Images

- Images come from the team: product photos, screenshots, diagrams, photos of people and places they have the
  right to use. Upload them with `upload_image`, with a name and a `description` of what each shows ("Balcony at
  dusk, looking north along the beach"), so the engine can tell them apart and pick the right one for each scene.
  If an upload's name or description doesn't say what it shows, fix it with `update_upload` rather than explaining
  ids in the chat message.
- Follow the brand's guidance on imagery (`get_brand`). Many brands rule out stock photos and AI imagery: never
  suggest them, search the web for them, or generate them unless the guidance allows it.
- If a piece needs an image and none of the brand's uploads fits, say what image it needs and ask the person for
  one. Don't fill the slot with an unrelated upload.
- If no applied template has an image slot for the layout asked for, say so and offer a new template (the
  `new-template` skill).

## Revise a piece

1. `get_asset` to read the current spec. Change only what was asked.
2. `check_spec`, then `revise_asset` with a short note of what changed. Earlier versions are kept.
   Or call `chat` with the `asset_id` and the change in plain words.

## Reply

- Check the result first. If you can view images, open its `review_url`, one image that shows the whole piece. Names,
  dates and prices are right, no text is missing, and each image fits its words.
- Say what you made and give the preview link from the result, then ask what they would change. One or two
  sentences. The piece is finished when they are happy with it.
- If the person states a lasting preference ("always", "never", "from now on"), make the change on this piece, then
  call `propose_guidance` and tell them it was proposed for a person to apply, not applied.
- Renders cost credits (image 1, GIF 2, video 1 per second), and so does each `chat` request (its `credits_used`). If apex refuses for lack of credits, say so and give
  the billing link from `get_credits`; don't retry.
- If apex gets in the way (an error you can't fix, a result that's wrong, something it can't do) or the person has
  an idea, offer to send it to the apex team with `send_feedback`: `kind` (bug, idea, praise, other), the `message`
  in their words with the error text for a bug, and `about` (the tool, brand or asset). Send it only if they agree.
