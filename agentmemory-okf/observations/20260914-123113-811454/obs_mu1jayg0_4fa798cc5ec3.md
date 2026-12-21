---
type: FileRead
title: Gateway crash-loop diagnosis reference loaded
description: Hermes gateway control skill reference for constant restarts
resource: agentmemory://observation/obs_mu1jayg0_4fa798cc5ec3
tags: ["gateway crash-loop diagnosis", "launchd versus systemd mislabel on macOS", "Hermes Desktop app gateway lifecycle watchdog", "SIGTERM restart loop", "Telegram polling platform health check", "gateway.notify_interval heartbeat timeout", "fileread"]
timestamp: 2026-09-14T17:46:10.267952+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

A Hermes gateway control reference was loaded for diagnosing a gateway that exits and restarts every few seconds while platforms connect then drop. The document distinguishes a desktop-app launchd lifecycle watchdog from a genuine gateway hang, with commands for measuring restart timing, identifying the SIGTERM sender, checking platform health, and choosing a fix. The output was truncated before the rest of the genuine-hang section.

## Facts
- Symptom: the Hermes gateway exits and restarts every N seconds forever, and Telegram/Discord platforms connect then drop each cycle; ~/.hermes/gateway-starts.log has one epoch timestamp per gateway start.
- Measure restart frequency with cat ~/.hermes/gateway-starts.log; gaps between timestamps show cycle period, and ~90-second gaps suggest a watchdog is restarting it.
- Identify the SIGTERM sender with tail -30 ~/.hermes/logs/gateway.log | grep "Shutdown context"; under_systemd=yes parent_pid=1 means launchd on macOS, not actual systemd, because Hermes mislabels launchd as systemd.
- If parent_name=? in the log, the sender is launchd or a launchd-supervised process; launchctl list | grep hermes shows entries like ai.hermes.gateway for the default profile and ai.hermes.gateway-ollama for a per-profile gateway.
- Check for multiple gateways with ps aux | grep "hermes.*gateway.*--replace" | grep -v grep; if several gateway processes and the desktop app are running, the desktop lifecycle manager may be SIGTERM-ing the wrong gateway or all of them.
- Compare gateway-starts.log hourly start counts with desktop app activity; a dramatic jump while the desktop app was active indicates the desktop app is the trigger.
- Check platform health with grep "Connected to Telegram|Disconnected from Telegram" ~/.hermes/logs/gateway.log | tail -10; if Telegram connects each cycle and disconnects ~0.7-1s later when killed, the platform is healthy and the gatekeeper is the problem.
- Check unclean exits with grep "exited UNCLEANLY" ~/.hermes/logs/gateway.log | tail -5; unclean exits with last_heartbeat_at suggest a genuine hang, while absent unclean exits and repeated exit_clean indicate clean SIGTERM cycles by a gatekeeper.
- Cause A is the Hermes Desktop app gateway lifecycle watchdog, most common on macOS; false positives can occur when the event loop is briefly blocked by MCP server startup or an agent run, on a genuine heartbeat timeout governed by gateway.notify_interval, or when desktop state is stale after a Hermes update.
- Cause A evidence includes under_systemd=yes parent_pid=1, clean exits every ~90s, Telegram connecting each cycle, and desktop.log showing "Hermes backend exited (SIGTERM)".
- Cause A fix: launchctl stop ai.hermes.gateway then run hermes gateway run standalone, or run hermes gateway install and hermes gateway start for a standalone launchd service; if desktop gateway management is needed, investigate the false positive rather than disabling it.
- Cause B is a genuine gateway hang where the event loop is blocked, the heartbeat is not firing, and the watchdog SIGTERMs the gateway; evidence includes exited UNCLEANLY, high loadavg during cycles, and MCP servers consuming CPU.
- The loaded skill output was truncated after the beginning of Cause B, so later details are unavailable.

## Concepts
- gateway crash-loop diagnosis
- launchd versus systemd mislabel on macOS
- Hermes Desktop app gateway lifecycle watchdog
- SIGTERM restart loop
- Telegram polling platform health check
- gateway.notify_interval heartbeat timeout

## Files
- `references/gateway-restart-loop-diagnosis.md`

_Importance: 3 · Confidence: 1_
