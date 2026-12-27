---
type: discovery
title: macos-memory-optimization skill content retrieved
description: Viewed skill for quitting idle GUI apps over SSH to free Mac RAM
resource: agentmemory://observation/obs_mta65oaq_b7dce6186bd9
tags: ["macOS memory optimization", "osascript GUI app management", "vm_stat parsing", "launchctl gateway restriction", "pkill SSH session hazard", "discovery"]
timestamp: 2026-08-26T14:08:22.079331+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Retrieved the full content of the macos-memory-optimization skill, which documents validated techniques for freeing RAM on a Mac backend by quitting idle GUI apps over SSH. The observation captures critical operational pitfalls: launchctl is blocked inside the Hermes gateway, pkill -f can kill the SSH session it runs in, and vm_stat output requires dot-stripping for correct memory math. These details prevent repeated failed attempts and unsafe commands in future sessions.

## Facts
- Skill name: macos-memory-optimization; description: Quit idle GUI apps over SSH to free RAM on a Mac backend.
- Protected apps that must NOT be quit: Hermes, Finder, iTerm2.
- Live GUI app list via osascript: tell application "System Events" to get name of (processes whose background only is false).
- vm_stat numbers carry a trailing dot (e.g. 525030.) that breaks bash arithmetic; strip with ${var%.*} before arithmetic.
- launchctl bootout/unload/load/bootstrap is statically blocked from Hermes gateway; Ollama GUI app (launchd job net.polymicro.ollama) cannot be stopped from Hermes slash commands.
- pkill -f in a bash loop matches its own argv and kills the SSH session/exit 255; safe alternatives are pgrep -x or explicit PID lists captured outside the kill loop.
- Graceful quit escalation: osascript quit, poll running status, after ~8s get unix id and kill -9 as last resort to avoid hanging on unsaved-document dialogs.
- Never target ai.hermes.* or hermes launchd jobs from scripts — that kills the gateway; filter labels containing hermes out of any job list.

## Concepts
- macOS memory optimization
- osascript GUI app management
- vm_stat parsing
- launchctl gateway restriction
- pkill SSH session hazard

## Files
- `macos-memory-optimization`

_Importance: 5 · Confidence: 1_
