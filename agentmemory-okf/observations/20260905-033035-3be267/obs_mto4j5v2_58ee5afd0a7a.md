---
type: CommandRun
title: List remote branches for hermes-agent repository
description: Ran git ls-remote --heads origin in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mto4j5v2_58ee5afd0a7a
tags: ["git ls-remote", "remote branch enumeration", "feature branch naming conventions", "commandrun"]
timestamp: 2026-09-05T08:31:38.604081+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 2
confidence: 1
---
# Summary

Enumerated the first 40 remote branch heads from origin to survey available branches in the Hermes agent repository. The repo has many feature branches organized by prefix (bb/, austin/, amp-inspired/, etc.), suggesting active parallel development across desktop, backend, and integration work.

## Facts
- Command: git ls-remote --heads origin | sed -n '1,40p'
- Exit code: 0, no error
- 40 remote branches listed from origin
- Workdir: /Users/davec/.hermes/hermes-agent
- Branch prefixes include UI, add-*, alice/*, amp-inspired/*, api-server-*, architecture-*, ascii-*, asyncio, atropos-*, austin/*, bb/*

## Concepts
- git ls-remote
- remote branch enumeration
- feature branch naming conventions

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
