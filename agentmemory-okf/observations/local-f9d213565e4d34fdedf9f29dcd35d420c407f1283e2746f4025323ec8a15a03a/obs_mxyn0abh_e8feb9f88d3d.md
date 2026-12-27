---
type: CommandRun
title: Checked Hermes connectors and env_passthrough documentation
description: execute_code via hermes_tools.terminal, 13485ms, success
resource: agentmemory://observation/obs_mxyn0abh_e8feb9f88d3d
tags: ["env_passthrough", "Docker Modal environment forwarding", "Hermes connectors", "Credential File Passthrough", "マルチエージェント ゲートウェイ", "commandrun"]
timestamp: 2026-12-22T11:45:21.725944+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Ran three terminal commands to list Hermes connectors and inspect environment variable passthrough documentation. All MCP connectors are currently not connected. The security.md documentation confirms that skill-declared env vars are automatically forwarded to Docker/Modal backends, config-based passthrough uses terminal.env_passthrough in config.yaml, and each agent's values come from its own secret sources rather than the launch agent's environment.

## Facts
- Tool: execute_code via hermes_tools.terminal with timeout=60
- All listed connectors (higgsfield_mcp, intercom_mcp, jira, linear, metabase, neon_mcp, notion, posthog_mcp, slack, stripe_mcp, supabase, vercel_mcp, etc.) show status "not connected"
- security.md lines 755-790 document env_passthrough: skill-declared env vars automatically forward to Docker containers and Modal sandboxes since v0.5.1
- Config-based passthrough adds vars to `terminal.env_passthrough` in config.yaml
- Managed scope list replaces agent's list; provider credentials are refused from both
- Passthrough applies to terminal, execute_code, and no_agent cron scripts
- Each agent's declared value comes from its own .env / secret sources; launch agent's .env credentials are dropped from served agent's children
- Credential File Passthrough section mentions OAuth token files like google_token.json

## Concepts
- env_passthrough
- Docker Modal environment forwarding
- Hermes connectors
- Credential File Passthrough
- マルチエージェント ゲートウェイ

## Files
- `~/.hermes/hermes-agent/apps/docs/content/en/user-guide/security.md`
- `config.yaml`

_Importance: 5 · Confidence: 1_
