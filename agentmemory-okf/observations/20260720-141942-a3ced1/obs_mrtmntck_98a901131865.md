---
type: file_write
title: Created opencode-config skill for MCP/config troubleshooting
description: Skill 'opencode-config' created in category 'config' with schema validation guidance and a validator script
resource: agentmemory://observation/obs_mrtmntck_98a901131865
tags: ["opencode config", "MCP servers", "JSONC config", "ConfigInvalidError", "schema validation", "file_write"]
timestamp: 2026-07-20T19:38:34.960259+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 6
confidence: 1
---
# Summary

A skill named opencode-config was created to document configuring, validating, and troubleshooting the opencode desktop app config, especially the MCP server block. It captures the McpLocalConfig schema rules, the env-vs-environment and command-array pitfalls, the stale-config-cache restart trap, and a reusable validation script. This matters because misconfigured MCP entries commonly cause ConfigInvalidError and tools that fail to load.

## Facts
- Skill 'opencode-config' created in category 'config' at /Users/davec/.hermes/skills/config/opencode-config/SKILL.md
- opencode desktop reads config from ~/.config/opencode/opencode.jsonc (JSON with optional // line comments)
- Most common breakage: 'mcp' block fails schema validation, surfacing ConfigInvalidError (HTTP 400 via wrapClientError) with body data.issues[] containing path arrays pinpointing the offending server/key
- McpLocalConfig rules: type required and must be 'local'; command required and must be an array of strings (bare string rejected); environment (NOT env) holds string-to-string vars; enabled/cwd/timeout optional; additionalProperties false rejects any unknown key like 'args' or 'env'
- Stale-error trap: opencode caches parsed config, so errors may reference an old file; re-read on-disk file and if schema-correct, quit and fully restart the desktop app to clear the cached parse
- Validator script: node ~/.hermes/skills/opencode-config/scripts/validate-opencode-config.js fetches schema to /tmp/opencode_schema.json, strips // comments safely (preserving // in $schema URL), asserts each MCP server against matching $defs, exits non-zero on any violation
- Inline node -e caveat in zsh/fish: the schema key [$defs] gets shell-expanded so sch[$defs] becomes sch[""] and throws; wrap the whole -e script in single quotes or use the validator file

## Concepts
- opencode config
- MCP servers
- JSONC config
- ConfigInvalidError
- schema validation

## Files
- `/Users/davec/.hermes/skills/config/opencode-config/SKILL.md`
- `~/.config/opencode/opencode.jsonc`
- `~/.hermes/skills/opencode-config/scripts/validate-opencode-config.js`

_Importance: 6 · Confidence: 1_
