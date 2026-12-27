---
type: CommandRun
title: List Hermes profile directories, cnc missing
description: Terminal inspection of /Users/davec/.hermes/profiles/
resource: agentmemory://observation/obs_msaxvgjp_f79d8bda33e9
tags: ["directory listing", "profile management", "Hermes configuration", "commandrun"]
timestamp: 2026-08-01T22:24:32.374577+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

A terminal command enumerated the profile directories under the user's Hermes configuration and confirmed that a 'cnc' profile directory is absent, while nine other profiles are present. This matters because code or tooling likely expects a 'cnc' profile to exist.

## Facts
- 9 profile directories exist: ai, cc, default, develop, ollama, personal, pveroot, ranch, shop
- /Users/davec/.hermes/profiles/cnc does not exist
- Command exit code was 0 with no error

## Concepts
- directory listing
- profile management
- Hermes configuration

## Files
- `/Users/davec/.hermes/profiles/`

_Importance: 3 · Confidence: 1_
