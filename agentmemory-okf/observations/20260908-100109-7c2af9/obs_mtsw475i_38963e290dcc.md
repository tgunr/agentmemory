---
type: CommandRun
title: Attempted to view hermes memory
description: Command execution failed due to invalid arguments
resource: agentmemory://observation/obs_mtsw475i_38963e290dcc
tags: ["CLI argument error", "module state inconsistency", "gateway restart", "hermes CLI", "commandrun"]
timestamp: 2026-09-08T16:34:54.380898+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 4
confidence: 1
---
# Summary

The attempt to inspect memory via `hermes memory --view` failed because the flag is not recognized by the CLI. Additionally, the terminal output warned about a potential state inconsistency where running gateways might be serving outdated modules due to a pending restart.

## Facts
- Command `hermes memory --view` failed with "unrecognized arguments: --view"
- System warning indicates a previous `hermes update` occurred without restarting gateways, potentially causing mixed `sys.modules`
- Recommended fixes: `hermes update` or `hermes gateway restart`

## Concepts
- CLI argument error
- module state inconsistency
- gateway restart
- hermes CLI

_Importance: 4 · Confidence: 1_
