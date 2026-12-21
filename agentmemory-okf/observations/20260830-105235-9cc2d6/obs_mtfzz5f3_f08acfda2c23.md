---
type: Search
title: get_hermes_home resolution order in hermes_constants.py
description: Grep of Hermes agent home-directory resolver docstring
resource: agentmemory://observation/obs_mtfzz5f3_f08acfda2c23
tags: ["Hermes home directory resolution / HERMES_HOME 环境变量解析", "configuration precedence chain", "single source of truth", "subprocess environment propagation", "profile isolation / cross-profile data corruption", "search"]
timestamp: 2026-08-30T16:01:57.032235+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Inspected the canonical get_hermes_home() implementation to confirm how the Hermes home directory is resolved: override → HERMES_HOME env var → platform default. The docstring documents a deliberate non-failing fallback with a one-shot warning in errors.log, because raising would break many module-level importers, and notes that subprocess spawners must propagate HERMES_HOME themselves.

## Facts
- get_hermes_home() is defined at line 114 of hermes_constants.py in the ~/.hermes/hermes-agent repo, returning a Path.
- Resolution order: context-local override (get_hermes_home_override / set_hermes_home_override) → HERMES_HOME env var → platform-native default.
- It is the single source of truth; all other copies should import from it.
- If HERMES_HOME is unset but an active_profile file indicates a non-default profile, it logs a loud one-shot warning to errors.log (to make cross-profile data corruption diagnosable) but still returns the platform-native default.
- Raising an error there would brick 30+ module-level callers that import the function at load time.
- Subprocess spawners are expected to propagate HERMES_HOME explicitly — see the systemd template in hermes_cli/gateway.py and the kanban dispatcher in hermes_cli/kanban_db.py.
- Referenced tracking issue: https://github.com/NousResearch/hermes-agent/issues/18594.
- Implementation starts with override = get_hermes_home_override(); if override: return Path(override).

## Concepts
- Hermes home directory resolution / HERMES_HOME 环境变量解析
- configuration precedence chain
- single source of truth
- subprocess environment propagation
- profile isolation / cross-profile data corruption

## Files
- `~/.hermes/hermes-agent/hermes_constants.py`
- `~/.hermes/hermes-agent/hermes_cli/gateway.py`
- `~/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 4 · Confidence: 1_
