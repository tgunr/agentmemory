---
type: file_edit
title: Add session.profile.move RPC contract
description: tui_gateway/contracts/sessions.py
resource: agentmemory://observation/obs_mvuh8hny_a82fd1899707
tags: ["RPC contract", "session profile move", "compression lineage", "TUI gateway", "file_edit"]
timestamp: 2026-10-30T04:33:17.416864+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

Extended the session RPC contract to support moving a stored session between profiles. The new params/result types document source profile semantics and whether donor rows were retired after the move.

## Facts
- Added SessionProfileMoveParams(ProfileParams) with session_key: str and to_profile: str.
- Added SessionProfileMoveResult(Result) with session_key: str, profile: str, and donor_retired: bool = False.
- Registered method "session.profile.move" using SessionProfileMoveParams and SessionProfileMoveResult.
- Method doc states it moves a stored session, including its whole compression lineage, into another profile's store and archives source rows.
- Existing "session.workspace.move" registration remains unchanged.
- Lint status is ok.

## Concepts
- RPC contract
- session profile move
- compression lineage
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/sessions.py`

_Importance: 5 · Confidence: 1_
