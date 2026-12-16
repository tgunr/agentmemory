---
type: file_write
title: Create SUPERSEDED.txt warning file
description: Documenting stale staging copies and canonical files
resource: agentmemory://observation/obs_mxooh38s_d935395495cb
tags: ["idempotent patching", "live tree deployment", "stale staging copies", "file_write"]
timestamp: 2026-12-15T12:28:43.564443+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

A warning file was created to prevent accidental deployment of stale staging copies. It identifies the canonical files in the workspace and provides instructions for maintaining the live tree via idempotent patching.

## Facts
- Directories prefixed with _superseded-* are stale and must not be deployed.
- Newer versions were deployed by siblings t_e30ffb16/t_a8e6443f by patching the live tree.
- Canonical deliverables in workspace root: actions-popup.js, apply_actions_popup.py, test-actions-popup.js, and INTEGRATION.md.
- apply_actions_popup.py is an idempotent live-tree patcher.

## Concepts
- idempotent patching
- live tree deployment
- stale staging copies

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/SUPERSEDED.txt`
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/actions-popup.js`
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/apply_actions_popup.py`
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/test-actions-popup.js`
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/INTEGRATION.md`

_Importance: 5 · Confidence: 1_
