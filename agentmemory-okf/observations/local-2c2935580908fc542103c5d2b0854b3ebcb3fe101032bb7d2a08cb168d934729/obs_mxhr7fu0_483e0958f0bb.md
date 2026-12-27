---
type: CommandRun
title: Explored persistence layer architecture in hermes-agent
description: Terminal command listing persistence classes and module structure
resource: agentmemory://observation/obs_mxhr7fu0_483e0958f0bb
tags: ["Persistence layer", "Protocol pattern", "ProfileScope", "persistence core module", "commandrun"]
timestamp: 2026-12-10T16:10:48.936280+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command explored the persistence layer of the hermes-agent project, revealing protocol-based store abstractions (PersistenceStore, PersistenceBackend), a Persistence wrapper class, and the full persistence/core module structure. No runtime state directories were found. This establishes the persistence architecture pattern used by the agent.

## Facts
- No hermes_state_runtime* directories exist in ~/.hermes/hermes-agent
- PersistenceStore protocol defined in persistence/core/backend.py:43 with serves_same_store method
- PersistenceBackend protocol defined in persistence/core/backend.py:81 with open, open_store_admin, open_profile_repair, reopen, close methods
- PersistenceCapabilities class in persistence/core/capabilities.py:14
- PersistenceError exception hierarchy in persistence/core/errors.py with session_id-based constructors
- Persistence wrapper class in persistence_assembly.py:54 with __getattr__, _bound_store, serves_same_store, close, and context manager support
- persistence/core/ contains: __init__.py, admin.py, aio.py, artifacts.py, backend.py, canonical.py, capabilities.py, context.py, conventions.py, errors.py, fences.py, health.py, identity.py, keys.py

## Concepts
- Persistence layer
- Protocol pattern
- ProfileScope
- persistence core module

## Files
- `persistence/core/backend.py`
- `persistence/core/capabilities.py`
- `persistence/core/errors.py`
- `persistence_assembly.py`
- `persistence/core/`

_Importance: 5 · Confidence: 1_
