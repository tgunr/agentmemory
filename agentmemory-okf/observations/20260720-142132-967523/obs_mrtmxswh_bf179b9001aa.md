---
type: file_edit
title: Patched hermes-service-debugging SKILL.md with tab-empty bug fix
description: skill_manage patch added troubleshooting item 41 to SKILL.md
resource: agentmemory://observation/obs_mrtmxswh_bf179b9001aa
tags: ["null response poisoning state", "loaded flag preventing retry", "viewer tab empty bug", "kv.list transient hiccup", "SKILL.md patch", "file_edit"]
timestamp: 2026-07-20T19:46:20.940606+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 6
confidence: 1
---
# Summary

Patched the hermes-service-debugging skill's SKILL.md to document a viewer tab bug where a null API response poisons state with an empty array and sets loaded=true, preventing retries. The fix ensures null/non-array responses keep prior items and set loaded=false so the tab can recover on next switch or poll. Also recommends retrying kv.list and falling back to base session on failed summary lookups.

## Facts
- Patched SKILL.md in skill 'hermes-service-debugging' with 1 replacement
- Added item 41: "Dashboard shows N but a tab is empty" — loadSessions() trusts null fetch as empty, writing [] + loaded=true
- api() returns null on any non-200/timeout, so failed GET /agentmemory/<X> poisons state; if (!state.X.loaded) prevents retry
- Dashboard self-heals via try/catch + WS refresh; tab does not, causing blank tab despite correct dashboard stat
- Root cause: api::sessions fans out N parallel kv.get(KV.summaries) lookups; kv.list returns [] without throwing on transient hiccup
- Fix: null/non-array response must not poison state — keep prior items, set loaded=false, only loaded=true on real array
- Harden endpoint: retry kv.list a couple times; failed summary lookup falls back to base session
- Full repro in references/viewer-tab-empty-but-dashboard-populated.md
- HTML ships from src/ live; API ships from dist/ needs rebuild

## Concepts
- null response poisoning state
- loaded flag preventing retry
- viewer tab empty bug
- kv.list transient hiccup
- SKILL.md patch

## Files
- `SKILL.md`
- `references/viewer-tab-empty-but-dashboard-populated.md`

_Importance: 6 · Confidence: 1_
