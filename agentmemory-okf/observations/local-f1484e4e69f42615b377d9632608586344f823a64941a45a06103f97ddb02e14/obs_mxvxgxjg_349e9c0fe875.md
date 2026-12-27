---
type: CommandRun
title: Candidate agentId computed via SHA-256 hash
description: Python code executed to derive a Hermes agent identifier
resource: agentmemory://observation/obs_mxvxgxjg_349e9c0fe875
tags: ["agent ID generation", "SHA-256 hashing", "Hermes profile", "commandrun"]
timestamp: 2026-12-20T14:14:55.946818+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

A Python snippet was executed to compute a candidate Hermes agentId by hashing a JSON-serialized identity list consisting of the local profile path, the platform guess "local", and an empty author string. The resulting ID, hermes-4533112f5019d5eba6e6194b84ee56ce, was printed successfully. This matters because it establishes the deterministic agent ID derivation method used for local Hermes profiles.

## Facts
- Home path used: /Users/davec/.hermes/profiles/develop
- Identity input: [home, "local", ""] (platform guessed as "local", author empty for local)
- AgentId format: "hermes-" + first 32 hex chars of SHA-256(json.dumps(identity))
- Resulting candidate agentId: hermes-4533112f5019d5eba6e6194b84ee56ce
- Execution succeeded with exit code 0 in ~0.01s, kernel session reused

## Concepts
- agent ID generation
- SHA-256 hashing
- Hermes profile

## Files
- `/Users/davec/.hermes/profiles/develop`

_Importance: 4 · Confidence: 1_
