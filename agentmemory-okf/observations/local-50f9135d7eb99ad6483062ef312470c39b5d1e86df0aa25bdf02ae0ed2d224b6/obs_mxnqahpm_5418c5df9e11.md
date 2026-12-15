---
type: CommandRun
title: Inspect Hermes config command usage
description: Running hermes config --help to understand configuration management
resource: agentmemory://observation/obs_mxnqahpm_5418c5df9e11
tags: ["CLI configuration management", "gateway restart", "module version mismatch", "hermes config", "commandrun"]
timestamp: 2026-12-14T20:31:48.778871+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 4
confidence: 1
---
# Summary

The user executed the help command for the Hermes configuration tool. The output reveals available configuration management subcommands and a critical warning regarding outdated running gateways that need a restart.

## Facts
- Hermes configuration commands include: show, edit, get, set, unset, path, env-path, check, migrate
- A warning indicates a previous `hermes update` occurred but gateways were not restarted, potentially leading to mixed sys.modules
- Gateways may need a restart via `hermes gateway restart` to sync with new code

## Concepts
- CLI configuration management
- gateway restart
- module version mismatch
- hermes config

_Importance: 4 · Confidence: 1_
