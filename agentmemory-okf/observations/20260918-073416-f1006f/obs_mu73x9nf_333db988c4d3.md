---
type: FileRead
title: OKF Mirror skill documentation viewed
description: references/okf-mirror.md — agentmemory-hermes-integration
resource: agentmemory://observation/obs_mu73x9nf_333db988c4d3
tags: ["AgentMemory OKF mirror", "Hermes cron job", "git submodule / file:// transport", "okf-bridge.py", "fileread"]
timestamp: 2026-09-18T15:22:14.406999+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Viewed the OKF Mirror skill documentation in references/okf-mirror.md. It describes an automated nightly mirror (Hermes job) that exports the AgentMemory corpus via HTTP, transforms it with okf-bridge.py into OKF v0.1 markdown, and commits/pushes to a local bare git repo, with the bundle now stored as a plain tracked directory rather than a submodule.

## Facts
- Skill name: agentmemory-hermes-integration, file: references/okf-mirror.md
- OKF Mirror automates AgentMemory → OKF v0.1 markdown bundle via /agentmemory/export JSON and okf-bridge.py
- Bundle at /Volumes/AI/agentmemory/agentmemory-okf is a plain tracked dir (not a git submodule anymore)
- Hermes cron job agentmemory-okf-mirror (9dfd463ca7d0) runs nightly 0 3 * * * with deliver='bluebubbles'
- okf_mirror.sh failure contract: AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED; success: COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES / PARENT_POINTER_BUMPED
- git ≥2.38 local file:// transport requires protocol.file.allow=always
- Secret loaded from ~/.agentmemory/.env AGENTMEMORY_SECRET; export endpoint http://127.0.0.1:3111 with 3 retries

## Concepts
- AgentMemory OKF mirror
- Hermes cron job
- git submodule / file:// transport
- okf-bridge.py

## Files
- `references/okf-mirror.md`

_Importance: 5 · Confidence: 1_
