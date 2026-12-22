---
type: CommandRun
title: Config API key scan found no valid keys
description: exec_code scanned /Users/davec/.hermes/config.yaml for api_key values
resource: agentmemory://observation/obs_mt4h7fxo_60d8b2e1a320
tags: ["API key extraction", "YAML config parsing", "regex credential scanning", "クレデンシャル検出", "commandrun"]
timestamp: 2026-08-22T14:31:03.272665+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

A Python snippet searched the Hermes config file for api_key entries, excluding placeholder references and short values. It found zero non-placeholder keys, so no credential was extracted or saved to /tmp/.nous_key.

## Facts
- Read /Users/davec/.hermes/config.yaml and applied regex r'api_key:\s*["\']?(\S+)["\']?'
- Filtered keys requiring len(k) > 15, not starting with '${', and not empty quotes
- Result: non-placeholder api_key count: 0, NO KEY FOUND
- No key was written to /tmp/.nous_key because no valid key was found
- Exit code 0, duration 0.07s

## Concepts
- API key extraction
- YAML config parsing
- regex credential scanning
- クレデンシャル検出

## Files
- `/Users/davec/.hermes/config.yaml`
- `/tmp/.nous_key`

_Importance: 4 · Confidence: 1_
