---
type: CommandRun
title: Grok-to-OKF script references projects data
description: Inspected grok_to_okf.py for project handling in a terminal grep
resource: agentmemory://observation/obs_mthi8j7i_6d611e8dbe60
tags: ["Grok conversation export parsing", "OKF conversion script", "workspace_id project mapping", "commandrun"]
timestamp: 2026-08-31T17:20:54.075414+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 1
confidence: 1
---
# Summary

A grep of the Grok-to-OKF conversion script showed where project data is loaded and summarized. The script expects projects as part of the prod-grok-backend JSON structure and derives workspace IDs to names. This is relevant for understanding how project metadata is handled during conversion.

## Facts
- Line 9 defines a prod-grok-backend.json payload with conversations, projects, tasks, and media_posts.
- Line 196 builds project_names by mapping each project's workspace_id to its name, or an empty string if missing.
- Line 197 prints counts for conversations, projects, and media_posts.

## Concepts
- Grok conversation export parsing
- OKF conversion script
- workspace_id project mapping

## Files
- `~/.hermes/scripts/grok_to_okf.py`

_Importance: 1 · Confidence: 1_
