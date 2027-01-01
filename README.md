# SiftReach MCP

Official Remote Streamable HTTP MCP server manifests, workflow skills, and first-party plugins for [SiftReach](https://siftreach.com).

SiftReach is a calm, anti-spam lead research and cold outreach workspace. Connect your own AI assistant over **OAuth 2.1 Remote MCP** at **$0 built-in AI quota** to inspect waiting prospect replies, surface due 7-day nudges, follow your Notebook writing rules, import researched prospects, and stage personalized drafts for human review.

- **Remote MCP Endpoint:** `https://app.siftreach.com/api/mcp`
- **Official MCP Registry ID:** `com.siftreach/mcp`
- **Authentication:** OAuth 2.1 with PKCE `S256` & Dynamic Client Registration, or scoped Bearer API keys (`oak_live_...`)
- **Documentation & Trust Page:** https://siftreach.com/mcp/
- **ChatGPT & Codex Guide:** https://siftreach.com/mcp/chatgpt/
- **Standalone Gemini CLI Extension Repo:** https://github.com/siftreach/siftreach-gemini
- **OpenAPI 3.1 Spec:** https://app.siftreach.com/api/v1/openapi.json

## Quick Install Matrix

### Consumer Chat Assistants

| Assistant | Setup |
| --- | --- |
| **ChatGPT** | Follow [SiftReach for ChatGPT & Codex](https://siftreach.com/mcp/chatgpt/) or connect `https://app.siftreach.com/api/mcp` via OAuth 2.1 |
| **Claude (Web & Desktop)** | **Settings -> Connectors -> Add custom connector** -> `https://app.siftreach.com/api/mcp` |
| **Gemini** | Add `https://app.siftreach.com/api/mcp` as an MCP server (or create a manual OAuth app in SiftReach Account Settings) |

### Developer & Coding Agents

#### Claude Code (First-Party Plugin Marketplace)

```text
/plugin marketplace add siftreach/siftreach-mcp
/plugin install siftreach@siftreach
```

Or add directly via CLI:

```bash
claude mcp add --transport http siftreach https://app.siftreach.com/api/mcp
```

#### Gemini CLI Extension

```bash
gemini extensions install https://github.com/siftreach/siftreach-gemini
```

Or add directly via CLI:

```bash
gemini mcp add --transport http --scope user siftreach https://app.siftreach.com/api/mcp
# Inside Gemini CLI:
/mcp auth siftreach
```

#### Codex

```bash
codex mcp add siftreach --url https://app.siftreach.com/api/mcp
```

#### Cursor, VS Code & Antigravity

```json
{
  "mcpServers": {
    "siftreach": {
      "url": "https://app.siftreach.com/api/mcp"
    }
  }
}
```

#### OpenClaw / ClawHub Skill

```bash
clawhub install @siftreach/siftreach
```

## Stage-Only Safety Guarantees

- **Zero live email sending:** No MCP tool can send SMTP emails. Every staged draft returns a direct `reviewUrl` so you review and send inside SiftReach.
- **Zero hard deletes:** Projects, leads, templates, segments, and Notebook rules cannot be permanently deleted over MCP.
- **Zero mailbox credential access:** Encrypted SMTP/IMAP passwords are never accessible via MCP or API keys.
- **Scoped & revocable:** Restrict any OAuth connection to specific permissions or a single project on the consent screen, and disconnect anytime in **Account Settings -> API & MCP**.

## Security & Support

- Security & EU Hosting Architecture: https://siftreach.com/security/
- Support: https://siftreach.com/contact/
- Privacy Policy: https://siftreach.com/privacy/
- Terms of Service: https://siftreach.com/terms/
