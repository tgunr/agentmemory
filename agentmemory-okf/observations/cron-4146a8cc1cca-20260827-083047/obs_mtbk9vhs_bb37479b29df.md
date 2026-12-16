---
type: discovery
title: Himalaya and Hermes Mail Configuration Discovery
description: Investigating email client and agent memory configurations
resource: agentmemory://observation/obs_mtbk9vhs_bb37479b29df
tags: ["CLI configuration", "email triage", "apple-mcp", "macOS Mail integration", "himalaya mail", "discovery"]
timestamp: 2026-08-27T13:31:18.828381+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_083047
importance: 4
confidence: 1
---
# Summary

The agent searched for the 'himalaya' CLI tool and its configuration, as well as mail-related configurations within the Hermes directory. This reveals that the system uses Himalaya for mail and leverages Apple MCP to interface with the macOS Mail app for automated triage.

## Facts
- The 'himalaya' binary is located at /opt/homebrew/bin/himalaya
- Himalaya configuration is stored in ~/.config/himalaya/config.toml
- Hermes email triage uses 'apple-mcp' (macOS Mail app) as the source
- Hermes triage state is tracked in ~/.hermes/email-triage-state.json
- Hermes debug logs show recent activity related to mcp__apple_mcp__mail sessions

## Concepts
- CLI configuration
- email triage
- apple-mcp
- macOS Mail integration
- himalaya mail

## Files
- `/opt/homebrew/bin/himalaya`
- `~/.config/himalaya/config.toml`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/agentmemory_observer_debug.log`

_Importance: 4 · Confidence: 1_
