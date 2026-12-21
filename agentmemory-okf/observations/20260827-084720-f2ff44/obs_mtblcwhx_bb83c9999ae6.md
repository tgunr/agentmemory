---
type: CommandRun
title: Remove stale BlueBubbles pending message and restart Hermes gateway
description: Cleanup then launchctl kickstart -k for ai.hermes.gateway
resource: agentmemory://observation/obs_mtblcwhx_bb83c9999ae6
tags: ["launchd", "launchctl kickstart -k", "Hermes gateway", "BlueBubbles pending messages", "service restart", "commandrun"]
timestamp: 2026-08-27T14:01:39.715031+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 7
confidence: 1
---
# Summary

A stale BlueBubbles pending-message JSON file was removed, then the Hermes gateway was force-restarted via launchctl kickstart -k without unloading the service. Both cleanup and restart succeeded with exit code 0, though the restart was flagged because it terminates running agents.

## Facts
- Deleted /Users/davec/.hermes/pending_messages/pending-685bd3f745fb49a58f27fcc249ee6b48.json; output reported "removed".
- Ran launchctl kickstart -k "gui/$(id -u)/ai.hermes.gateway" without unloading the service; command exited 0.
- The command was auto-approved because it was flagged as stopping/restarting the Hermes launchd service, which kills running agents.
- No error output was reported and the kickstart exit code was 0.

## Concepts
- launchd
- launchctl kickstart -k
- Hermes gateway
- BlueBubbles pending messages
- service restart

## Files
- `/Users/davec/.hermes/pending_messages/pending-685bd3f745fb49a58f27fcc249ee6b48.json`

_Importance: 7 · Confidence: 1_
