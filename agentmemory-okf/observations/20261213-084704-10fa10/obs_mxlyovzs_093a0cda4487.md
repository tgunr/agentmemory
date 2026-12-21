---
type: CommandRun
title: hermes update migrated configs v54→v58 and installed chromium/git
description: terminal: hermes update --plan 2>&1 | tail -40, exit 0, ~102s
resource: agentmemory://observation/obs_mxlyovzs_093a0cda4487
tags: ["hermes CLI", "config migration", "toolset configuration", "service restart", "commandrun"]
timestamp: 2026-12-13T14:51:25.048319+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 6
confidence: 1
---
# Summary

The hermes update command ran successfully in about 102 seconds, migrating configuration formats from v54 to v58 across seven profiles and installing git and chromium. Several platforms (google_chat, teams) have empty toolsets, and cli/telegram reference an unknown 'messaging' toolset, requiring reconfiguration. A desktop-ssh service (pid 89641) needs restarting upon reconnection.

## Facts
- Command: hermes update --plan 2>&1 | tail -40 (timeout 120s)
- Duration: 102581 ms, exit_code: 0, status: ok
- Config format updated v54 → v58 for profiles: ai, cc, designer, ollama, systems, worker
- Removed delegation.max_iterations=250 (now unlimited); voice.voice_chat_mode=chained kept
- Warnings: google_chat and teams have empty toolsets; cli/telegram reference unknown toolset 'messaging'
- Installed: git v1.0.3 @ 0d1146454c, chromium (default tool)
- Service to restart: serve [default] pid 89641 (desktop-ssh)
- Update complete v1.0.3 [main @ 0d1146454c]

## Concepts
- hermes CLI
- config migration
- toolset configuration
- service restart

_Importance: 6 · Confidence: 1_
