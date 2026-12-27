---
type: CommandRun
title: Probe and cleanup of ollama listener ports
description: Terminal command killed probe listener on 11505, confirmed main ollama serve on 11434
resource: agentmemory://observation/obs_mwa6whrv_cc0347b0c9b1
tags: ["TCP port probing", "process cleanup", "ollama serve", "lsof listener inspection", "commandrun"]
timestamp: 2026-11-10T04:28:20.343848+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

A terminal command probed for stray ollama listeners on ports 11500-11509, found PID 89211 on 127.0.0.1:11505, sent it SIGTERM, waited 3 seconds, then verified only the legitimate ollama serve process (PID 65049) on port 11434 remained. This cleaned up a temporary probe listener while preserving the main service.

## Facts
- Command scanned TCP LISTEN ports 11500-11509 and killed matching PIDs
- Before cleanup: ollama PID 89211 listening on 127.0.0.1:11505 was found and terminated
- After cleanup: ollama PID 65049 (/usr/local/bin/ollama serve) listening on *:11434 remains
- Exit code 0, no errors reported

## Concepts
- TCP port probing
- process cleanup
- ollama serve
- lsof listener inspection

_Importance: 5 · Confidence: 1_
