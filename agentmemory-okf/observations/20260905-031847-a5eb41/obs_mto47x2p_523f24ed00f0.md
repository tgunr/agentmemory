---
type: CommandRun
title: Inspect hermes config command usage
description: Attempted to dump configuration via terminal
resource: agentmemory://observation/obs_mto47x2p_523f24ed00f0
tags: ["CLI usage", "configuration management", "hermes config", "commandrun"]
timestamp: 2026-09-05T08:22:53.997314+00:00
source: agentmemory
session_id: 20260905_031847_a5eb41
importance: 2
confidence: 1
---
# Summary

The attempt to dump the entire configuration failed because the 'get' command expects a specific key. The output provides the correct CLI usage patterns for querying the hermes configuration.

## Facts
- The command 'hermes config get' requires a specific key as an argument
- Command syntax: hermes config get <key> [--json]
- Available keys include 'model', 'terminal.backend', and 'skills.config'

## Concepts
- CLI usage
- configuration management
- hermes config

_Importance: 2 · Confidence: 1_
