---
type: CommandRun
title: Git comparison of adopt_session_lineage_from across HEAD/MERGE_HEAD/staged
description: Terminal command run in ~/.hermes/hermes-agent, duration 3239 ms, status ok
resource: agentmemory://observation/obs_mxhr5yus_b2ec9a5a4bb2
tags: ["session lineage adoption", "SessionDB.adopt_session_lineage_from", "git merge comparison", "commandrun"]
timestamp: 2026-12-10T16:09:40.276422+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command compared session adoption logic across git refs HEAD, MERGE_HEAD, and staged (:0) to understand differences in the session move method. MERGE_HEAD introduces SessionDB.adopt_session_lineage_from as an instance method used by tui_gateway/methods_session.py, replacing HEAD's standalone lineage_adoption.adopt_session_lineage function. The output was truncated, but the key divergence between refs was captured.

## Facts
- MERGE_HEAD contains adopt_session_lineage_from in gateway/session_controls.py:139, hermes_state_portability.py:401, and four test files (test_import_deleted_session, test_session_import_keep_flags, test_stranded_session_adoption)
- HEAD has zero references to adopt_session_lineage_from
- hermes_state_runtime.py does not exist
- HEAD move method uses lineage_adoption.adopt_session_lineage() module function and src_db.sessions.get()/dst_db.sessions.get()
- MERGE_HEAD move method uses dst_db.adopt_session_lineage_from() instance method and src_db.get_session()/dst_db.get_session()

## Concepts
- session lineage adoption
- SessionDB.adopt_session_lineage_from
- git merge comparison

## Files
- `gateway/session_controls.py`
- `hermes_state_portability.py`
- `tui_gateway/methods_session.py`

_Importance: 5 · Confidence: 1_
