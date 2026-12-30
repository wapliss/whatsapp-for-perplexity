# Changelog

All notable changes to Wapliss WhatsApp for Perplexity. Created and
maintained by netdigitaltech.

## Unreleased (2026-12-30)

- README and skill: new-contact limit (30 per hour and 100 per day per number),
  Muse and Codex added to the assistants table.

## 1.1.0 (2026-12-29)

- Skill and README now match the server: 22 tools, adding `reply_message`,
  `send_reaction`, `edit_message`, `delete_message`, `mark_read` and
  `set_typing`. Deleting and editing need a clear yes from the user.
- The Skill reads the `status` of each send (`sent`, `queued`, `failed`) and
  explains the Free plan limits instead of retrying.
- README: current Free plan limits, the paid Perplexity plan requirement, the
  current Perplexity menu names and the full server address.
- Same connector URL and sign-in: `mcp.json` is unchanged.

## 1.0.0 (2026-11-12)

- First release: custom plugin for Perplexity Computer, importable from GitHub
  or uploaded as a `.zip`. Remote MCP connector `https://wapliss.com/mcp/v1`
  (16 tools, OAuth 2.0 with dynamic client registration and PKCE S256) and the
  `wapliss-whatsapp` Agent Skill.
- Step-by-step values for adding Wapliss as a custom remote connector without
  the plugin.
- `scripts/validate.py` checks Perplexity's package rules (manifest at the
  root, name and description, remote HTTP servers only, no fixed headers,
  limits) and `scripts/build_zip.py` builds the upload package.
