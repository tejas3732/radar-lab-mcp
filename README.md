# Radar Lab MCP

Ask your AI assistant which newsletters to sponsor, and get answers backed by real ads.

[Radar Lab](https://partnershipintel.com) by Partnership Intel tracks thousands of newsletters and the sponsors that run in them. This connector brings that data into Cursor, Claude, ChatGPT and other AI tools that support MCP (Model Context Protocol, the standard way AI apps plug into outside data).

This repo holds only the setup files and docs. The server itself is hosted by Partnership Intel, so there is nothing to install or run.

## What you can ask

- **Which newsletters fit my market?** Ranked picks for your business, with the reasons each one fits.
- **Where do my competitors sponsor?** The newsletters your competitors pay for, and the ones they use that you don't (your gaps).
- **Who sponsors in my space?** The brands buying newsletter ads in your market, and where.
- **What has a brand sponsored?** A company's newsletter sponsorship history.
- **Tell me about a newsletter.** Audience, subscribers, price and booking details where we have them, plus recent sponsors.
- **What changed this week?** New sponsors and new placements since you last asked.

Every answer links back to proof: the actual newsletter issue where the ad ran.

## Connect it

Server address:

```
https://app.partnershipintel.com/api/mcp/radar
```

The first time you use it, a sign-in window opens: enter your Radar Lab email and the one-time code we send you. There are no API keys or passwords to copy. You need Radar Lab Pro or an active Research Pass (see Plans below).

### Cursor

[Add to Cursor](https://cursor.com/en/install-mcp?name=radar-lab&config=eyJ1cmwiOiJodHRwczovL2FwcC5wYXJ0bmVyc2hpcGludGVsLmNvbS9hcGkvbWNwL3JhZGFyIn0=)

Or add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "radar-lab": {
      "url": "https://app.partnershipintel.com/api/mcp/radar"
    }
  }
}
```

Then open **Cursor Settings → MCP** and click **Connect** next to Radar Lab to sign in.

### Claude

Radar Lab is listed in the Claude directory: [claude.ai/directory/radar-lab](https://claude.ai/directory/radar-lab). Click **Connect** and sign in.

You can also add it by hand: **Settings → Connectors → Add custom connector**, then paste the server address above.

**Claude Code:**

```bash
claude mcp add --transport http radar-lab https://app.partnershipintel.com/api/mcp/radar
```

### ChatGPT

In ChatGPT, open **Settings → Apps & Connectors**, add a custom connector, and paste the server address above. Custom connectors need developer mode turned on and a plan that supports them.

### Other MCP apps

Any app that supports remote MCP servers over HTTP with OAuth sign-in can use the server address above.

## Plans

The connector works with a paid Radar Lab account.

| Plan | Price | Includes the connector? |
| --- | --- | --- |
| Free trial | $0 | No, the trial is for the web app |
| Research Pass | $29 one time, 5 days of everything | Yes |
| Pro | $49 a month | Yes |

See current prices and yearly options at [partnershipintel.com](https://partnershipintel.com).

## Help

- Help Center: [app.partnershipintel.com/help-center](https://app.partnershipintel.com/help-center)
- Website: [partnershipintel.com](https://partnershipintel.com)

## License

The files in this repo are MIT licensed. The Radar Lab service and its data are covered by Partnership Intel's terms.
