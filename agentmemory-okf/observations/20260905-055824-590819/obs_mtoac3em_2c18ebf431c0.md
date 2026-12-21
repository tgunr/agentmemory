---
type: Observation
title: Patched ollama-management skill with launchd pitfalls
description: Skill patch succeeded and added process supervision guidance for Ollama on macOS.
resource: agentmemory://observation/obs_mtoac3em_2c18ebf431c0
tags: ["launchd job management", "Ollama server startup", "process supervision and exec", "environment variable propagation", "skill patching", "observation"]
timestamp: 2026-09-05T11:14:06.518937+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 6
confidence: 1
---
# Summary

A skill patch added operational guidance for running Ollama under launchd on macOS. It covers avoiding a blocking external-volume wait loop and avoiding backgrounding the final exec so launchd can track the real server and its environment.

## Facts
- skill_manage patch operation for skill ollama-management succeeded with 1 operation applied.
- The patched skill documents that a startup wait loop for /Volumes/AI/ollama/.ollama/models/blobs can block startup, causing launchd to respawn a stuck job and port 11434 never to come up.
- The recommended pattern checks for the external volume path, sets OLLAMA_MODELS_PATH to /Volumes/AI/ollama/.ollama/models when present, otherwise warns, uses /Users/davec/.ollama/models, creates that directory, exports OLLAMA_MODELS, and execs /usr/local/bin/ollama serve.
- The patch adds a warning that a trailing background ampersand on the final exec orphans ollama from launchd: launchd tracks the script, sees a clean exit, and respawns it while the real server remains untracked and may not receive later environment variables.
- Symptoms noted include no ollama process in ps aux or an untracked stray, launchctl print showing the job cycling with 0 active count, and custom OLLAMA_HOST, OLLAMA_KEEP_ALIVE, or OLLAMA_MODELS values not applying; verify with ps eww on the live PID filtered for OLLAMA after launchctl kickstart -k gui/$(id -u)/LABEL.
- The guidance says to bootout and disable competing launchd Ollama agents before testing, because another agent can win the port 11434 race and mask the bug; verify with lsof -iTCP:11434 -sTCP:LISTEN that the listening PID matches the intended job.

## Concepts
- launchd job management
- Ollama server startup
- process supervision and exec
- environment variable propagation
- skill patching

## Files
- `ollama-management`

_Importance: 6 · Confidence: 1_
