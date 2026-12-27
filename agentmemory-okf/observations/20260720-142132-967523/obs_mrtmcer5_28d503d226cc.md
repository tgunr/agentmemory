---
type: CommandRun
title: Investigated empty sessions/112 bug in agentmemory viewer
description: Reviewed viewer git history and CHANGELOG, then probed observations API
resource: agentmemory://observation/obs_mrtmcer5_28d503d226cc
tags: ["agentmemory", "sessions tab empty bug", "viewer index.html", "git history investigation", "CHANGELOG search", "observations API", "port configuration", "import-jsonl legacy session id", "commandrun"]
timestamp: 2026-07-20T19:29:42.829834+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

Investigated the empty/missing sessions and issue 112 complaint by checking viewer history, changelog entries, and the live observations endpoint. The changelog contains related viewer and data-integrity fixes but no explicit confirmation for sessions/empty/112. The API probe result was truncated, so whether that session lacks observations remains unverified.

## Facts
- Ran in /Volumes/AI/agentmemory to investigate empty/missing sessions and issue 112.
- Recent git log for src/viewer/index.html includes d861079 merge upstream/main, acc3e79 authenticated proxying viewer API, d692329 API port resolution and vector index warning, 436c86c graph tab blank pagination fix, f40631e non-loopback viewer bind, d4c4061 Memories tab newest-first sort, fd197df v0.9.22, f027c20 multi stability pass, c14bdc5 tab-bar height fix, and 8e31327 Update index.html.
- CHANGELOG notes multi-instance port collisions: --port only moved REST and viewer, while streams 3112 and engine 49134 stayed hardcoded; loadConfig now derives streams as REST+1 and engine as REST+46023, with --instance N selecting a 100-port block and env overrides winning.
- CHANGELOG notes import-jsonl aborted batches when a legacy session row lacked id; it now re-keys on parsed.sessionId and backfills existing.id.
- CHANGELOG notes agentmemory status showed Memories/Observations = 0 because /agentmemory/export timed out over 5s under concurrent kv.list; it now uses /memories?count=true plus sums sessions[].observationCount.
- CHANGELOG notes defensive null guards treat missing Memory.sessionIds as an empty array.
- CHANGELOG notes viewer Memories tab now sorts by createdAt desc with updatedAt fallback in loadMemories, matching Sessions/Metrics localeCompare patterns.
- CHANGELOG notes Codex Stop hook was missing and now closes sessions.
- CHANGELOG documents port mapping 3111 REST, 3112 streams, 3113 viewer, 49134 engine WS plus overrides and stale-process cleanup.
- Issued authenticated curl to http://localhost:3111/agentmemory/observations?sessionId=20260720_142132_967523; the visible output is truncated before showing any HTTP status or response.

## Concepts
- agentmemory
- sessions tab empty bug
- viewer index.html
- git history investigation
- CHANGELOG search
- observations API
- port configuration
- import-jsonl legacy session id
- Memory.sessionIds null guard
- viewer list sorting

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`
- `/Volumes/AI/agentmemory/CHANGELOG.md`

_Importance: 4 · Confidence: 1_
