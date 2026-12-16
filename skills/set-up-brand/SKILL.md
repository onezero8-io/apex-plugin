---
name: set-up-brand
description: Set up a brand on apex, or change an existing brand's colours, fonts, logos, voice or rules. Use when someone wants to add their brand to apex, start making media for a new brand or client, or update a brand's look or voice.
---

# Set up a brand on apex

A brand on apex is versioned: colours, fonts, logos, voice and rules. You create a version with `create_brand`;
apex renders a brand sheet and returns a proposal. **Nothing can be made with it until a person on the team applies
it.** Never apply it yourself unless the person explicitly tells you to.

## Gather the brand

Work from what the person gives you: a brand guide, a website, files, or their answers. Ask only for what is
missing. Do not invent brand facts.

- **Colours**: roles to hex, for example `{"ink": "#111111", "paper": "#F2E9DF", "accent": "#6F27D4"}`. Name roles
  by use, not by colour.
- **Fonts**: roles to `{"family": "<a Google font>", "weights": ["400", "700"]}`, or `{"stack": "Helvetica, Arial,
  sans-serif"}` for a system stack. Only weights the family actually has.
- **Logos**: roles to SVG text; include `primary`. Plain SVG only: no scripts, no external links or images.
  A single-colour logo can't show on both light and dark backgrounds, so give each logo as two roles: `<role>` for
  light backgrounds and `<role>OnDark` for dark ones, for example `primary` (the black or colour version) and
  `primaryOnDark` (the white or light version). The brand sheet shows each on its own background, and the formats
  pick the right one. If the brand has only one version (common when it comes from a website), use it as
  `primary`, and when it is a dark logo of one or two flat colours, make `primaryOnDark` from the same SVG with its
  dark fills recoloured to white or the brand's lightest colour; tell the person you made it, since they approve
  it with the brand. For a detailed or photographic logo, ask them for a light version instead.
- **Voice**: a short brief on how the brand writes, which the engine follows.
- **Rules** (optional): `{"banned": [...words or phrases never used], "max_headline": <characters>}`.
- **Formats** (optional): built-in formats the brand uses (`reel`, `carousel`, `email_gif`). Most brands use
  templates only.

## Create it

1. For a new brand, call `list_teams` and confirm which team owns it if there is more than one.
2. Call `create_brand` with `name` (new brand) or `brand_id` (next version), the fields above, and a `note` saying
   what this version is or what changed. For a new version, start from `get_brand` and change only what was asked.
3. If apex refuses (for example a font weight that doesn't exist, or a bad SVG), fix it and try again.
4. Read `advice` in the result: things apex allows but that will probably look wrong (such as no `primaryOnDark`
   for a brand that uses the built-in formats). Fix them if you have what's needed, or tell the person.

## Reply

Show the brand sheet link from the result and say plainly that a person on the team must apply the proposal
(by telling you to, which is `apply_proposal`) before media can be made with it.

Once it is applied, say what comes next: a new brand has no templates, so ask what they want to make first and follow
`new-template` for that format. After that, pieces take one request each.
