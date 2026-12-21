---
type: CommandRun
title: Viewed git HEAD of session profile move authority tests
description: Ran terminal in ~/.hermes/hermes-agent to inspect test_session_profile_move_authority.py and methods_session.py
resource: agentmemory://observation/obs_mxhrbvye_571495406aab
tags: ["session profile move authority", "AuthorityConnection.profile_move", "AuthorityRefusal", "gateway session controls", "persistence assembly", "commandrun"]
timestamp: 2026-12-10T16:14:16.454923+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect the git HEAD versions of the session profile move authority tests and the corresponding handler in methods_session.py. The output reveals that session.profile.move lives on the gateway session authority, moves the session row to the target profile, retires the donor, and refuses moves to the default profile. This matters for understanding session ownership transfer semantics in the Hermes gateway.

## Facts
- Command displayed HEAD version of tests/gateway/test_session_profile_move_authority.py
- Command displayed HEAD version of tui_gateway/methods_session.py profile_move function
- Tests exercise AuthorityConnection.profile_move directly without sockets
- Successful move returns {"session_key": "sid1", "profile": "bee", "donor_retired": True}
- Source session row is archived with end_reason="adopted_by_profile" and archived=True
- Moving to "default" profile raises AuthorityRefusal with reason "invalid_params"
- Tests use tmp_path, monkeypatch, AuthorityConnection, open_persistence, profile_scope, and NewSession

## Concepts
- session profile move authority
- AuthorityConnection.profile_move
- AuthorityRefusal
- gateway session controls
- persistence assembly

## Files
- `tests/gateway/test_session_profile_move_authority.py`
- `tui_gateway/methods_session.py`
- `gateway/session_controls.py`
- `persistence_assembly.py`

_Importance: 4 · Confidence: 1_
