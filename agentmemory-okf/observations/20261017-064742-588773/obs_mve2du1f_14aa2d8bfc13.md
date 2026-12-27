---
type: Error
title: Memory tool call failed: missing action parameter
description: Attempted to store syncoid.conf and dpool/podman notes
resource: agentmemory://observation/obs_mve2du1f_14aa2d8bfc13
tags: ["syncoid configuration", "dpool podman error storm", "memory tool usage", "error"]
timestamp: 2026-10-18T16:53:13.679043+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

A memory tool call was attempted to record operational notes about syncoid configuration cleanup and a dpool/podman error storm, but it failed because no action parameter was supplied. The intended notes cover removing stale config blocks and adding an exclusion rule for container layers.

## Facts
- Tool 'memory' called with content and target but no 'action' or 'operations' parameter
- Error: Missing required parameter: provide 'action' (add/replace/remove) or 'operations' (batch list)
- Intended content: stale syncoid.conf blocks [alpha/windows] and [beta/data] reference non-existent datasets; remove blocks and regenerate cron
- Intended content: dpool/podman error storm from option_recursive=true pulling short-lived container layers; add option_exclude_datasets = "dpool/podmod/.*" to [dpool] entry

## Concepts
- syncoid configuration
- dpool podman error storm
- memory tool usage

_Importance: 3 · Confidence: 1_
