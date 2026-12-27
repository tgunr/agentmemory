---
type: CommandRun
title: Verified Hermes gateway service and restart helper pattern
description: Checked skill docs/scripts for launchctl kickstart usage
resource: agentmemory://observation/obs_mtln0iu8_61ac9ec53f8b
tags: ["launchctl kickstart", "gateway service", "hermes-slash-command-dispatch", "commandrun"]
timestamp: 2026-09-03T14:45:43.133502+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The command searched Hermes skill documentation and scripts for existing launchctl kickstart patterns, finding one documented case in the slash-command dispatch skill. It also confirmed the gateway launchd service name is ai.hermes.gateway and that it is currently loaded.

## Facts
- Only matching restart-helper pattern found was in /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md line 244.
- The skill doc states a patched methods_tools.py requires launchctl kickstart of ai.hermes.gateway and warns not to kill the gateway manually.
- launchctl list showed service ai.hermes.gateway with PID 65621 and last exit status 1.

## Concepts
- launchctl kickstart
- gateway service
- hermes-slash-command-dispatch

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 4 · Confidence: 1_
