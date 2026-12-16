---
type: CommandRun
title: Attempted gateway restart via launchctl
description: Running subprocess to kickstart hermes-gateway
resource: agentmemory://observation/obs_mwxjw18g_362d04be10e1
tags: ["launchctl", "macOS service management", "launchd", "GUI domain", "commandrun"]
timestamp: 2026-11-26T12:50:35.968263+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 5
confidence: 1
---
# Summary

The attempt to restart the hermes-gateway service using launchctl failed because the service could not be found in the specified GUI domain. This indicates the service identifier might be incorrect or the service is not currently loaded for user 501.

## Facts
- Command executed: launchctl kickstart -k gui/501/com.davec.hermes-gateway
- Exit code: 113
- Error: Could not find service "com.davec.hermes-gateway" in domain for user gui: 501
- Browser profile warning: default browser is not a supported Chromium browser; using fresh profile instead

## Concepts
- launchctl
- macOS service management
- launchd
- GUI domain

_Importance: 5 · Confidence: 1_
