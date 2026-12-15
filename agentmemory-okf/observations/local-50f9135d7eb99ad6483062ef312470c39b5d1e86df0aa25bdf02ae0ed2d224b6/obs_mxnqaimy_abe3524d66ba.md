---
type: CommandRun
title: Check hermes config set help
description: Exploring hermes configuration CLI usage
resource: agentmemory://observation/obs_mxnqaimy_abe3524d66ba
tags: ["CLI configuration", "hermes config", "gateway restart", "sys.modules inconsistency", "commandrun"]
timestamp: 2026-12-14T20:31:49.978164+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to inspect the help menu for the `hermes config set` command. The output revealed configuration syntax and a warning regarding potential module inconsistencies due to a pending gateway restart.

## Facts
- The hermes CLI indicates a previous update may have left gateways running with mixed sys.modules.
- `hermes config set` usage: `hermes config set [-h] [--force] [key] [value]`
- Supported positional arguments are 'key' (e.g., model, terminal.backend) and 'value'.
- The `--force` flag allows writing keys not recognized by the running version.

## Concepts
- CLI configuration
- hermes config
- gateway restart
- sys.modules inconsistency

_Importance: 3 · Confidence: 1_
