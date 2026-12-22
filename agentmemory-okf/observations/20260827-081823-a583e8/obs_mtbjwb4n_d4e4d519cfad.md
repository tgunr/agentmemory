---
type: Search
title: Warning/deprecation patterns found across 10 hermes_cli Python files
description: Searched *.py for warn|⚠|DeprecationWarning|DEPRECATION; 40 matches returned
resource: agentmemory://observation/obs_mtbjwb4n_d4e4d519cfad
tags: ["warning system", "deprecation notices", "logging.warning", "警告系统", "search"]
timestamp: 2026-08-27T13:20:45.907221+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A file content search scanned hermes_cli Python files for warning and deprecation-related terms, returning 40 matches across 9 files. The results reveal a distributed warning system: UI warning hints in inventory.py, a warning message parameter in models.py, various logging.warning/log.warning calls in oneshot.py and container_boot.py, migration warnings with ⚠ emoji in codex_runtime_switch.py and mcp_picker.py, a dedicated validation warnings function in toolset_validation.py, security advisory warnings in security_advisories.py, and goal-drop write warnings in goals.py.

## Facts
- Search path: hermes_cli, glob: *.py, pattern: warn|⚠|DeprecationWarning|DEPRECATION, limit: 40, output_mode: content
- Total match count: 40
- Files with matches: inventory.py, models.py, oneshot.py, container_boot.py, codex_runtime_switch.py, mcp_picker.py, toolset_validation.py, security_advisories.py, goals.py
- Match types include: warning hints for picker UI (inventory.py), warning message parameter in models.py (line 6337), logging.warning calls (oneshot.py line 73), log.warning calls (container_boot.py lines 187, 407, 564), ⚠ MCP migration warnings (codex_runtime_switch.py lines 258, 260), manifest-version warnings with ⚠ (mcp_picker.py lines 253, 261), validation warnings function (toolset_validation.py lines 22-74), security warning advisories (security_advisories.py lines 49-62), _warn_dropped_write function and logger.warning calls (goals.py lines 814-847)

## Concepts
- warning system
- deprecation notices
- logging.warning
- 警告系统

## Files
- `hermes_cli/inventory.py`
- `hermes_cli/models.py`
- `hermes_cli/oneshot.py`
- `hermes_cli/container_boot.py`
- `hermes_cli/codex_runtime_switch.py`
- `hermes_cli/mcp_picker.py`
- `hermes_cli/toolset_validation.py`
- `hermes_cli/security_advisories.py`
- `hermes_cli/goals.py`

_Importance: 5 · Confidence: 1_
