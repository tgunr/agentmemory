---
type: CommandRun
title: Listed agentmemory repo directories on two volumes
description: Compared /Volumes/AI/agentmemory (active dev repo) with /Volumes/davec/agentmemory (stale linux checkout)
resource: agentmemory://observation/obs_mrtm3flx_13a055158caa
tags: ["agentmemory repository", "directory listing comparison", "commandrun"]
timestamp: 2026-07-20T19:22:44.034302+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Listed contents of two agentmemory repository directories to compare the active macOS development repo against a stale Linux checkout. The active repo at /Volumes/AI/agentmemory shows recent activity (Jul 20) with installed node_modules and data directories, while the checkout at /Volumes/davec/agentmemory is an older copy from Jul 2.

## Facts
- Command ran: ls -la on both /Volumes/AI/agentmemory and /Volumes/davec/agentmemory
- /Volumes/AI/agentmemory is active, owned by davec:wheel, last modified Jul 20, contains .git, node_modules, package.json, AGENTS.md, CHANGELOG.md, dist, data, data.migrated, data.old, deploy, docs, eval, examples, integrations, benchmark, assets
- /Volumes/davec/agentmemory is a stale checkout dated Jul 2 13:49, owned by davec:staff, containing similar structure but without node_modules visible in output
- Both repos contain agentmemory project files including DESIGN.md, GOVERNANCE.md, docker-compose.yml, iii-config.yaml, agentmemory.code-workspace

## Concepts
- agentmemory repository
- directory listing comparison

## Files
- `/Volumes/AI/agentmemory`
- `/Volumes/davec/agentmemory`

_Importance: 3 · Confidence: 1_
