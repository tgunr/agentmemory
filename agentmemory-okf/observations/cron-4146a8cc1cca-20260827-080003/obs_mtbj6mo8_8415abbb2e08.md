---
type: discovery
title: System environment and mail tool discovery
description: Checking for email CLI tools and Hermes MCP configuration
resource: agentmemory://observation/obs_mtbj6mo8_8415abbb2e08
tags: ["CLI tools", "SMTP backend", "MCP configuration", "himalaya", "hermes", "discovery"]
timestamp: 2026-08-27T13:00:47.812736+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_080003
importance: 3
confidence: 1
---
# Summary

The agent scanned the environment to identify available email and calendar CLI tools. It confirmed the presence of the himalaya mail client and inspected the hermes MCP profile structure to understand the local configuration state.

## Facts
- himalaya CLI is installed at /opt/homebrew/bin/himalaya
- himalaya has a 'default' account using SMTP backend
- himalaya configuration is located at ~/.config/himalaya/config.toml
- gmail and gcalcli CLI tools are not found in PATH
- Hermes profile default directory (~/.hermes/profiles/default/) contains config.yaml and several backups
- Hermes profile includes state.db, projects.db, and various cache/log directories

## Concepts
- CLI tools
- SMTP backend
- MCP configuration
- himalaya
- hermes

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/default/state.db`

_Importance: 3 · Confidence: 1_
