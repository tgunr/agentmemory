---
type: CommandRun
title: Committed Sessions-tab blanking fix in agentmemory viewer
description: Git commit 423350b on main; 2 files changed, 30 insertions(+), 2 deletions(-)
resource: agentmemory://observation/obs_mrtnvazk_6eb9670b4732
tags: ["sessions API retry logic", "viewer dashboard tab loading state", "WebSocket refresh", "launchd service restart", "git commit workflow", "commandrun"]
timestamp: 2026-07-20T20:12:24.028818+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 6
confidence: 1
---
# Summary

A single transient failure in the sessions API was permanently blanking the Sessions tab while the dashboard kept showing counts. The fix makes loadSessions() retain prior data and retry on failure, and makes api::sessions resilient to empty kv.list() results and individual summary lookup failures. The change was committed, verified with 20/20 live fetches, a rebuild, and a launchd service restart.

## Facts
- Repository root: /Volumes/AI/agentmemory; committed to branch main as commit 423350b
- Commit message: "fix(viewer): stop a single failed sessions fetch from permanently blanking the Sessions tab"
- Root cause: dashboard stat and Sessions tab both call GET /agentmemory/sessions, but loadDashboard() was wrapped in try/catch while loadSessions() was not; a transient null from apiGet('sessions') was written into state.sessions.items = [] with loaded = true, rendering "No sessions" permanently
- Sessions tab only re-fetched on a 10s poll, so it could stay blank indefinitely, while the dashboard self-healed via constant WebSocket refreshes
- src/viewer/index.html: loadSessions() no longer trusts a null/non-array result as empty; on failure it keeps prior items and flips loaded=false so loadTab() retries instead of permanently blanking the list
- src/triggers/api.ts: api::sessions now retries kv.list() 3x on an empty (without-throwing) result, and a single failed summary lookup no longer drops a session from the returned list
- Verification: 20/20 live fetches succeed; full test suite baseline vs. patched identical with 14 pre-existing failures unrelated to this change; dist bundle rebuilt and launchd service restarted
- Working tree clean after commit (git status --short returned no entries)

## Concepts
- sessions API retry logic
- viewer dashboard tab loading state
- WebSocket refresh
- launchd service restart
- git commit workflow

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 6 · Confidence: 1_
