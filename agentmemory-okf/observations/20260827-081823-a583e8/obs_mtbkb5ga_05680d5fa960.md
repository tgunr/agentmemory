---
type: CommandRun
title: Set FAL_KEY in ~/.hermes/.env and verify with masking
description: Helper script updated existing env line; verification masks secret value
resource: agentmemory://observation/obs_mtbkb5ga_05680d5fa960
tags: ["environment variable configuration", "secret masking", "API key setup", "FAL API", "Hermes env file", "commandrun"]
timestamp: 2026-08-27T13:32:18.390542+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

Used a temporary Python helper (/tmp/set_fal.py) to set the FAL_KEY credential in the Hermes env file ~/.hermes/.env; the script updated the existing entry in place. Verification was done through a sed-based mask so the full secret never appears in logs. This confirms the FAL API key is configured for Hermes without leaking it.

## Facts
- Ran: python3 /tmp/set_fal.py && echo "=== verify (masked) ===" && grep '^FAL_KEY=' ~/.hermes/.env | sed -E 's/(FAL_KEY=).{6}.*(.{4})/\1***\2/'
- Script output "updated existing line", meaning FAL_KEY already existed in ~/.hermes/.env and was overwritten rather than appended
- Masked verification printed FAL_KEY=***c261 (last 4 chars only), confirming the key is present and written
- Exit code 0, no errors

## Concepts
- environment variable configuration
- secret masking
- API key setup
- FAL API
- Hermes env file

## Files
- `/tmp/set_fal.py`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
