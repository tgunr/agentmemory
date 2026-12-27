---
type: CommandRun
title: Hermes curator unmanaged skills and stale gateway warning
description: Ran hermes curator usage/list-unmanaged; surfaced 63 unmanaged skills and a gateway restart warning
resource: agentmemory://observation/obs_mu73mgse_2997a600ff44
tags: ["Hermes agent CLI", "curator unmanaged skills", "gateway restart", "mixed sys.modules", "update cache consistency", "commandrun"]
timestamp: 2026-09-18T15:13:50.458657+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A diagnostic check of Hermes curator commands exposed a stale gateway warning and a long list of unmanaged skills, with only the first 30 of 63 shown. The stale gateway issue matters because running gateways may be loading pre-update Python modules, causing mixed sys.modules and potentially inconsistent behavior.

## Facts
- Command exited 0; the grep for "autonomous" in hermes curator usage produced no matching lines.
- hermes curator list-unmanaged reported 63 unmanaged skills, but output was truncated to the first 30.
- Warning: a previous hermes update pulled new code but did not restart running gateways; gateways may still serve pre-update modules with mixed sys.modules; run hermes update or hermes gateway restart.
- Active recent skills include agentmemory-hermes-integration (258, 2h ago), kilo-agentmemory-integration (49, 6h ago), classify (32, 3h ago), hermes-profile-sync (13, 17m ago), hermes-conversation-export (16, 2h ago), agentmemory-reorg-recovery (4, 2h ago).
- Other listed skills include imagine (34, 71d ago), hermes-config-layering (25, 19d ago), hermes-session-hygiene (19, 3d ago), git-auto-commit-watcher (20, 58d ago), github-workflows (17, 56d ago), bluebubbles-loop-diagnosis (9, 36d ago), email-unsubscribe (7, 15d ago), kanban (6, 31d ago), basic-memory-obsidian-backfill (1, 18d ago), diy (2, 6d ago), docmost-password-reset (2, 36d ago), hermes-browser-use-key (3, 17d ago).
- Skills with zero activity and no activity marker: apply, apply-show, faa-tfr-lookup, free-model-benchmark, gcode-resume, github-issue-to-pr, kanban-orchestrator, kanban-worker.

## Concepts
- Hermes agent CLI
- curator unmanaged skills
- gateway restart
- mixed sys.modules
- update cache consistency

_Importance: 5 · Confidence: 1_
