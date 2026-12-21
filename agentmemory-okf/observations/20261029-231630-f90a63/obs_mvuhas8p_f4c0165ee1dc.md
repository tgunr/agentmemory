---
type: CommandRun
title: SSH chain reveals hermes profiles on mini.local
description: Ran nested SSH from local to pro.local to mini.local as davec
resource: agentmemory://observation/obs_mvuhas8p_f4c0165ee1dc
tags: ["SSH jump host / proxy", "environment variable fallback", "hermes profiles directory", "commandrun"]
timestamp: 2026-10-30T04:35:04.434818+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

Executed a double-SSH command to inspect the hermes configuration on mini.local. The HERMES_HOME variable is not set, so it falls back to /Users/davec/.hermes. Seven profiles exist there: ai, cc, default, designer, ollama, systems, and worker. This confirms the hermes environment and available profiles on the remote machine.

## Facts
- Command used nested SSH: local -> pro.local -> mini.local (user davec) with BatchMode=yes
- HERMES_HOME environment variable is UNSET on mini.local
- Default hermes home resolves to /Users/davec/.hermes
- Profiles directory listing: ai, cc, default, designer, ollama, systems, worker
- Command exited with code 0, no errors

## Concepts
- SSH jump host / proxy
- environment variable fallback
- hermes profiles directory

## Files
- `/Users/davec/.hermes/profiles`

_Importance: 3 · Confidence: 1_
