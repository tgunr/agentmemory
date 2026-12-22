---
type: FileRead
title: Read OKF Mirror operational recipe
description: /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/okf-mirror.md
resource: agentmemory://observation/obs_mu70qgmo_8b27f8b449e2
tags: ["AgentMemory OKF mirror", "git submodule bare repo mirror", "cron automated backup", "okf-bridge.py", "fileread"]
timestamp: 2026-09-18T13:52:58.026567+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Read the OKF Mirror documentation describing the automated shadow of the local AgentMemory service into a git-diffable OKF submodule. The document outlines the component map, one-time submodule setup with local file transport override, and the hardened mirror script with its failure and success contracts for cron-based nightly runs.

## Facts
- OKF Mirror is an automated AgentMemory → OKF v0.1 markdown bundle mirror, built 2026-07-20 and hardened 2026-07-22
- Components: Bridge at /Volumes/AI/agentmemory-hooks/okf-bridge.py; Mirror script at /Volumes/AI/agentmemory-hooks/mirror-okf.sh; Bare origin at /Volumes/AI/agentmemory-okf.git; Submodule at /Volumes/AI/agentmemory/agentmemory-okf
- Cron job `agentmemory-okf-mirror` (id 9dfd463ca7d0) runs nightly at 0 3 * * * with deliver='bluebubbles'
- Local git file transport requires `protocol.file.allow=always` (git ≥2.38 blocks it by default)
- Mirror script exports via http://127.0.0.1:3111 with retries, loads secret from ~/.agentmemory/.env, transforms with okf_bridge.py, then commits and pushes into the submodule
- Failure contract prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1; success contract prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED

## Concepts
- AgentMemory OKF mirror
- git submodule bare repo mirror
- cron automated backup
- okf-bridge.py

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/okf-mirror.md`

_Importance: 5 · Confidence: 1_
