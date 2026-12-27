---
type: CommandRun
title: Investigated SSH identity/keyPath derivation in gateway connection code
description: Ran grep on electron/ssh-connection.ts to trace keyPath and identity usage
resource: agentmemory://observation/obs_mtdahhkb_2618ef63802e
tags: ["SSH key path derivation", "identity validation", "control socket path", "commandrun"]
timestamp: 2026-08-28T18:32:50.215694+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Searched electron/ssh-connection.ts to understand how identity/keyPath is derived for gateway SSH connections. Found that keyPath flows through validateKeyPath for safety, is used in controlSocketPath for socket naming alongside ownershipId/scope/effectiveConfigFingerprint, and is passed as '-i' to SSH via hostArgs.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- File searched: electron/ssh-connection.ts
- validateKeyPath() at line 116 rejects empty paths, control characters, and paths starting with dash
- controlSocketPath() at line 165 builds socket path from identity.keyPath, ownershipId, scope, effectiveConfigFingerprint
- hostArgs() at line 227 appends '-i keyPath' to SSH arguments when keyPath is present
- keyPath is assigned from cfg.keyPath around line 569 and passed into connection config with ownershipId, scope, effectiveConfigFingerprint

## Concepts
- SSH key path derivation
- identity validation
- control socket path

## Files
- `electron/ssh-connection.ts`

_Importance: 5 · Confidence: 1_
