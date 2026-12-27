---
type: CommandRun
title: List macOS code signing identities
description: Terminal command found 2 valid codesigning identities
resource: agentmemory://observation/obs_mxxi3c8e_4f2f974dc2af
tags: ["macOS code signing", "security find-identity", "codesigning identities", "commandrun"]
timestamp: 2026-12-21T16:39:59.918021+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

The agent queried the macOS keychain for available code signing identities using security find-identity. Two valid identities were discovered, including a Developer ID Application for David Carlton and a Reminders Kanban Dev identity, confirming the system is configured for code signing.

## Facts
- Executed: security find-identity -v -p codesigning 2>&1 | head -20
- Found 2 valid identities: Developer ID Application: David Carlton (BG856GB4D8) and Reminders Kanban Dev
- Exit code: 0, status: ok, duration: 903ms

## Concepts
- macOS code signing
- security find-identity
- codesigning identities

_Importance: 4 · Confidence: 1_
