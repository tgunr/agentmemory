---
type: CommandRun
title: Listed ~/.hermes directory contents
description: Terminal command checked for hermes-agent directories and listed ~/.hermes
resource: agentmemory://observation/obs_mxyhagxa_08008f7296ca
tags: ["directory listing", "hermes agent configuration", "file system exploration", "commandrun"]
timestamp: 2026-12-22T09:05:19.150739+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to locate hermes-agent directories and list the contents of ~/.hermes. The command succeeded, confirming that /Users/davec/.hermes/hermes-agent exists and revealing the ~/.hermes directory structure which includes configuration files, authentication files, backups, logs, and caches.

## Facts
- Command: ls -d ~/.hermes/hermes-agent ~/projects/hermes-agent ~/sources/hermes-agent 2>/dev/null; ls ~/.hermes | head -40
- Exit code: 0, duration: 130ms, status: ok
- /Users/davec/.hermes/hermes-agent exists
- ~/.hermes contains: _retired, agentmemory_observer_debug.log, auth.json, auth.lock, backups, bin, config.yaml, config.yaml.bak files, cache, checkpoints, cloud_install_accounts.json, composer-pastes, and many others
- User home directory is /Users/davec

## Concepts
- directory listing
- hermes agent configuration
- file system exploration

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes`

_Importance: 2 · Confidence: 1_
