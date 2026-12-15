---
type: CommandRun
title: Failed Hermes project creation
description: Attempted to create a new Hermes project via terminal
resource: agentmemory://observation/obs_mwxlxhk9_6414e9a945e8
tags: ["CLI argument error", "hermes CLI", "commandrun"]
timestamp: 2026-11-26T13:47:43.017665+00:00
source: agentmemory
session_id: local-5aa66af51acc445b19d52c980c134321e24d7b7b19a011287d79f01b13c8ee6e
importance: 4
confidence: 1
---
# Summary

The attempt to initialize a new project named "P3" using the hermes CLI failed because the provided flags --name and --path are not supported by the current hermes command structure. The tool output shows the available hermes command usage.

## Facts
- Command executed: hermes project create --name "P3" --path /Volumes/projects/Equipment/P3
- Exit code: 2
- Error: unrecognized arguments: --name --path

## Concepts
- CLI argument error
- hermes CLI

_Importance: 4 · Confidence: 1_
