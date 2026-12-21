---
type: CommandRun
title: Kilo Apple FM request failed with invalid data format
description: Updated Kilo config endpoint and tested apple-fm/system
resource: agentmemory://observation/obs_mujtlrpj_ab12c30f3edb
tags: ["Kilo CLI", "Apple Foundation Models", "local API endpoint configuration", "JSON request format", "commandrun"]
timestamp: 2026-09-27T12:54:22.082912+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

The agent updated the Kilo configuration’s local API base URL and attempted a minimal Apple Foundation Models request. The request returned an invalid-data-format error, suggesting the endpoint or request payload was incompatible even though the shell reported success.

## Facts
- Modified ~/.config/kilo/kilo.jsonc by replacing http://localhost:8001/v1 with http://127.0.0.1:8101/v1 using sed -i '' on macOS-style in-place editing.
- Ran kilo run -m apple-fm/system with the prompt “Reply with exactly: FM-OK”.
- Command output contained: Error: Invalid request: The data couldn’t be read because it isn’t in the correct format.
- The terminal command exited with code 0 despite the model/API error.

## Concepts
- Kilo CLI
- Apple Foundation Models
- local API endpoint configuration
- JSON request format

## Files
- `~/.config/kilo/kilo.jsonc`

_Importance: 4 · Confidence: 1_
