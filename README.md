# Inth plugin

[Inth](https://inth.com) is a consent management platform (CMP) for GDPR and CCPA: a cookie banner on your site, plus checks for trackers that fire before consent. Connect Grok, Grok Bot, Cursor, Gemini CLI, and other MCP clients to your Inth account to check cookie banner results, manage consent policies, review Website and Code Audit reports, approve detected vendors, and triage Inbox findings.

## Install

Install from your client's marketplace, or add the remote MCP server directly:

```json
{
  "mcpServers": {
    "inth": {
      "type": "http",
      "url": "https://mcp.inth.com"
    }
  }
}
```

For Gemini CLI, install the extension from this repository:

```bash
gemini extensions install https://github.com/inthhq/inth-plugin
```

Gemini CLI signs you in through your browser when it first connects. If the Inth tools don't appear, run `/mcp auth inth` in Gemini CLI to sign in.

The server is also listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `com.inth/inth`.

On first use, your client opens `https://inth.com` in your browser so you can sign in and approve OAuth scopes. No API keys or secrets are stored in this plugin.

## Verify

Ask your agent:

> List my Inth organizations and projects.

Your agent runs `list_organizations` and `list_projects` and returns your organizations, roles, and project IDs.

## What is included

- **Remote MCP server (`https://mcp.inth.com`)**: Serves the 37-tool `core` compliance catalog by default (organizations, projects, Consent, Website Audit, Code Audit, Inbox, vendors, billing summary, and integration status). Billing writes, payment-method edits, webhooks, MFA step-up actions, and API key secret tools stay out of the default catalog. Clients that send custom HTTP headers can pass `X-Inth-MCP-Toolsets` (`all` or specific toolsets) or `X-Inth-MCP-Omit-Tools` to customize the catalog.
- **Registry and Gemini CLI manifests**: `server.json` describes the server for the official MCP Registry. `gemini-extension.json` and `GEMINI.md` make this repository a Gemini CLI extension; `GEMINI.md` carries the same guidance as the onboarding skill.
- **Onboarding skill (`skills/get-started/SKILL.md`)**: Directs agents to resolve IDs first, read `inth://guides/*` before policy edits or audits, read summaries before large raw payloads, and ask before writes or credit-spending scans.

## Network endpoints and OAuth scopes

This plugin communicates only with two first-party HTTPS origins operated by Consent Management Inc:

- MCP server: `https://mcp.inth.com` (Streamable HTTP)
- Protected resource metadata: `https://mcp.inth.com/.well-known/oauth-protected-resource`
- OAuth 2.0 endpoints under `https://inth.com/api/auth/*`: `/oauth2/authorize`, `/oauth2/token`, `/oauth2/register`

Access follows the OAuth 2.0 scopes you approve plus your live organization role in Inth:

- Protocol: `mcp:tools`
- Read (`core`): `organizations.read`, `projects.read`, `consent.read`, `website-audit.read`, `code-audit.read`, `inbox.read`, `billing.read`, `integrations.read`
- Write (`core`, admin/owner): `consent.write`, `projects.write`, `website-audit.write`, `inbox.write`, `vendors.write`

## Support and legal

- [Inth MCP documentation](https://inth.com/docs/mcp)
- [Support](https://inth.com/support) (`support@inth.com`)
- Security reports: `security@inth.com`
- [Privacy Policy](https://inth.com/legals/privacy-policy)
- [Terms of Service](https://inth.com/legals/terms-and-conditions)
