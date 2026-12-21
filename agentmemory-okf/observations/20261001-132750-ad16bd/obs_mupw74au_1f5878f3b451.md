---
type: Search
title: PROFILE_ROLES definition and usage in profiles.py
description: Searched Hermes CLI codebase for profile role constants and roster references
resource: agentmemory://observation/obs_mupw74au_1f5878f3b451
tags: ["PROFILE_ROLES", "role validation", "profile management", "SETUP_ROLE", "search"]
timestamp: 2026-10-01T18:53:34.463306+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Searched the Hermes CLI profiles module to understand how PROFILE_ROLES is defined and consumed. The constant currently contains only SETUP_ROLE and is used to validate/normalize role fields when loading profile data. No role-based routing or roster logic was found in kanban_decompose.py.

## Facts
- PROFILE_ROLES = frozenset({SETUP_ROLE}) defined at hermes_cli/profiles.py line 97
- Role validated against PROFILE_ROLES at line 875: "role": data.get("role") if data.get("role") in PROFILE_ROLES else None
- Role membership check at line 910: if role is not None and role not in PROFILE_ROLES
- No "role" references found in hermes_cli/kanban_decompose.py
- Working directory: /Users/davec/.hermes/hermes-agent

## Concepts
- PROFILE_ROLES
- role validation
- profile management
- SETUP_ROLE

## Files
- `hermes_cli/profiles.py`
- `hermes_cli/kanban_decompose.py`

_Importance: 4 · Confidence: 1_
