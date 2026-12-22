---
type: CommandRun
title: Stopped and disabled Ollama; verified data symlinks
description: macOS launchd service net.polymicro.ollama was disabled and Ollama data directories confirmed
resource: agentmemory://observation/obs_mtoa35ai_24d7eacaa7ab
tags: ["macOS launchctl", "launchd service management", "Ollama", "symlinked model and log directories", "external volume /Volumes/AI", "commandrun"]
timestamp: 2026-09-05T11:07:09.062809+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 4
confidence: 1
---
# Summary

The command stopped the per-user Ollama launchd service and disabled it from auto-starting, then ensured the Ollama log and model directories existed. Verification showed both paths are symlinks onto the external /Volumes/AI/ollama volume, so Ollama data remains stored outside the home directory.

## Facts
- Ran launchctl bootout gui/$(id -u)/net.polymicro.ollama and launchctl disable gui/$(id -u)/net.polymicro.ollama for the current user.
- Ran mkdir -p for /Users/davec/.ollama/logs and /Users/davec/.ollama/models.
- ls -ld showed /Users/davec/.ollama/logs is a symlink to /Volumes/AI/ollama/.ollama/logs/ owned by davec staff, dated Apr 13 2025.
- ls -ld showed /Users/davec/.ollama/models is a symlink to /Volumes/AI/ollama/.ollama/models owned by davec staff, dated Jul 30 2025.
- Observed output contained only the ls -ld results; exit code was 0.

## Concepts
- macOS launchctl
- launchd service management
- Ollama
- symlinked model and log directories
- external volume /Volumes/AI

## Files
- `/Users/davec/.ollama/logs`
- `/Users/davec/.ollama/models`
- `/Volumes/AI/ollama/.ollama/logs/`
- `/Volumes/AI/ollama/.ollama/models`

_Importance: 4 · Confidence: 1_
