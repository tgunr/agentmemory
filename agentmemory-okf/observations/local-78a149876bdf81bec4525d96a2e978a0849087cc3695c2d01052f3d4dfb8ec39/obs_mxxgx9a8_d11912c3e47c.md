---
type: CommandRun
title: Listed Freefall application support files
description: Terminal listing of ~/Library/Application Support/Freefall
resource: agentmemory://observation/obs_mxxgx9a8_d11912c3e47c
tags: ["macOS Application Support", "Freefall app data directory", "terminal directory listing", "commandrun"]
timestamp: 2026-12-21T16:07:16.544087+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A terminal command listed the Freefall application support directory on macOS, showing user data files including history.json, readiness.json, brain.json, and a signing keychain pass file, along with runs and models directories. No JSONL log files matched the wildcard. The command completed successfully with exit code 0.

## Facts
- Executed: ls -lt ~/Library/Application Support/Freefall 2>/dev/null | head -20; echo ---; ls -lt ~/Library/Application Support/Freefall/*.jsonl 2>/dev/null | head
- Exit code: 0, status: ok, duration: 800ms
- Directory contains history.json, readiness.json, brain.json, signing-keychain.pass, runs/ and models/ subdirectories
- No .jsonl files were found in the directory

## Concepts
- macOS Application Support
- Freefall app data directory
- terminal directory listing

## Files
- `~/Library/Application Support/Freefall`

_Importance: 3 · Confidence: 1_
