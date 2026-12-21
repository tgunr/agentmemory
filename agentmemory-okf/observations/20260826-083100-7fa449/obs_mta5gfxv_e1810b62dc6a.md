---
type: Observation
title: Loaded macos-memory-optimization skill for Mac RAM cleanup
description: Skill view returned guidance on quitting idle GUI apps over SSH plus launchctl and Ollama limitations.
resource: agentmemory://observation/obs_mta5gfxv_e1810b62dc6a
tags: ["macOS memory optimization", "osascript and System Events process listing", "launchd and launchctl restrictions", "Ollama model unloading", "vm_stat memory parsing", "SSH remote process management", "host guard", "observation"]
timestamp: 2026-08-26T13:48:44.847203+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 6
confidence: 1
---
# Summary

A skill view supplied a validated workflow for reclaiming RAM on a remote Mac by quitting idle GUI apps while protecting the Hermes and Finder processes. The key constraints are that launchctl manipulation is statically blocked by the Hermes gateway, so Ollama cannot be unloaded from a slash command and must be handled in an interactive terminal. This matters because repeated attempts to use launchctl would fail and could risk stopping the gateway itself.

## Facts
- Skill description: quit idle GUI apps over SSH to free RAM on a Mac backend.
- List GUI apps over SSH with osascript -e 'tell application "System Events" to get name of (processes whose background only is false)'.
- Gracefully quit each app except a protected set, minimum Hermes and Finder; escalate to kill by PID from unix id of processes whose name is X, then kill -9 as last resort if it ignores quit after about 8s, to avoid hanging on unsaved-document dialogs.
- Memory-available proxy parses vm_stat free plus inactive plus purgeable pages times sysctl -n hw.pagesize; numbers carry a trailing dot such as 525030. that breaks bash arithmetic, so strip with ${var%.*}; 0.0 GiB output means a non-numeric token was captured.
- Any script containing launchctl bootout, unload, load, or bootstrap is refused by the gateway static content guard even in a dry-run branch that never executes it, with an error saying it cannot restart or stop the gateway and to run hermes gateway restart from a separate shell outside the running gateway.
- Cannot stop or start macOS launchd services including Ollama from a Hermes slash command; 3 blocked runs were observed in one session.
- Ollama GUI server runs under launchd job net.polymicro.ollama with KeepAlive=true and owns the multi-GB llama-server; freeing it requires launchctl bootout, which is blocked, so the user must do it from an interactive terminal on the Mac.
- Never target ai.hermes.* or hermes launchd jobs from a script; filter labels containing hermes out of any job list.
- Host guard: refuse destructive remote scripts unless hostname matches the intended target such as *mini*.
- Decision insight: confirm the active backend is not using local Ollama before stopping it; the observed Hermes session used the remote Nous provider hy3:free, so local Ollama was unused and safe, but per-session verification is needed since SillyTavern and experiments may use it.
- ollama list and ollama ps can hang if the local server is unresponsive, which is itself a reason to stop it.
- Skill files include references/launchctl-guard-and-ollama.md with the probe transcript, observed launchd labels, and failed launchctl attempts, and scripts/suspend-mini.sh.

## Concepts
- macOS memory optimization
- osascript and System Events process listing
- launchd and launchctl restrictions
- Ollama model unloading
- vm_stat memory parsing
- SSH remote process management
- host guard

## Files
- `references/launchctl-guard-and-ollama.md`
- `scripts/suspend-mini.sh`

_Importance: 6 · Confidence: 1_
