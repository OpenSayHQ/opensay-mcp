# OpenSay for Slack: Remote MCP Server & Agent Skill
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-opensayhq-opensay-mcp-fd6a3493/badge.svg)](https://www.tensorblock.co/mcp/servers/github-opensayhq-opensay-mcp-fd6a3493)


[![OpenSay MCP connector on Glama](https://glama.ai/mcp/connectors/co.opensay/slack-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/co.opensay/slack-mcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-co.opensay%2Fslack--mcp-6D6DAA)](https://registry.modelcontextprotocol.io/v0/servers?search=co.opensay/slack-mcp)
[![Slack App Directory](https://img.shields.io/badge/Slack%20Marketplace-AH64TE3NC-4A154B)](https://slack.com/marketplace/AH64TE3NC-anonymous-messaging-bot-by-opensay)

Official **Remote Model Context Protocol (MCP) Server** (`https://mcp.opensay.co/mcp`) and portable **Agent Skill** (`opensay-slack`) for **[OpenSay](https://opensay.co/)**, published on the official Slack Marketplace as **[Anonymous Messaging Bot by OpenSay](https://slack.com/marketplace/AH64TE3NC-anonymous-messaging-bot-by-opensay)** (Slack App ID `AH64TE3NC`). OpenSay brings responsible anonymous communication, confidential two-sided whistleblower hotlines (`/whisper`), Town Hall AMAs, suggestion boxes, 1-on-1 DM pulse surveys, and AI-moderated peer shoutouts directly into Slack and Microsoft Teams.

Trusted globally by 2,000+ teams with 550,000+ active users.

### Install OpenSay in Slack

- **Official Slack Marketplace Listing**: [Anonymous Messaging Bot by OpenSay (`AH64TE3NC`)](https://slack.com/marketplace/AH64TE3NC-anonymous-messaging-bot-by-opensay)
- **Direct 1-Click Add to Slack**: [Add OpenSay to Slack Free (7-Day Business Trial)](https://opensay.co/redirect-slack/?utm_source=github&utm_medium=mcp_repo)
- **Website & Free Compliance Tools**: [opensay.co](https://opensay.co/) | [Free Workplace Feedback Tools](https://opensay.co/tools/)

---

## Privacy Guarantee

OpenSay's MCP server is **privacy-preserving by design**:
- Zero individual reporter identities or message-to-user mappings are ever returned to an LLM.
- Public evaluation tools require zero authentication (install links, live pricing quotes, compliance verification, rollout blueprints).
- Authenticated Slack/OpenSay Admin tools verify the caller's admin credentials and enforce workspace role checks, schema validation, and rate limits while returning only aggregated metrics and configuration state.

For full security, DPA, AI usage policy, and compliance documentation (EU Whistleblower Directive 2019/1937, US SOX § 301, ISO 37002, GDPR), see [opensay.co/security](https://opensay.co/security/).

---

## Quick Connect: Remote MCP Server

- **Streamable HTTP Endpoint**: `https://mcp.opensay.co/mcp`
- **Registry ID**: `co.opensay/slack-mcp`
- **Discovery Metadata**: `https://opensay.co/.well-known/mcp.json`
- **Authentication**: Open for public evaluation tools; optional Bearer token for authenticated admin tools.

### Claude Code
```bash
claude mcp add --transport http opensay https://mcp.opensay.co/mcp
```

### Cursor / VS Code / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "opensay": {
      "url": "https://mcp.opensay.co/mcp"
    }
  }
}
```

### Claude.ai & ChatGPT Custom Connectors
Add `https://mcp.opensay.co/mcp` under **Settings -> Connectors** (no local installation required).

### Inspect Online or Locally
- Browse tools, quality score, and test online on [Glama MCP Connectors](https://glama.ai/mcp/connectors/co.opensay/slack-mcp) or via [Glama MCP Inspector](https://glama.ai/mcp/inspector).
- Inspect locally:
```bash
npx @modelcontextprotocol/inspector https://mcp.opensay.co/mcp
```

---

## Available MCP Tools

| Tool | Auth | Description |
| :--- | :--- | :--- |
| `opensay_get_install_link` | None | Returns the official 1-click Add to Slack OAuth installation link, Slack App Directory URL, and 7-day free Business trial onboarding steps. |
| `opensay_estimate_pricing` | None | Calculates exact Business (flat workspace tiers up to 1,000 members) and Enterprise (1,001+ members) monthly and annual pricing. |
| `opensay_get_compliance_and_security` | None | Returns verified security, privacy, AI moderation guardrails, and compliance alignment details (EU Whistleblower Directive 2019/1937, US SOX § 301, ISO 37002, GDPR). |
| `opensay_draft_workflow_plan` | None | Generates tailored Slack channel setups, rollout checklists, and team announcements for anonymous feedback, Town Hall AMAs, whistleblower hotlines, pulse surveys, or peer shoutouts. |
| `opensay_get_free_tools` | None | Returns OpenSay's zero-signup interactive compliance and feedback tools (Whistleblower Readiness Checker, AMA Question Bank, CC BY 4.0 Feedback Policy Generator). |
| `opensay_get_workspace_status` | Admin Token | Fetches high-level workspace status (plan tier, trial status, active safety toggles) without exposing user identities or message mappings. |
| `opensay_create_pulse_survey` | Admin Token | Drafts or dispatches confidential 1-on-1 Slack DM pulse surveys to the workspace or specific Slack usergroups. |

---

## Install the Portable Agent Skill (`opensay-slack`)

Equip Claude Code, Cursor, Antigravity, Codex, and other skill-compatible agents with OpenSay rollout playbooks, pricing, compliance references, and onboarding handoffs:

```bash
npx skills add OpenSayHQ/opensay-mcp
```

The skill source lives in [`skills/opensay-slack/SKILL.md`](./skills/opensay-slack/SKILL.md).

---

## Resources & Links

- **Website**: [opensay.co](https://opensay.co/)
- **Official Slack Marketplace Listing**: [Anonymous Messaging Bot by OpenSay (`AH64TE3NC`)](https://slack.com/marketplace/AH64TE3NC-anonymous-messaging-bot-by-opensay)
- **1-Click Add to Slack**: [opensay.co/redirect-slack](https://opensay.co/redirect-slack/?utm_source=github&utm_medium=mcp_repo)
- **Free Interactive Tools**: [opensay.co/tools](https://opensay.co/tools/)
- **80-Second Product Walkthrough**: https://www.youtube.com/watch?v=WD-aYHRwzhk
- **Microsoft Teams Edition**: https://opensay.co/microsoft-teams/
- **Machine-Readable Docs (`llms.txt`)**: https://opensay.co/llms.txt
- **Agent Discovery Card**: https://opensay.co/.well-known/agent-card.json
- **Contact**: hey@opensay.co

## License

MIT License. See [LICENSE](./LICENSE).
