---
type: CommandRun
title: Check Hermes configuration
description: Attempted to retrieve raw Hermes configuration via CLI
resource: agentmemory://observation/obs_mto47uhb_1b1ea4c9ad5f
tags: ["hermes configuration", "CLI configuration", "commandrun"]
timestamp: 2026-09-05T08:22:50.636831+00:00
source: agentmemory
session_id: 20260905_031847_a5eb41
importance: 2
confidence: 1
---
# Summary

The agent attempted to inspect the Hermes configuration to understand the environment settings. However, the command returned no output, suggesting either a default configuration with no visible properties or an empty configuration file.

## Facts
- Command executed: hermes config get --raw
- The command returned an empty output string
- Exit code was 0, indicating the command ran successfully but yielded no data

## Concepts
- hermes configuration
- CLI configuration

_Importance: 2 · Confidence: 1_
