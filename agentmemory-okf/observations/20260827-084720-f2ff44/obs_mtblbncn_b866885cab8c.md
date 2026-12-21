---
type: CommandRun
title: Removed BlueBubbles platform from Hermes config
description: Command run in /Users/davec to unset platforms.bluebubbles and verify the main config.
resource: agentmemory://observation/obs_mtblbncn_b866885cab8c
tags: ["Hermes config", "BlueBubbles platform", "config unset", "YAML config", "commandrun"]
timestamp: 2026-08-27T14:00:41.204876+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

The command removed the BlueBubbles platform configuration from the Hermes agent config and confirmed the change. Verification found only the Telegram platform block remaining under platforms:, and no bluebubbles entry in the main config.

## Facts
- Unset platforms.bluebubbles from /Users/davec/.hermes/config.yaml with exit code 0.
- Verification showed line 1134 starts platforms: and line 1135 telegram enabled: false, with no bluebubbles entries.
- Main config.yaml reported CLEAN for bluebubbles.

## Concepts
- Hermes config
- BlueBubbles platform
- config unset
- YAML config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
