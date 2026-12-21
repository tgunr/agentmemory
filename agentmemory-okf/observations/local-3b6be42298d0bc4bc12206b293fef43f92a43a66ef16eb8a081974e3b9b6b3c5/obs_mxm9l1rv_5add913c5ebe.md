---
type: CommandRun
title: Checked Hermes LaunchAgents, gateway registration, and agent log
description: Terminal diagnostic of macOS LaunchAgents, launchctl, and ~/.hermes/logs/agent.log
resource: agentmemory://observation/obs_mxm9l1rv_5add913c5ebe
tags: ["macOS LaunchAgents", "launchctl", "Hermes gateway", "plugin import failure", "graceful shutdown", "SIGTERM", "commandrun"]
timestamp: 2026-12-13T19:56:21.691877+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

The terminal command checked macOS Hermes LaunchAgents and launchd registration, then searched the agent log around 13:47. The gateway appears to have shut down cleanly under systemd, but two platform plugins failed to import during shutdown, and log output was truncated before full provider registration details.

## Facts
- LaunchAgents directory contains ai.hermes.basic-memory-obsidian-backfill.plist, ai.hermes.webui-watchdog.plist, ai.hermes.webui.plist, and com.davec.hermes.gitautocommit.plist.
- launchctl print gui/$(id -u)/ai.hermes.gateway produced no output, so the gateway is not registered under that launchd label.
- Log line 1701 shows gateway received SIGTERM as a planned gateway stop at 2026-12-13 13:47:15,958 with under_systemd=yes and parent_pid=1.
- Plugin load warnings: telegram-platform cannot import mark_live_gate_baseline from gateway.platforms._shared; email-platform cannot import hash_for_log from gateway.platforms.helpers.
- Shutdown notifications were sent to telegram:7451734548 and email:davec@polymicro.net; drain finished in 0.00s with zero active sessions, cron, API, or deferred tasks.
- An asyncio task exception was never retrieved logged at 13:47:19.033; output was truncated after plugin provider registration lines.
- Plugin updates are available for elevenlabs-music, google, hermes-mobile-app-connector, homeassistant, memory-wiki, and web-search-plus.

## Concepts
- macOS LaunchAgents
- launchctl
- Hermes gateway
- plugin import failure
- graceful shutdown
- SIGTERM

## Files
- `~/Library/LaunchAgents/`
- `~/.hermes/logs/agent.log`

_Importance: 4 · Confidence: 1_
