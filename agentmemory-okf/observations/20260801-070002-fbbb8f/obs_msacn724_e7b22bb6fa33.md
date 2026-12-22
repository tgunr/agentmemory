---
type: CommandRun
title: grep locates build_tree and active references in project_tree.py
description: Searched project_tree.py for build_tree, active_id, and active patterns
resource: agentmemory://observation/obs_msacn724_e7b22bb6fa33
tags: ["build_tree function", "active project filtering", "last_active timestamp sorting", "commandrun"]
timestamp: 2026-08-01T12:30:14.904361+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

A grep command searched /Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py for build_tree, active_id, and active references. The search located the build_tree function definition at line 537, along with multiple usages of last_active for sorting and filtering active (non-archived) projects in the tree construction logic.

## Facts
- Line 537: def build_tree( function definition
- Line 569: active_projects filters out archived projects
- Line 592: _last_active helper computes last active timestamp from project sessions
- Line 515: last_active: float type annotation
- Line 531: "lastActive": last_active dictionary key
- Line 334: session last_active fallback to started_at
- Lines 613, 694, 720, 762: last_active used in project tree construction

## Concepts
- build_tree function
- active project filtering
- last_active timestamp sorting

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
