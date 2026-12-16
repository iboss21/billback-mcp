# BillBack MCP connector

[![BillBack MCP connector](https://glama.ai/mcp/connectors/com.usebillback/billback/badges/score.svg)](https://glama.ai/mcp/connectors/com.usebillback/billback)

BillBack checks US medical bills, insurance statements (EOBs) and denial letters for likely errors and patient rights, with the official rule behind each finding. This repository documents BillBack's **remote** MCP server so AI assistants can use it. The server is hosted by BillBack; there is nothing to install or run.

- **Server URL:** `https://usebillback.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** none
- **Access:** read-only; nothing you send is stored
- **MCP Registry name:** `com.usebillback/billback` ([server.json](server.json))
- **Website:** https://usebillback.com · **Connector docs:** https://usebillback.com/connector

## Tools

| Tool | What it does |
|---|---|
| `check_medical_bill` | Checks a US medical bill, EOB, denial letter, collection notice or good faith estimate for common errors: duplicate charges, a balance above what the EOB says the patient owes, a bill sent before insurance finished, and rights such as surprise-bill protection and hospital financial assistance. Each finding cites its official source. |
| `list_letter_templates` | Lists BillBack's free letter templates for medical billing problems (itemized bill, dispute, pause collections, bill my insurance, surprise bill, good faith estimate dispute, insurance appeal, financial assistance). |
| `get_letter_template` | Returns one letter template as text with `[placeholders]`, plus when to send it, what to attach and a suggested deadline. |
| `read_guide` | Returns a BillBack guide on US medical bills, with sources: checking a bill, reading an EOB, itemized bills, disputes, the No Surprises Act, financial assistance and appeals. |

Every tool has a `title` and `readOnlyHint` annotation.

## Install

### Claude Code (plugin: connector + skills + slash commands)

```bash
/plugin install billback --marketplace iboss21/billback-mcp
```

Or in two steps:

```bash
claude plugin marketplace add iboss21/billback-mcp
claude plugin install billback@billback
```

Then use `/billback:check`, `/billback:letter` or `/billback:appeal`, or just ask about a bill.

### Claude (claude.ai and desktop)

Settings > Connectors > Add custom connector, then paste `https://usebillback.com/mcp`.

### Cursor

[Add BillBack to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=billback&config=eyJ1cmwiOiJodHRwczovL3VzZWJpbGxiYWNrLmNvbS9tY3AifQ%3D%3D) (MCP install link), or install the full plugin (connector, skills, commands and a rule) from this repository: it has a `.cursor-plugin/plugin.json` manifest.

### Codex and ChatGPT

This repository is a Codex plugin (`.codex-plugin/plugin.json`: the connector plus the skills). The BillBack app for ChatGPT is in OpenAI's review.

### Any MCP client

```json
{
  "mcpServers": {
    "billback": { "type": "http", "url": "https://usebillback.com/mcp" }
  }
}
```

Agent Plugins standard: `plugin.json` and `mcp.json` at the root follow [agent-plugins.org](https://agent-plugins.org).

## What's in the plugin

| Part | What it does |
|---|---|
| Connector | The four read-only tools above, at `https://usebillback.com/mcp` |
| `check-medical-bill` skill | Reads the paperwork, sends billing fields only (never identifiers), runs the check and explains each finding with its rule |
| `medical-bill-letters` skill | Picks the right one of the eight letters and fills in what the person gave |
| `insurance-appeal` skill | Explains an EOB or denial, finds the deadline and drafts the appeal |
| Commands | `/billback:check`, `/billback:letter`, `/billback:appeal` (Claude Code and Cursor) |
| Cursor rule | Use BillBack for medical bills; never send personal identifiers |

## Try it on Glama

BillBack's [Glama listing](https://glama.ai/mcp/connectors/com.usebillback/billback) shows the tools, their quality score and a live health check, and you can call the tools online with the [MCP Inspector](https://glama.ai/mcp/inspector) before adding the connector.

## Try asking

- "My ER bill says I owe $1,840 but my EOB says patient responsibility is $250. Is that wrong?"
- "I got a bill from an out-of-network anesthesiologist at an in-network hospital. Do I have to pay it?"
- "Write me a letter asking for an itemized hospital bill."

## What BillBack is not

Self-help software, not a law firm, and not medical or legal advice. It does not negotiate with providers or insurers and does not take a share of money saved.

## Links

- Privacy: https://usebillback.com/privacy (section 2.20 covers the connector)
- Terms: https://usebillback.com/terms
- Support (secure form): https://usebillback.com/support
- Facts: https://usebillback.com/facts

BillBack is operated by Like A King Inc. The BillBack service and name are not covered by the license below; it applies to the files in this repository.
