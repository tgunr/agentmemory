---
type: CommandRun
title: Verified HERMES_DUMP_REQUESTS is enabled
description: Terminal check of ~/.hermes/.env and Hermes truthy parser
resource: agentmemory://observation/obs_muraeme4_d79faf23f4b5
tags: ["environment variable parsing", "truthy value checking", "HERMES_DUMP_REQUESTS", "commandrun"]
timestamp: 2026-10-02T18:19:05.304902+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to confirm the HERMES_DUMP_REQUESTS environment variable is set and truthy. Grep found the variable at line 510 of ~/.hermes/.env with value 1. Hermes' own Python parser (is_truthy_value and env_var_enabled from utils) both confirm the value is truthy/enabled.

## Facts
- Line 510 of /Users/davec/.hermes/.env contains HERMES_DUMP_REQUESTS=1
- Raw parsed value is '1', is_truthy_value returns True
- env_var_enabled('HERMES_DUMP_REQUESTS') returns True

## Concepts
- environment variable parsing
- truthy value checking
- HERMES_DUMP_REQUESTS

## Files
- `/Users/davec/.hermes/.env`

_Importance: 3 · Confidence: 1_
