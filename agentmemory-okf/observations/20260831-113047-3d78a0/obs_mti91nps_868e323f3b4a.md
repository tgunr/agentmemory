---
type: file_edit
title: API key testing skill: add key-verification warning
description: Patched SKILL.md in skill 'api-key-testing' with a guardrail against false revoked/key-scoped verdicts
resource: agentmemory://observation/obs_mti91nps_868e323f3b4a
tags: ["API key authentication", "403 Forbidden diagnosis", "shell variable persistence", "terminal tool state", "endpoint discovery", "error shape triage", "file_edit"]
timestamp: 2026-09-01T05:51:22.957093+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 6
confidence: 1
---
# Summary

The api-key-testing skill was patched to correct a dangerous diagnostic shortcut. The update forces agents to confirm the key actually reached the server before concluding it is scoped or revoked, since an empty shell variable mimics a bad key and once cost a full re-diagnosis.

## Facts
- skill_manage action=patch on skill 'api-key-testing' performed 1 replacement in SKILL.md
- Added a warning that a 'scope-limited' or 'revoked' API key verdict is WRONG until the key is proven to have reached the server
- Shell vars do not persist across terminal calls and env vars can be stripped between invocations; an empty $KEY produces a 403 identical to a bad key
- This false verdict was recorded once and cost a full re-diagnosis
- Recommended check: printf '%s' "$KEY" | wc -c should be greater than 3, or inline the key before concluding anything about the key itself
- Updated the 403 error-shape table so partial-scope (some actions 200, others 403) and total-403 (every action incl. trivial) both require re-verifying the key is in the request before judging scope or revocation

## Concepts
- API key authentication
- 403 Forbidden diagnosis
- shell variable persistence
- terminal tool state
- endpoint discovery
- error shape triage

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
