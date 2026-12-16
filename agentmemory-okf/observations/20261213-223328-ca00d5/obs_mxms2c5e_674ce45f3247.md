---
type: CommandRun
title: Terminal: Attempted hermes models command
description: Checking available hermes models
resource: agentmemory://observation/obs_mxms2c5e_674ce45f3247
tags: ["CLI command error", "module version mismatch", "gateway restart", "hermes CLI", "commandrun"]
timestamp: 2026-12-14T04:33:41.378845+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 5
confidence: 1
---
# Summary

The user attempted to list models using an incorrect CLI command. The output revealed a critical warning about out-of-sync gateways due to a previous update, which could cause module version mismatches.

## Facts
- The command `hermes models` failed because 'models' is not a valid command.
- The CLI suggested using `hermes model` instead.
- A warning indicates a previous `hermes update` occurred without restarting gateways, potentially leading to mixed sys.modules.
- Recommended fix for gateway inconsistency is `hermes update` or `hermes gateway restart`.

## Concepts
- CLI command error
- module version mismatch
- gateway restart
- hermes CLI

_Importance: 5 · Confidence: 1_
