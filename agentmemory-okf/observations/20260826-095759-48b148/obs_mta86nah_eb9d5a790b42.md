---
type: CommandRun
title: Checked Ollama service status and tq artifacts on macOS
description: Terminal diagnostic for launchctl, LaunchAgents, and /tmp markers
resource: agentmemory://observation/obs_mta86nah_eb9d5a790b42
tags: ["macOS launchctl", "Ollama service", "Electron Squirrel framework", "LaunchAgents", "/tmp marker files", "commandrun"]
timestamp: 2026-08-26T15:05:06.631746+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic command to inspect Ollama's launchd service state, LaunchAgent plists, tq scripts, and /tmp marker files. Ollama is registered but not running; no persistent plist or tq scripts are installed, though several tq* temp artifacts remain in /tmp from prior sessions.

## Facts
- launchctl shows gui/501/com.ollama.ollama state = not running, managed by com.apple.xpc.ServiceManagement
- Ollama is an Electron app (com.electron.ollama, version 0.32.14) using Squirrel.framework with background arguments
- No LaunchAgent plist files exist at /Library/LaunchAgents or ~/Library/LaunchAgents
- No tq_stop.sh or tq-stop scripts found in PATH or home directory
- Multiple /tmp/tq* marker files exist (tq08, tq14, tq27, tq8 series) from user davec

## Concepts
- macOS launchctl
- Ollama service
- Electron Squirrel framework
- LaunchAgents
- /tmp marker files

## Files
- `/tmp/tq_switch_clean.sh`
- `/tmp/tq08_done.json`
- `/tmp/tq08_final.json`
- `/tmp/tq08_gen_raw.json`
- `/tmp/tq08-full.json`
- `/tmp/tq08-test.json`
- `/tmp/tq14_full.json`
- `/tmp/tq14_response.json`
- `/tmp/tq14-convert.log`
- `/tmp/tq14-convert2.log`
- `/tmp/tq27_resp.json`
- `/tmp/tq27_response.json`
- `/tmp/tq8_conv.log`
- `/tmp/tq8verify.json`

_Importance: 4 · Confidence: 1_
