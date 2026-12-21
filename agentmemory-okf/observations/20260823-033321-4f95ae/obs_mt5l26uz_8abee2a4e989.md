---
type: file_write
title: Wrote launchctl guard and Ollama notes to memory-optimization skill
description: Documents dead ends for freeing Ollama RAM on mini.local
resource: agentmemory://observation/obs_mt5l26uz_8abee2a4e989
tags: ["macOS launchd", "launchctl bootout", "内容守卫 / content guard", "Hermes gateway", "Ollama memory usage", "osascript over SSH", "vm_stat parsing", "memory optimization skill", "file_write"]
timestamp: 2026-08-23T09:06:42.872406+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 7
confidence: 1
---
# Summary

Saved a reference document capturing hard-won lessons about macOS memory reclamation on mini.local. The key takeaway is that Hermes' static content guard refuses any launchctl bootout/unload/load/bootstrap invocation from inside the gateway, so Ollama's multi-GB llama-server can only be released by the user from an interactive terminal; osascript remains the guard-safe alternative. It also records the vm_stat trailing-dot parsing bug and its awk fix.

## Facts
- Created references/launchctl-guard-and-ollama.md inside skill macos-memory-optimization at /Users/davec/.hermes/skills/macos/macos-memory-optimization/
- Hermes gateway static content guard blocks any command/script containing launchctl bootout|unload|load|bootstrap, even in unexecuted --dry-run branches
- Block message states the command is refused because SIGTERM would propagate and kill the gateway before completion; a restart must run from a separate shell outside the running gateway
- Three identical guard failures occurred in one session; retries trip the tool-loop warning
- Ollama launchd jobs on mini.local: com.ollama.ollama, net.polymicro.ollama (PID 25114, owns the multi-GB llama-server), plus ai.hermes.gateway-ollama (Hermes's own — never stop), com.davec.ollama-lan, net.polymicro.ollama plists all KeepAlive=true
- Active Hermes session provider is remote Nous hy3:free, not local Ollama, so stopping local Ollama does not break the laptop-driven backend
- GUI apps idle used ~8-10 GB reclaimable; Ollama llama-server was largest (~3.9 GB idle, up to ~30 GB loaded)
- ollama stop <model> does not affect the GUI app's server; osascript quit of /Applications/Ollama.app is the only Hermes-safe path but KeepAlive may respawn it
- vm_stat prints counts with trailing dot (e.g. 525030.); awk -F'[:,]' parsing breaks bash arithmetic — fix with awk '{print $NF}' then ${var%.*}
- osascript over SSH validated guard-safe: System Events process listing returned live GUI app list; suspend/resume scripts should stay pure-osascript with no launchctl
- Host guard pattern recorded: case "$(hostname)" in *mini*) ;; *) exit 2 ;; esac for destructive remote scripts

## Concepts
- macOS launchd
- launchctl bootout
- 内容守卫 / content guard
- Hermes gateway
- Ollama memory usage
- osascript over SSH
- vm_stat parsing
- memory optimization skill

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/references/launchctl-guard-and-ollama.md`
- `~/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `~/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 7 · Confidence: 1_
