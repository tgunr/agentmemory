---
type: file_write
title: MCP config profile targeting and reload pitfalls
description: Reference document written to the mcp-troubleshooting skill
resource: agentmemory://observation/obs_mtf4qvwg_6984bbb8b34e
tags: ["Hermes MCP config", "profile targeting", "HERMES_HOME", "keyless MCP servers", "YAML enabled toggles", "reload-mcp slash command", "hermes curator", "file_write"]
timestamp: 2026-08-30T01:27:43.356604+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 7
confidence: 1
---
# Summary

A reference document was written to capture MCP configuration troubleshooting for the mcp-troubleshooting skill. It records that Desktop uses the active profile config rather than the global file, that keyless MCP servers default to enabled and must be explicitly disabled, and that reload uses /reload-mcp now. It also flags a stale prior skill and recommends curator adoption and correction.

## Facts
- Wrote a reference document to the mcp-troubleshooting skill at /Users/davec/.hermes/skills/mcp/mcp-troubleshooting/references/mcp-config-profile-targeting.md.
- Hermes Desktop MCP panel reads the active profile config under ~/.hermes/profiles/<active>/config.yaml, not the global root ~/.hermes/config.yaml; the gateway spawns a per-profile serve process using hermes_cli.main --profile <active> serve --host 127.0.0.1 --port 0.
- Scripts resolving config via HERMES_HOME with it unset read or edit the root ~/.hermes/config.yaml, so set HERMES_HOME=/Users/davec/.hermes/profiles/<active> before edits; verify with a YAML parse of the active profile and use a throwaway /tmp copy for tests.
- An mcp_servers entry with no explicit enabled key is ON; toggles that only flip existing enabled lines can leave keyless servers enabled, so assert every non-keep server has explicit enabled: false and do not trust a flip count without re-parsing YAML.
- A mutation-order bug in apply_classify.py added keys during the flips loop, making the subsequent missing-key insertion set empty.
- There is no hermes mcp reload subcommand; reload via the chat slash command /reload-mcp now or toggle the server off and on in Desktop settings, otherwise the panel can stay stale even when disk config is correct.
- Prior skill autonomous-ai-agents/hermes-profile-sync (SKILL.md, Source-of-truth discovery) claimed the desktop used global ~/.hermes/config.yaml and that profiles/default does not reflect the live session; this is stale for the MCP panel, the skill is user-owned, and the recommended action is hermes curator adopt hermes-profile-sync then correct it.

## Concepts
- Hermes MCP config
- profile targeting
- HERMES_HOME
- keyless MCP servers
- YAML enabled toggles
- reload-mcp slash command
- hermes curator

## Files
- `/Users/davec/.hermes/skills/mcp/mcp-troubleshooting/references/mcp-config-profile-targeting.md`

_Importance: 7 · Confidence: 1_
