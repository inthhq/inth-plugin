# Inth for ChatGPT and Codex

This folder is the package for the OpenAI Plugin Directory. It connects ChatGPT and Codex to Inth's hosted MCP server at `https://mcp.inth.com/chatgpt`. That endpoint serves the 37-tool `core` catalog and never exposes billing writes, payment-method edits, webhooks, MFA step-up actions, or API key secret tools.

The rest of this repository is the package for Grok, Grok Bot, Cursor, and other Agent Plugins clients. Those clients use `https://mcp.inth.com`.

## Contents

- `plugin.json`: the manifest, with the OpenAI listing, review test cases, and release notes under `extensions["com.openai"]`.
- `mcp.json`: the remote MCP server and its OAuth settings (dynamic client registration against `https://inth.com/api/auth`).
- `skills/get-started/`: the onboarding skill.
- `assets/logo.png`: the listing logo and composer icon.

## Build the upload

Before the first review, add the walkthrough video to `extensions["com.openai"].review.demo_recording_url` in `plugin.json`. OpenAI requires it for MCP review. Reviewer credentials go in the dashboard's Review details form, never in this package.

Then build the ZIP. It must have `plugin.json` and `mcp.json` at its root, so build it from inside this folder, and rebuild it after any change to `plugin.json`:

```bash
cd openai
python3 -m zipfile -c ../inth-openai-plugin.zip plugin.json mcp.json skills assets
```
