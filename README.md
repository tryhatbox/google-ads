# Hatbox Google Ads Spy

See the Google ads your competitors pay for, with their headlines and offers, before you spend a dollar.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/google-ads
```

Type it with the slash: `setup tryhatbox google-ads` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/google-ads`.
It asks for your email, connects Google Ads Spy and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/google-ads](https://tryhatbox.com/google-ads).
Claude Code plugin: `/plugin marketplace add tryhatbox/google-ads`, then `/plugin install hatbox-google-ads@hatbox-google-ads`, then say
`set up hatbox google ads spy`.

## What you can ask

- "What Google ads is Ridge Wallet paying for right now? Show me their headlines and offers."
- "Compare the Google ads Hims and Roman are running: who has the better offer, and what could I say that they don't?"
- "Open the page Ridge's newest Google ad sends people to and tell me the offer, price and guarantee."

## How it works

Google Ads Spy is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1 credit for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:google-ads:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/google-ads) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
