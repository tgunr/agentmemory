---
type: Search
title: Search for "fallback" references in hermes_cli config schema and codebase
description: Investigating fallback configuration section and related fallback logic across hermes_cli
resource: agentmemory://observation/obs_mxudh15g_e20c760edabb
tags: ["config schema fallback section", "fallback credential resolution", "min_switch_reset_seconds", "search"]
timestamp: 2026-12-19T12:07:22.132309+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

A grep search across hermes_cli for "fallback" revealed a dedicated FallbackSection in config_schema.py (line 351) with min_switch_reset_seconds configuration, plus widespread fallback logic in auth, session, and anon modules. The search output was truncated, indicating many additional matches exist.

## Facts
- hermes_cli/config_schema.py defines FallbackSection class at line 351 with SECTION_PATH = ("fallback",)
- FallbackSection includes hint about fallback.min_switch_reset_seconds accepting non-negative numbers (0 disables)
- config_schema.py has _fallback_for() function (line 173) and invalid_value handling using _USE_DEFAULT sentinel
- active_sessions.py resolves max_concurrent_sessions with gateway.* fallback
- auth_codex.py contains multiple fallback credential resolution paths including pool fallback and grant resolution
- Output was truncated due to many matches across hermes_cli/*.py

## Concepts
- config schema fallback section
- fallback credential resolution
- min_switch_reset_seconds

## Files
- `hermes_cli/config_schema.py`
- `hermes_cli/active_sessions.py`
- `hermes_cli/auth_codex.py`

_Importance: 4 · Confidence: 1_
