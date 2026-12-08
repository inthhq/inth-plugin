# Inth plugin

Connect Grok, Grok Bot, Cursor, and other MCP clients to your [Inth](https://inth.com) account to manage consent configuration, review Website and Code Audit reports, approve detected vendors, and triage Inbox findings.

## What this plugin includes

- **Remote MCP server**: connects to `https://mcp.inth.com`, which serves the 34-tool `core` compliance catalog by default. It covers organizations, projects, Consent configuration and policies, Website Audit, Code Audit, Inbox triage, detected vendors, billing summary, and integration status. Billing purchases, payment method edits, webhook configuration, MFA step-up actions, and API key secret tools are excluded by default.
- **Onboarding skill (`skills/get-started/SKILL.md`)**: guides agents to resolve organization and project IDs first, read `inth://guides/*` resources before policy edits or audits, read summaries before large raw payloads, and confirm with you before writes or credit-spending scans.

## Endpoints

This plugin communicates only with two first-party HTTPS origins operated by Consent Management Inc:

- MCP server: `https://mcp.inth.com` (Streamable HTTP)
- OAuth 2.0 endpoints: `https://inth.com/api/auth/*`
  - Authorization: `https://inth.com/api/auth/oauth2/authorize`
  - Token: `https://inth.com/api/auth/oauth2/token`
  - Dynamic client registration: `https://inth.com/api/auth/oauth2/register`
  - Protected resource metadata: `https://mcp.inth.com/.well-known/oauth-protected-resource`

`https://mcp.inth.com` serves the 34-tool `core` compliance catalog by default. Clients that support custom headers can pass `X-Inth-MCP-Toolsets` (such as `all` or `core,billing`) or `X-Inth-MCP-Omit-Tools` to change which tools are exposed. See the [Inth MCP documentation](https://inth.com/docs/mcp) for details.

## Authentication and scopes

Sign in with your Inth account in the browser when your client connects. No API keys or long-lived secrets are stored in this plugin or in your repository.

Access is controlled by OAuth 2.0 scopes you approve during sign-in plus your live organization role in Inth:

- Protocol scope: `mcp:tools`
- Read scopes used by core tools: `organizations.read`, `projects.read`, `consent.read`, `website-audit.read`, `code-audit.read`, `inbox.read`, `billing.read`, `integrations.read`
- Write scopes used by core tools: `consent.write`, `projects.write`, `website-audit.write`, `inbox.write`, `vendors.write`

Read tools are available to any organization member with the matching `.read` scope. Write tools require the matching `.write` scope and an admin or owner role. If someone loses access to an organization, the change applies on the next tool call.

## Setup

Install this plugin from your client's marketplace or add the remote MCP server directly:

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

On first use, your client opens `https://inth.com` in your browser so you can sign in and approve the requested scopes.

## Support and legal

- Documentation: [https://inth.com/docs/mcp](https://inth.com/docs/mcp)
- Support: [https://inth.com/support](https://inth.com/support) (`support@inth.com`)
- Security reports: `security@inth.com`
- Privacy Policy: [https://inth.com/legals/privacy-policy](https://inth.com/legals/privacy-policy)
- Terms of Service: [https://inth.com/legals/terms-and-conditions](https://inth.com/legals/terms-and-conditions)
