---
type: CommandRun
title: Inspected local Kilo and OpenCode auth.json files
description: Terminal command checked provider credentials in two JSON auth stores
resource: agentmemory://observation/obs_mudyzjp6_00b536e91636
tags: ["auth.json credential files", "OAuth tokens", "API key configuration", "terminal JSON inspection", "commandrun"]
timestamp: 2026-09-23T10:38:25.911335+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

A terminal script parsed two local auth JSON files to inspect provider configuration. It revealed multiple credential entries for Kilo and OpenCode clients, but the actual secrets were masked or truncated, so the result is useful for configuration structure rather than credential recovery.

## Facts
- Command completed with exit code 0.
- /Users/davec/.local/share/kilo/auth.json contains entries for kilo, openai-compatible, mlx, and rapidmlx.
- The kilo entry is OAuth type with refresh and access token fields plus an expiry timestamp of 1818685761674.
- openai-compatible, mlx, and rapidmlx entries are API-type with key fields; mlx and rapidmlx key values displayed truncated values beginning with none.
- /Users/davec/.local/share/opencode/auth.json contains an opencode entry of API type with a key field.
- Sensitive token and key values were truncated or masked in the observation and must not be reused.

## Concepts
- auth.json credential files
- OAuth tokens
- API key configuration
- terminal JSON inspection

## Files
- `/Users/davec/.local/share/kilo/auth.json`
- `/Users/davec/.local/share/opencode/auth.json`

_Importance: 4 · Confidence: 1_
