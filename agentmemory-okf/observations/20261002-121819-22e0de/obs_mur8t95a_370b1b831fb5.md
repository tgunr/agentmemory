---
type: FileRead
title: Read Hermes config.yaml agent and personality settings
description: First 30 lines of a 1196-line configuration file
resource: agentmemory://observation/obs_mur8t95a_370b1b831fb5
tags: ["Hermes config", "YAML configuration", "AI agent personalities", "tool call enforcement", "fileread"]
timestamp: 2026-10-02T17:34:28.679464+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 4
confidence: 1
---
# Summary

Read the Hermes configuration file showing agent defaults, personality definitions, and approval rules. The file is large (1196 lines) and was truncated after 30 lines, with more content available via offset. This establishes the base agent configuration and behavioral personas used by the system.

## Facts
- Config file path: /Users/davec/.hermes/config.yaml
- Config version: 49
- Agent settings include api_max_retries: 3, max_turns: 60, gateway_timeout: 1800, verbose: false
- Three personalities defined: hype, kawaii, surfer with distinct tone instructions
- Approvals section: cron_mode: deny, destructive_slash_confirm: false, mcp_reload_confirm: true
- File is truncated; 1196 total lines, 29334 bytes, reading resumed at offset 31

## Concepts
- Hermes config
- YAML configuration
- AI agent personalities
- tool call enforcement

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
