# Radar Lab

Competitive marketing intelligence powered by real newsletter evidence, inside Cursor, Grok Build, Claude and other AI apps. Built for founders, indie hackers, marketers, growth teams, agencies and developers doing market research.

[Radar Lab](https://getradarlab.com) reads thousands of newsletter issues and records which brands sponsor which newsletters, when, and how often they come back. This plugin connects your AI agent to Radar Lab through MCP (Model Context Protocol, the standard way AI apps plug into outside data), so it can answer marketing and go-to-market questions with evidence instead of guesses.

- **Free to start.** No credit card, and no business setup required.
- **Four Free research tools** for any Radar Lab account.
- **Read-only.** Radar Lab can't change anything, see billing or contact anyone.
- **Real evidence.** Answers come from newsletter issues Radar Lab observed, with issue links as proof (one per answer on Free, all of them on Pro).
- **Optional Pro** adds deeper intelligence and, if you add your business, personalised picks.

This repo holds only the plugin files. The MCP server is hosted by Radar Lab, so there is nothing to install or run.

## What you can ask

- "Where does Semrush advertise, and does it come back?"
- "Who sponsors newsletters in the AI market right now?"
- "Which newsletters reach B2B marketers, and who already sponsors them?"
- "Tell me about [a newsletter]: its markets, recent sponsors and whether they come back."
- "Map the active advertisers in fintech for our go-to-market plan."

## Install

### Cursor and Grok Build

There are two ways in:

- **Plugin (recommended):** installs the Radar Lab MCP server **and** the Radar Lab skill, which tells the agent when to use Radar Lab. Install it from the plugin marketplace once it's listed, or load this repo as a local plugin by copying it to `~/.cursor/plugins/local/radar-lab` and restarting the app.
- **MCP server only:** one click, no skill.

  [Add Radar Lab to Cursor / Grok Build](https://cursor.com/install-mcp?name=radar-lab&config=eyJ1cmwiOiJodHRwczovL2FwcC5nZXRyYWRhcmxhYi5jb20vYXBpL21jcC9yYWRhciJ9)

Or add the server by hand to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "radar-lab": {
      "url": "https://app.getradarlab.com/api/mcp/radar"
    }
  }
}
```

### Claude

Radar Lab is in the Claude directory: [claude.ai/directory/radar-lab](https://claude.ai/directory/radar-lab). Click **Connect** and sign in.

Claude Code:

```bash
claude mcp add --transport http radar-lab https://app.getradarlab.com/api/mcp/radar
```

### Other MCP apps

Any app that supports remote MCP servers over HTTP with OAuth sign-in can use:

```
https://app.getradarlab.com/api/mcp/radar
```

## Sign in

1. The first time the agent uses Radar Lab, your app shows **Connect** or **Needs login** next to it (in Cursor: **Settings → Tools & MCP**).
2. Click it. A Radar Lab page opens in your browser.
3. Enter your email and the one-time code Radar Lab sends you. A new email creates a free account.
4. Click **Allow access**.

There are no API keys or passwords to copy. Sign-in uses OAuth 2.1 with PKCE and asks only for read access (`radar:read`).

## Tools

| Tool | What it does | Free | Pro |
| --- | --- | :-: | :-: |
| `radar_brand_sponsorships` | Where a company has sponsored newsletters, with dates and repeats | ✓ | ✓ |
| `radar_search_newsletters` | Find newsletters by keyword, market or similarity | ✓ | ✓ |
| `radar_newsletter_details` | One newsletter's markets, recent sponsors and how often they come back | ✓ | ✓ |
| `radar_market_snapshot` | Who advertises in a market right now | ✓ | |
| More Pro tools | Brand comparisons, company intelligence, brand mentions, company news, related advertisers, brands in any market | | ✓ |

Free results are lighter (for example the 3 most recent sponsors and one issue link) and have daily and monthly limits, shown in every answer. Pro adds full sponsor lists, all proof links, prices and how to book. Adding your business is optional on Pro and unlocks personalised sponsor picks, competitor gaps and a weekly check-in. See [getradarlab.com/mcp](https://getradarlab.com/mcp/) for plans.

## The plugin

- `.cursor-plugin/plugin.json`: plugin manifest for Cursor and Grok Build.
- `.claude-plugin/plugin.json`: the same plugin for Claude Code.
- `.mcp.json`: the remote MCP server address.
- `skills/radar-lab/SKILL.md`: tells the agent when to use Radar Lab and how to read its facts.
- `assets/logo.png`: the Radar Lab logo.

## How to read Radar Lab's facts

A sponsorship is something Radar Lab observed in a newsletter issue. It is not spend, budget or campaign results. A missing observation does not mean a brand never advertised there.

## Help and privacy

- Docs: [getradarlab.com/mcp](https://getradarlab.com/mcp/)
- Help Center: [app.getradarlab.com/help-center](https://app.getradarlab.com/help-center)
- Privacy policy: [getradarlab.com/privacy](https://getradarlab.com/privacy/)
- Support: hello@getradarlab.com

## License

The files in this repo are MIT licensed. The Radar Lab service and its data are covered by Radar Lab's [terms](https://getradarlab.com/terms/).
