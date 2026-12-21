---
type: CommandRun
title: Re-enable and bootstrap disabled KiloUsageBar launchd agent on macOS
description: Diagnosed disabled LaunchAgent in gui/501 domain and started it via launchctl enable + bootstrap
resource: agentmemory://observation/obs_munyjva3_e7ef15b5b7b4
tags: ["launchd", "launchctl bootstrap", "launchctl enable", "launchctl kickstart", "macOS LaunchAgents", "gui domain", "LaunchAgent disabled troubleshooting", "commandrun"]
timestamp: 2026-09-30T10:23:56.184795+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

The KiloUsageBar LaunchAgent was disabled in the Aqua GUI domain (gui/501), so kickstart could not locate it. Enabling the service via `launchctl enable` and then re-bootstrapping the plist from ~/Library/LaunchAgents successfully started the KiloUsageBar process. This documents the correct recovery procedure for a disabled per-user launchd agent.

## Facts
- launchctl managername returned "Aqua" (GUI session).
- USER UID resolved to 501; `launchctl print-disabled gui/501` listed "com.davec.kilousagebar" => disabled.
- `launchctl kickstart -k gui/501/com.davec.kilousagebar` failed: "Could not find service \"com.davec.kilousagebar\" in domain for user gui: 501" (disabled agents are not loaded/known).
- Fix sequence: `launchctl enable gui/501/com.davec.kilousagebar` then `launchctl bootstrap gui/501 ~/Library/LaunchAgents/com.davec.kilousagebar.plist`.
- After 2s sleep, process running: PID 57908, `/Users/davec/.hermes/scripts/KiloUsageBar`, user davec, state S, started 5:23AM.
- Command exit code 0.

## Concepts
- launchd
- launchctl bootstrap
- launchctl enable
- launchctl kickstart
- macOS LaunchAgents
- gui domain
- LaunchAgent disabled troubleshooting

## Files
- `~/Library/LaunchAgents/com.davec.kilousagebar.plist`
- `/Users/davec/.hermes/scripts/KiloUsageBar`

_Importance: 5 · Confidence: 1_
