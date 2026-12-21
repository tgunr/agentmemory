---
type: CommandRun
title: Search for profiles.list method definitions
description: Grep in ~/.hermes/hermes-agent for Python references to profiles.list
resource: agentmemory://observation/obs_mvuh7z9e_e0b844f067ff
tags: ["profiles.list", "TUI gateway", "Python RPC method registration", "canonical projections", "profiles vault contract", "commandrun"]
timestamp: 2026-10-30T04:32:53.565583+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

A grep search located multiple references to the profiles.list RPC/method across the Hermes agent repository and a .kilo worktree. This establishes where the method is registered and how contracts define its parameters and result.

## Facts
- Command used grep -rn with patterns "profiles.list" and 'profiles.list', --include=*.py, excluding tests, limited to first 5 results.
- Results included .kilo/worktrees/foil-mailman/tui_gateway/server.py:276 with "profiles.list".
- Results included .kilo/worktrees/foil-mailman/tui_gateway/methods_profiles.py:22 with @method("profiles.list").
- Results included tui_gateway/server.py:189 listing "profiles.list" among method names.
- Results included tui_gateway/contracts/canonical_projections.py:104 mapping ('profiles.list', CanonicalProfilesParams, CanonicalProfilesResult).
- Results included tui_gateway/contracts/profiles_vault_complete_foreign_subagents.py:184 with method("profiles.list", params=ProfilesListParams, result=ProfilesListResult).
- Command exited 0 with no error.

## Concepts
- profiles.list
- TUI gateway
- Python RPC method registration
- canonical projections
- profiles vault contract

## Files
- `.kilo/worktrees/foil-mailman/tui_gateway/server.py`
- `.kilo/worktrees/foil-mailman/tui_gateway/methods_profiles.py`
- `tui_gateway/server.py`
- `tui_gateway/contracts/canonical_projections.py`
- `tui_gateway/contracts/profiles_vault_complete_foreign_subagents.py`

_Importance: 3 · Confidence: 1_
