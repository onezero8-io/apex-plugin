# apex plugin

Make brand media with [apex](https://apex.onezero8.app) from your AI tool: Reels, stories, carousels, posts
and email GIFs, made from your brand's own templates in its colours, type and voice.

The plugin connects the apex MCP server and adds five skills:

| Skill | What it does |
|---|---|
| `get-started` | Takes you from a new brand to a finished piece, one step at a time. |
| `make-media` | Makes a new piece or revises one, from the brand's templates. |
| `set-up-brand` | Sets up a brand, or its next version: colours, fonts, logos, voice and rules. |
| `new-template` | Makes a template for a new kind of piece, written by apex or by your own assistant. |
| `review-proposals` | Shows what is waiting for a decision, and applies or rejects it when you decide. |

You need an apex account: [create one](https://apex.onezero8.app/accounts/signup/) (the first 30 days are free).

## How it works

1. **Brand**: your colours, fonts, logos, voice and rules. Set up once.
2. **Template**: the layout for one kind of piece, such as a three-step Reel. Made once for each format you want.
3. **Piece**: a template filled with your words and images, rendered as a video, image or GIF. Ask for as many as
   you like, and ask for changes until each is right.

Your assistant can write the content with your own skills and notes, and apex renders it word for word. Or ask apex to
come up with it.

Brands and templates are proposals: you look at a sample, and nothing is made with one until you apply it. A new
brand has no templates, so make one before your first piece. Not sure where to start? Say "Help me get started with
apex".

## Install

**Claude Code**

```
/plugin marketplace add onezero8-io/apex-plugin
/plugin install apex@onezero8
```

Then run `/mcp`, pick apex and choose Authenticate to sign in. The skills are `/apex:make-media` and so on, and
Claude also uses them on its own when a request fits.

**Claude (web and desktop)**

Open Customize, then Plugins. Choose Add, then Add marketplace, and enter `onezero8-io/apex-plugin`. In the Discover
tab, select apex and choose Add.
apex appears as a connector: connect it and sign in.

**Claude on a phone**

Add the plugin on the web or desktop. To connect apex without it, use `https://apex.onezero8.app/mcp` when the app asks
for an MCP URL; connecting once on a computer is easier.

**Codex**

```
codex plugin marketplace add onezero8-io/apex-plugin
```

Then install apex from the plugin list and sign in when asked.

**Any other AI tool**

Add `https://apex.onezero8.app/mcp` as a remote MCP server and sign in. The skills are plain `SKILL.md` files in
[`skills/`](skills/); copy them wherever yours reads skills.

## Feedback

Tell your agent what went wrong or what would help, and it sends it to the apex team with `send_feedback`.
We read every one.

## Docs

[apex.onezero8.app/docs](https://apex.onezero8.app/docs/) covers getting started, connecting, API keys and every tool.
