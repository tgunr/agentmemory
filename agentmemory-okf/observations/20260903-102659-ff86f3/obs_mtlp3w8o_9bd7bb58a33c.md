---
type: Error
title: Command execution blocked by security policy
description: Attempted to run python script via terminal to read config
resource: agentmemory://observation/obs_mtlp3w8o_9bd7bb58a33c
tags: ["security policy", "command execution restrictions", "YAML configuration", "error"]
timestamp: 2026-09-03T15:44:19.700868+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

The agent attempted to inspect the Kilocode API key from a YAML configuration file using an inline Python script. The execution was blocked by the system's security policy regarding dangerous command flags in automated modes.

## Facts
- Command used `python3 -c` to parse `/Users/davec/.hermes/config.yaml`
- The command was blocked because script execution via `-c` flag is flagged as dangerous in single-query mode
- Error provides a mitigation path: set `approvals.single_query_mode: approve` in `config.yaml`

## Concepts
- security policy
- command execution restrictions
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
