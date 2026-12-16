---
type: Search
title: Search for Git destructive commands in update_cmd.py
description: Scanning for reset, checkout, and merge patterns to identify update logic
resource: agentmemory://observation/obs_mt5hyl4x_83a767388ffe
tags: ["git workflow", "fast-forward merge", "auto-stashing", "detached HEAD", "git checkout", "search"]
timestamp: 2026-08-23T07:39:55.901942+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

The search identifies how the update command handles branch switching and synchronization. It specifically looks for ways the tool manages local changes via stashing and how it handles branch divergence to prevent accidental data loss from hard resets.

## Facts
- Searching for patterns related to git reset --hard, checkout, and merge within update_cmd.py
- Found implementation of auto-stashing before checkout (line 6100)
- Found ff-only merge implementation to mimic pull (line 6356)
- Found logic to prevent silent data loss during divergence by avoiding reset --hard in favor of merge (lines 6362-6367)

## Concepts
- git workflow
- fast-forward merge
- auto-stashing
- detached HEAD
- git checkout

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 5 · Confidence: 1_
