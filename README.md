# apex plugin

Make brand media with [apex](https://apex.onezero8.app) from your AI client: Reels, stories, carousels, posts
and email GIFs, made from your brand's own templates in its colours, type and voice.

The plugin connects the apex MCP server and adds four skills:

| Skill | What it does |
|---|---|
| `make-media` | Makes a new piece or revises one, from the brand's templates. |
| `set-up-brand` | Sets up a brand, or its next version: colours, fonts, logos, voice and rules. |
| `new-template` | Has apex write a template for a new kind of piece. |
| `review-proposals` | Shows what is waiting for a decision, and applies or rejects it when you decide. |

You need an apex account: [create one](https://apex.onezero8.app/accounts/signup/) (the first 30 days are free).

## Install

**Claude Code**

```
/plugin marketplace add onezero8-io/apex-plugin
/plugin install apex@onezero8
```

Then run `/mcp`, pick apex and choose Authenticate to sign in. The skills are `/apex:make-media` and so on, and
Claude also uses them on its own when a request fits.

**Claude (web and desktop)**

Open Customize, then Plugins, choose Add marketplace and enter `onezero8-io/apex-plugin`, then install apex.
apex appears as a connector: connect it and sign in.

**Codex**

```
codex plugin marketplace add onezero8-io/apex-plugin
```

Then install apex from the plugin list and sign in when asked.

**Any other MCP client**

Add `https://apex.onezero8.app/mcp` as a remote MCP server and sign in. The skills are plain `SKILL.md` files in
[`skills/`](skills/); copy them wherever your client reads skills.

## Feedback

Tell your agent what went wrong or what would help, and it sends it to the apex team with `send_feedback`.
We read every one.

## Docs

[apex.onezero8.app/docs](https://apex.onezero8.app/docs/) covers connecting, API keys and every tool.
