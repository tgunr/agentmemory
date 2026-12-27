---
type: Search
title: No tq/stop slash command definitions found
description: Searched ~/.hermes for tq-stop/tq_stop slash commands and config references
resource: agentmemory://observation/obs_mta8id2a_9d739c7cd813
tags: ["slash commands", "hermes config lookup", "tq-stop command", "search"]
timestamp: 2026-08-26T15:14:13.276548+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

Searched the Hermes configuration and filesystem for slash command definitions related to tq-stop/tq_switch. No YAML command files or config entries matching tq, stop, quick_command, or slash patterns were found, though a slash/commands source directory exists in the ui-tui app.

## Facts
- find for yaml/yml files under *commands* matching tq|stop returned no matching files
- Only relevant commands directory: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands
- grep for tq-stop|tq_stop|tq_switch in /Users/davec/.hermes/config.yaml returned no matches
- grep for quick_command|slash|/tq in config.yaml returned no matches

## Concepts
- slash commands
- hermes config lookup
- tq-stop command

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands`

_Importance: 3 · Confidence: 1_
