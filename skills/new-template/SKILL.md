---
name: new-template
description: Create a new kind of piece for a brand on apex, such as a new Reel layout, carousel slide, card or email GIF, by having apex write a template or writing one yourself. Use when someone asks for a format the brand has no template for yet, or wants to change how a template looks for every future piece.
---

# Make a new template on apex

A template is a coded layout for one kind of piece, with named props (headline, steps, a photo). Once a person
applies it, every piece made from it follows the same layout. New templates and new template versions are
proposals: **a person applies them**.

## Describe the format first

Agree with the person, briefly:

- **Kind and size**: video (Reel or story 1080x1920), image (post 1080x1350, square 1080x1080) or GIF (email
  600x400, looping, under 1 MB).
- **Length** for video (1-60 seconds) or GIF (1-8 seconds).
- **What changes each time** (the props): for example a hook line, three steps, a call to action, a product photo.
  For each image, say where it sits and what it shows (for example "a full-bleed photo behind the headline" or "a
  screenshot above the text"), so the template's image slot says what goes there.
- **What stays fixed**: layout, logo placement, motion.

## Have apex write it (default)

Call `chat` with the brand id and a precise description, for example: "Make a template called 'Three steps reel':
a 1080x1920 video, about 10 seconds at 30fps. A hook line, then three numbered steps that each animate in, then an
end card with the logo and a call to action." The engine writes the template, renders a sample and returns a
proposal.

Leave `effort` at medium. High can use up to 200 credits for one request and take many minutes, so use it only for
complex work (custom illustration, many animated scenes), and only after telling the person that, and how many credits
they have left (`get_credits`), and hearing yes. For a complex template, ask for one scene first and add the rest in later messages.

If it answers `status: "working"`, check with `get_thread` and `wait: 25` up to three times, then stop: tell the person
it can take several minutes, and check again when they next write.

To change an existing template, call `chat` with what should change, or read it with `get_template` and describe
the change against its current props.

## Write it yourself

When the person wants you to design it, or has their own design skills for you to follow: call `template_guide` for
how to write one that renders well, and read `get_template` on a similar template, if there is one, for the contract
and code shape. Then call `propose_template` with kind, size, fps, seconds, props, sample props and the TSX. Fix
whatever the check or type-check reports and try again.

Sample props are used only for the sample render. An optional prop a piece leaves out reaches the component as
`undefined`: draw nothing for a missing text, list or image, use a neutral fallback for a style choice, and never
put sample wording in the code.

Draw text whose length varies with the kit's `FitText` (`propose_template` shows how). It picks the largest size that
fits the box, and refuses the render when the text would be too small to read, so try a sample near `max_chars`.

## Reply

Show the sample render from the result, list the template's props, and say a person must apply the proposal
before pieces can be made from it.

Once it is applied, offer to make the first real piece from it (the `make-media` skill): the sample only shows the
layout.
