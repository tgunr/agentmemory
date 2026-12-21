---
type: CommandRun
title: Ollama listening on 127.0.0.1:11500; probe proc absent; mini Samba mount scripts present
description: Diagnostic check of Ollama probe state and Samba mount tooling on macOS mini
resource: agentmemory://observation/obs_mwa4ybhr_2654c8f39c71
tags: ["Ollama server on custom port", "OLLAMA_HOST", "lsof port inspection", "pgrep process matching", "Samba/SMB mount scripts", "launchctl launchd agents", "model probing", "commandrun"]
timestamp: 2026-11-10T03:33:46.268408+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command checked the Ollama probe log, running probe processes, and Samba mount tooling on the macOS mini. The probe log was empty and no probe_models process was found, but Ollama itself is confirmed listening on 127.0.0.1:11500 as PID 99518. The host has Samba mount/unmount scripts in ~/bin and a launchd agent com.user.mount-samba-shares that is loaded but currently idle.

## Facts
- tail -20 /tmp/probe_ollama.log produced no output (log missing or empty)
- pgrep for pattern "OLLAMA_HOST=127.0.0.1:11500" and for "probe_models" returned no matching processes
- lsof -nP -iTCP:11500 shows ollama PID 99518 (user davec) LISTEN on 127.0.0.1:11500 IPv4
- ~/bin contains mount-related scripts: httpmount, mount-samba-shares.sh, mount_mbphd, mount_pve, unmount-samba-shares.sh
- launchctl list shows com.user.mount-samba-shares loaded but not running (PID "-", status 0), plus com.apple.unmountassistant.useragent and com.apple.security.DiskUnmountWatcher
- Command exit code 0

## Concepts
- Ollama server on custom port
- OLLAMA_HOST
- lsof port inspection
- pgrep process matching
- Samba/SMB mount scripts
- launchctl launchd agents
- model probing

## Files
- `/tmp/probe_ollama.log`
- `~/bin/mount-samba-shares.sh`
- `~/bin/unmount-samba-shares.sh`
- `~/bin/httpmount`
- `~/bin/mount_mbphd`
- `~/bin/mount_pve`

_Importance: 4 · Confidence: 1_
