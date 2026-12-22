---
type: CommandRun
title: Kill TQ serve processes and check service health
description: Terminal cleanup/health check for turboquant MLX serve, launchd plist, and Ollama
resource: agentmemory://observation/obs_mtbmuyr3_b6e5ef85fc5a
tags: ["pkill -f self-match", "launchctl unload", "MLX LLM server health check", "Ollama service check", "port availability verification", "commandrun"]
timestamp: 2026-08-27T14:43:42.060903+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The agent ran a cleanup command to stop TurboQuant MLX serve processes and unload its launchd plist, then intended to verify port 8000 was down and Ollama was still up. Execution aborted immediately after the first echo with exit code 255, apparently because pkill -f matched the shell running the command itself. The follow-up health checks did not execute, so service states remain unconfirmed.

## Facts
- Command intended to run pkill -f 'turboquant_mlx.serve' to stop TurboQuant MLX serve processes.
- Command then attempted launchctl unload of /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist.
- Planned post-kill checks: curl http://127.0.0.1:8000/v1/models to confirm TQ port 8000 is down, and curl http://127.0.0.1:11434/api/tags to confirm Ollama is up.
- Command output was truncated after only the first echo line "=== kill TQ serves ==="; exit code was 255 with no error message.
- Likely cause: pkill -f 'turboquant_mlx.serve' matched the invoking shell/terminal process itself because the pattern appears in its own command line, killing the shell before port/ollama checks could run.
- Status of :8000, Ollama :11434, and launchd Ollama registration was therefore not verified in this run.

## Concepts
- pkill -f self-match
- launchctl unload
- MLX LLM server health check
- Ollama service check
- port availability verification

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 5 · Confidence: 1_
