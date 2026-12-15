---
type: CommandRun
title: Check hermes config usage
description: Attempted to dump configuration via terminal
resource: agentmemory://observation/obs_mta4li9z_5e979f253d9b
tags: ["CLI configuration", "hermes config", "commandrun"]
timestamp: 2026-08-26T13:24:41.541346+00:00
source: agentmemory
session_id: 20260826_082128_85b773
importance: 2
confidence: 1
---
# Summary

The user attempted to retrieve the hermes configuration by running a generic get command, but the tool returned usage instructions instead of data. This establishes the correct syntax for querying the system configuration.

## Facts
- The command 'hermes config get' requires a specific key argument.
- Available example keys include 'model', 'terminal.backend', and 'skills.config'.
- The '--json' flag can be used for structured output.

## Concepts
- CLI configuration
- hermes config

_Importance: 2 · Confidence: 1_
