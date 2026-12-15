---
type: CommandRun
title: Archive Hermes profiles
description: Moving ollama and worker profiles to a retired directory
resource: agentmemory://observation/obs_mxmwi7z0_8db98e967bf2
tags: ["profile management", "directory archiving", "shell scripting", "commandrun"]
timestamp: 2026-12-14T06:38:00.924851+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The agent executed a shell script to archive specific Hermes profiles (ollama and worker) by moving them to a retired directory with timestamps. This was done to clean up the active profiles directory while preserving the profile data and state databases.

## Facts
- Profiles 'ollama' and 'worker' were moved from $HOME/.hermes/profiles/ to $HOME/.hermes/_retired/
- New directory names include a timestamp: 20261214_003800
- The 'state.db' files were successfully moved along with their respective profiles
- Remaining profiles in $HOME/.hermes/profiles/ include: ai, cc, default, designer, and systems

## Concepts
- profile management
- directory archiving
- shell scripting

## Files
- `/Users/davec/.hermes/profiles/ollama`
- `/Users/davec/.hermes/profiles/worker`
- `/Users/davec/.hermes/_retired/ollama-20261214_003800/state.db`
- `/Users/davec/.hermes/_retired/worker-20261214_003800/state.db`

_Importance: 4 · Confidence: 1_
