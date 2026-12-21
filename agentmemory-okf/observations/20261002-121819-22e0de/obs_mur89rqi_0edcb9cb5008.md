---
type: Observation
title: Inspected Hermes kanban and worker profile directories
description: Terminal listing of /Users/davec/.hermes/kanban/ and /Users/davec/.hermes/profiles/worker/
resource: agentmemory://observation/obs_mur89rqi_0edcb9cb5008
tags: ["Hermes agent profiles", "kanban workspace", "worker agent configuration", "config.yaml", "observation"]
timestamp: 2026-10-02T17:19:19.719383+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 2
confidence: 1
---
# Summary

A routine environment inspection mapped the Hermes kanban directory and the available agent profiles, drilling into the worker profile layout. This establishes the directory structure and config locations relevant to running or debugging the worker agent.

## Facts
- /Users/davec/.hermes/kanban/ contains attachments, boards, logs, workspaces, and .dispatcher.lock (empty file, modified Jun 24)
- Available profiles under /Users/davec/.hermes/profiles/: ai, cc, default, designer, ollama, systems, worker
- Worker profile directory contains config.yaml (4620 bytes, modified Oct 2 02:55), SOUL.md (667 bytes), .env (165 bytes, restricted permissions), and directories including cache, cron, logs, memories, backups, hooks, home, pairing, audio_cache, image_cache
- Worker profile also contains models_dev_cache.json (about 5.3 MB) and an auth.lock file
- Command exited with code 0; 2>/dev/null suppressed errors on missing paths

## Concepts
- Hermes agent profiles
- kanban workspace
- worker agent configuration
- config.yaml

## Files
- `/Users/davec/.hermes/kanban/`
- `/Users/davec/.hermes/profiles/`
- `/Users/davec/.hermes/profiles/worker/`
- `/Users/davec/.hermes/profiles/worker/config.yaml`
- `/Users/davec/.hermes/profiles/worker/SOUL.md`

_Importance: 2 · Confidence: 1_
