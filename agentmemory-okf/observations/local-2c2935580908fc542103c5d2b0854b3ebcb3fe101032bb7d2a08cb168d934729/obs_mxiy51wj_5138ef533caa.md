---
type: CommandRun
title: Searched test file for RPC and tree helper symbols
description: Ran grep in ~/.hermes/hermes-agent/tests/tui_gateway/test_projects_rpc.py
resource: agentmemory://observation/obs_mxiy51wj_5138ef533caa
tags: ["pytest parametrize", "RPC testing", "project tree", "roll up descendants", "commandrun"]
timestamp: 2026-12-11T12:12:41.059336+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

The agent searched a test file to locate RPC helper functions and tree-shape parametrization markers. It found _TREE_SHAPES at line 967, used as decorators at lines 1007 and 1017, plus _rpc at line 1080 and _roll_up_descendants imported and called at lines 1104-1112. This clarifies how project tree RPC tests are structured and parameterized.

## Facts
- Command: grep -n "def _rpc|_TREE_SHAPES|_roll_up_descendants" tests/tui_gateway/test_projects_rpc.py | head
- _TREE_SHAPES defined at line 967 as pytest.mark.parametrize
- _TREE_SHAPES used as decorator at lines 1007 and 1017
- def _rpc(method, params) defined at line 1080
- _roll_up_descendants imported from tui_gateway.project_tree at line 1104
- _roll_up_descendants(nodes) called at line 1112
- Exit code 0, no error, status ok

## Concepts
- pytest parametrize
- RPC testing
- project tree
- roll up descendants

## Files
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 3 · Confidence: 1_
