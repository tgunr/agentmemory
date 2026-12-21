---
type: CommandRun
title: Ollama launchd restart command aborted after pkill
description: Script died with exit 255 right after the kill step, before launchctl reload
resource: agentmemory://observation/obs_mti6us2b_cb85ff22663e
tags: ["launchd LaunchAgent management", "pkill self-match pitfall", "Ollama service troubleshooting", "Ollama サービス再起動", "macOS 服务重启", "external volume mount dependency", "commandrun"]
timestamp: 2026-09-01T04:50:02.765858+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 5
confidence: 1
---
# Summary

The agent tried to clear stuck Ollama launcher scripts that were hanging on an unmounted or unavailable /Volumes/AI volume and then reload the launchd agent. The command terminated with exit code 255 immediately after the pkill stage, so the service was never restarted or verified. The pkill pattern almost certainly matched the invoking shell's own command line, killing the session; a safer retry would use the full script path with anchors and exclude the current PID, or use launchctl alone and check the LaunchAgent state.

## Facts
- Command intended to pkill stuck /Users/davec/.ollama/start-ollama.sh scripts blocked on the /Volumes/AI mount
- Only "=== killing stuck scripts ===" was emitted; process exited with code 255
- Restart target is launchd agent com.davec.ollama-lan with plist at ~/Library/LaunchAgents/com.davec.ollama-lan.plist
- Verification steps that never ran: launchctl kickstart/unload/load, launchctl list, pgrep, lsof -iTCP:11434, curl http://127.0.0.1:11434/api/ps, log tails of ~/Library/Logs/ollama-lan.err.log and .out.log
- Likely cause: pkill matched and terminated the shell running the command itself (pattern matched its own command line), or the 30s timeout/abnormal termination propagated as 255
- Expected Ollama API port is 11434

## Concepts
- launchd LaunchAgent management
- pkill self-match pitfall
- Ollama service troubleshooting
- Ollama サービス再起動
- macOS 服务重启
- external volume mount dependency

## Files
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `/Users/davec/Library/Logs/ollama-lan.err.log`
- `/Users/davec/Library/Logs/ollama-lan.out.log`

_Importance: 5 · Confidence: 1_
