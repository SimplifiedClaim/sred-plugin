# SimplifiedClaim SR&ED Plugin

[![Canadian SR&ED / RS&DE Tax Credit Calculator MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.simplifiedclaim/sred/badges/score.svg)](https://glama.ai/mcp/connectors/com.simplifiedclaim/sred)

Canadian SR&ED (RS&DE) tax credit estimator, eligibility screener, and CRA T661 claim tools for AI coding agents (Antigravity, Claude Code, Cursor, and Codex).

## What is included

- **MCP server (`simplifiedclaim`)**: Connects to `https://simplifiedclaim.com/api/mcp` for federal and provincial SR&ED ITC estimates (`estimate_sred_credit`), eligibility scoring, and full claim workspace tools for authenticated SimplifiedClaim users.
- **Skill: `sred-credit-estimator`**: Routes SR&ED refund and tax credit calculation questions directly to `estimate_sred_credit`.
- **Skill: `sred-eligibility-screener`**: Runs a short, plain-language pre-screening interview with startups and technical teams to assess whether their R&D work is a strong fit for a Canadian SR&ED claim.

## Installation

### Antigravity
Copy this directory into `~/.gemini/config/plugins/simplifiedclaim/` (or install from the Antigravity Agent Marketplace once published).

### Claude Code / Cursor / Codex (Skills)
Install the skills from the published GitHub repository:

```bash
npx skills add SimplifiedClaim/sred-plugin
```

### MCP server standalone
Add the remote Streamable HTTP endpoint to your MCP client config:

```json
{
  "mcpServers": {
    "simplifiedclaim": {
      "url": "https://simplifiedclaim.com/api/mcp"
    }
  }
}
```
