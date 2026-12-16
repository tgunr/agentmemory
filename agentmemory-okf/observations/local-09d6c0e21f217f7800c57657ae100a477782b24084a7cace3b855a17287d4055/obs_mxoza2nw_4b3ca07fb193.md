---
type: Error
title: Terminal command failure: himalaya envelope list
description: Invalid argument passed to himalaya CLI
resource: agentmemory://observation/obs_mxoza2nw_4b3ca07fb193
tags: ["CLI argument error", "himalaya CLI", "error"]
timestamp: 2026-12-15T17:31:11.996738+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes for a specific date using the himalaya CLI failed because the 'date' argument is not recognized by the command structure. The CLI expects specific options rather than a positional date argument.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-15
- Error message: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
