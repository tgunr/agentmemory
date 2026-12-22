---
type: CommandRun
title: Checked Hermes gateway process environment variables
description: Diagnostic lookup of HERMES_PROFILE/HERMES_HOME env vars on ai.hermes.gateway process
resource: agentmemory://observation/obs_mtlm1isg_b19bc63d1504
tags: ["process environment variable inspection", "Hermes gateway configuration", "HERMES_PROFILE", "HERMES_HOME", "commandrun"]
timestamp: 2026-09-03T14:18:30.103239+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

A diagnostic command was run to inspect the environment variables (specifically HERMES_PROFILE and HERMES_HOME) of the running Hermes gateway process (ai.hermes.gateway). The search returned no matching HERMES_ environment variables, suggesting they may not be set or the process was not found. This was an information-gathering step with no changes made.

## Facts
- Python code executed via execute_code tool to inspect gateway process env
- Command searched for process matching 'ai.hermes.gateway' using pgrep
- ps ewww output was grepped for 'HERMES_[A-Z]+=[^ ]*' pattern
- No HERMES_ environment variables were found in the gateway process environment
- Exit code 0, output contained only the header line, duration 16.31 seconds

## Concepts
- process environment variable inspection
- Hermes gateway configuration
- HERMES_PROFILE
- HERMES_HOME

## Files
- `none (inline code execution)`

_Importance: 2 · Confidence: 1_
