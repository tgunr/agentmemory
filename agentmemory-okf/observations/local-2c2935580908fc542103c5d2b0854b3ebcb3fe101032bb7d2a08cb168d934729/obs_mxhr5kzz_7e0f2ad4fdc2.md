---
type: CommandRun
title: Compare gateway/session_controls.py across git refs
description: Terminal command inspecting imports and move_session_rows in HEAD, MERGE_HEAD, and worktree
resource: agentmemory://observation/obs_mxhr5kzz_7e0f2ad4fdc2
tags: ["git branch comparison", "session_controls.py", "move_session_rows", "lineage adoption", "AuthorityRefusal", "commandrun"]
timestamp: 2026-12-10T16:09:22.319776+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command compared gateway/session_controls.py across HEAD, MERGE_HEAD, and the working tree to identify import and move_session_rows differences between branches. HEAD uses session_persistence and session_llm_oneshot with AuthorityRefusal-based adoption, while MERGE_HEAD swaps to hermes_state_runtime and Principal in the contract import. The output was truncated before the full MERGE_HEAD function body could be reviewed.

## Facts
- Tool: terminal, command ran in ~/.hermes/hermes-agent, duration 1838 ms, status ok, no error
- Command iterated over git refs HEAD, MERGE_HEAD, and :0 (worktree) showing first 30 import lines and move_session_rows through display_projection of gateway/session_controls.py
- HEAD imports: gateway.session_contract (CANONICAL_GATEWAY_PROTOCOL, SessionActor, SessionRef, Submission), gateway.session_llm_oneshot (DeferredReply), gateway.session_persistence (authority_persistence), persistence.core.errors (STORE_FAILURES, AuthorityRefusal, PersistenceError)
- MERGE_HEAD imports: gateway.session_contract (CANONICAL_GATEWAY_PROTOCOL, Principal, SessionRef, Submission), hermes_state_runtime (RuntimeStoreError); lacks the session_persistence import seen in HEAD
- HEAD move_session_rows adopts session lineage via adopt_session_lineage with open_persistence/profile_scope, retires donor rows, raises AuthorityRefusal on not_found/admission_conflict/storage_unavailable
- Output was truncated after the MERGE_HEAD move_session_rows signature, so the full function body was not reviewed

## Concepts
- git branch comparison
- session_controls.py
- move_session_rows
- lineage adoption
- AuthorityRefusal

## Files
- `gateway/session_controls.py`

_Importance: 5 · Confidence: 1_
