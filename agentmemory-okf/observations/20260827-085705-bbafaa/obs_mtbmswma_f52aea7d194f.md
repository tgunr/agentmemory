---
type: CommandRun
title: Hermes config YAML validation failed; TurboQuant cleanup aborted
description: Terminal command run to parse /Users/davec/.hermes/config.yaml and stop TQ services
resource: agentmemory://observation/obs_mtbmswma_f52aea7d194f
tags: ["YAML parsing", "launchd services", "TurboQuant MLX", "Ollama", "commandrun"]
timestamp: 2026-08-27T14:42:05.984382+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

A diagnostic command intended to validate the Hermes YAML config and stop TurboQuant MLX serving processes failed immediately because config.yaml contains a YAML syntax error at line 673 column 65. The Python process exited with code 255 before any service cleanup (pkill, launchctl unload, port verification) could execute. The command had been pre-flagged as affecting launchd services and was auto-approved.

## Facts
- YAML parse failed with ScannerError: "mapping values are not allowed here" at config.yaml line 673, column 65
- Config path: /Users/davec/.hermes/config.yaml; Python 3.13.2 via pyenv
- Command exit code: 255; remaining cleanup steps (pkill turboquant_mlx.serve, launchctl unload plist, port checks) did not run
- Launchd plist path: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- Ports targeted: 127.0.0.1:8000 (TurboQuant) and 127.0.0.1:11434 (Ollama)
- Command was flagged for stopping/restarting hermes launchd service and auto-approved by smart approval

## Concepts
- YAML parsing
- launchd services
- TurboQuant MLX
- Ollama

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 4 · Confidence: 1_
