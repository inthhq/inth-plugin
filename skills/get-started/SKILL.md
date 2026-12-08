---
name: get-started
description: Start working with an Inth account over the default 34-tool core MCP catalog, read domain guides before editing consent policies or audits, and confirm before writes or credit-spending scans.
---

# Getting started with Inth

Use this workflow when connecting to Inth at `https://mcp.inth.com`, which serves the 34-tool `core` compliance catalog by default. Clients that support custom headers can pass `X-Inth-MCP-Toolsets` (such as `all` or `core,billing`) or `X-Inth-MCP-Omit-Tools` to adjust the exposed toolset.

## 1. Resolve organization and project IDs first

Always read real IDs before calling project-scoped or organization-scoped tools:

1. Call `list_organizations` to find the organizations your account belongs to and your role in each.
2. Call `list_projects` (pass `organizationId` when working in one organization) to inspect project IDs, websites, and consent runtimes.
3. Pass explicit IDs from those responses into later calls.

## 2. Read domain guides before complex edits

Inth provides two MCP guide resources under `inth://guides/*`:

- `inth://guides/consent-policies`: read before creating, updating, or publishing regional consent policies. Call `get_consent_policy_schema` for specific rule sections and examples.
- `inth://guides/audit-workflows`: read before starting scans, reading Website Audit or Code Audit reports, or triaging Inbox items.

## 3. Read summaries before raw evidence

- For Website Audits, call `list_website_scans`, `get_website_scan`, `get_website_scan_report`, and `list_website_scan_cookies` before calling `get_website_scan_results`.
- For Code Audits, call `get_code_audit_scan` and `get_code_audit_scan_issues` with `detail: "summary"` first. Request `detail: "full"` only when you need complete evidence blocks.
- For Inbox triage, call `list_inbox_items` and `get_inbox_item` to read the current `version` before calling `update_inbox_item`.

## 4. Confirm before writes and credit-spending actions

- Ask the user to confirm before publishing consent policy changes (`publish_project_consent_policies`), changing Inbox statuses (`update_inbox_item`), recording vendor decisions (`decide_project_vendor`), or starting a scan (`start_website_scan`) that spends organization credits.
- Generate a fresh UUID v4 `requestId` for `start_website_scan` so retries stay idempotent.
- Pass `dryRun: true` on `upsert_project_consent_policy` to preview warnings first. If a change returns `status: "confirmation_required"`, show `looseningSummary` and get explicit approval before retrying with `confirmDigest`.
- Billing writes, webhooks, MFA step-up actions, and API key creation are excluded from the default `core` catalog. Pass `X-Inth-MCP-Toolsets` in clients that support custom headers, or use the Inth Dashboard at `https://inth.com` for those operations.
