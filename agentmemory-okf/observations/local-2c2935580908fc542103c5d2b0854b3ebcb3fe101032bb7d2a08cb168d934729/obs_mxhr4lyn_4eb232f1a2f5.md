---
type: CommandRun
title: Located session adoption, error, and persistence APIs in Hermes agent repo
description: Grep across ~/.hermes/hermes-agent for adopt_session_lineage_from, RuntimeStoreError, and open_persistence
resource: agentmemory://observation/obs_mxhr4lyn_4eb232f1a2f5
tags: ["session lineage adoption", "retire_donor parameter", "RuntimeStoreError typed errors", "open_persistence lazy backend assembly", "profile scope and shared store registry", "Python codebase grep", "commandrun"]
timestamp: 2026-12-10T16:08:36.911096+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal grep in ~/.hermes/hermes-agent mapped how session profile adoption, typed runtime errors, and lazy persistence handles are wired across the TUI gateway, session controls, and persistence assembly. This establishes the existing primitives and error conventions that any new session migration or profile switch logic must reuse rather than reimplement.

## Facts
- adopt_session_lineage_from usage found in tui_gateway/methods_session.py line 1079 (result = dst_db.adopt_session_lineage_from(src_db, target, retire_donor=True)) and gateway/session_controls.py line 159 (adopted = target.adopt_session_lineage_from(source, session_key, retire_donor=True)); line 1045 is a docstring describing it as an existing adoption primitive.
- RuntimeStoreError raised in gateway/session_controls.py at lines 130, 147, 153, 157, 161, 874, 878, 880, 884, and 887, with error codes invalid_params, not_found, admission_conflict, permission_denied, and session_busy; the module notes refusals are RuntimeStoreErrors, never half-applied states.
- open_persistence is defined at persistence_assembly.py line 204 as def open_persistence(scope: ProfileScope, *, eager: bool = False) -> Persistence, documented as a handle on the profile's process-shared store that lazily assembles the backend per profile and raises ValueError for an unknown provider.
- open_persistence uses a _shared registry keyed by scope.hermes_home_key under _cache_lock, increments a handle count, and returns Persistence(scope, read_only=False, bind=lambda: _bind_shared(scope, entry), release=lambda: _release_shared(key, entry)); eager mode calls persistence.ready() and closes the handle on any BaseException.

## Concepts
- session lineage adoption
- retire_donor parameter
- RuntimeStoreError typed errors
- open_persistence lazy backend assembly
- profile scope and shared store registry
- Python codebase grep

## Files
- `tui_gateway/methods_session.py`
- `gateway/session_controls.py`
- `persistence_assembly.py`

_Importance: 5 · Confidence: 1_
