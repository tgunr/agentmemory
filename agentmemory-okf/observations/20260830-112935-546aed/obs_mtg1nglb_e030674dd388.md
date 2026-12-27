---
type: discovery
title: Environment check: Obsidian and basic-memory setup
description: Host mini.local; Obsidian 1.13.7 installed and running; basic-memory configured
resource: agentmemory://observation/obs_mtg1nglb_e030674dd388
tags: ["Obsidian", "basic-memory", "semantic search", "fastembed", "discovery"]
timestamp: 2026-08-30T16:48:50.867641+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic command to inspect the local environment. Obsidian is installed and currently running, and basic-memory is configured with a single "main" project pointing at ~/basic-memory, sqlite storage, and fastembed semantic search.

## Facts
- Host is mini.local; Obsidian.app installed at /Applications/Obsidian.app
- Obsidian config dir exists at ~/Library/Application Support/obsidian/ with obsidian.json and running instance (SingletonLock present)
- Obsidian asar versions present: 1.13.7 (current) and 1.9.12
- ~/basic-memory exists as symlink to .startup/basic-memory
- basic-memory config uses env dev, default project "main" at /Users/davec/basic-memory, local mode
- basic-memory uses sqlite backend with semantic search enabled via fastembed (bge-small-en-v1.5)

## Concepts
- Obsidian
- basic-memory
- semantic search
- fastembed

## Files
- `~/Library/Application Support/obsidian/obsidian.json`
- `~/.basic-memory/config.json`
- `~/basic-memory`

_Importance: 3 · Confidence: 1_
