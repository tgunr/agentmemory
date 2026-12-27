---
type: Search
title: Found check_fn gating references in toolsets.py
description: Searched toolsets.py for dependency-check patterns matching check_fn, system dependency, not met, or requires
resource: agentmemory://observation/obs_mtbjwouc_646ac7267c9f
tags: ["check_fn", "conditional toolset gating", "search"]
timestamp: 2026-08-27T13:21:03.681023+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A file content search in toolsets.py located all references to check_fn-based gating of optional toolsets. The matches show three distinct features controlled by dependency checks: Home Assistant (HASS_TOKEN), kanban (profile enablement), and macOS computer use (cua-driver installation), with Home Assistant appearing twice.

## Facts
- Search matched 4 occurrences across lines 73, 77, 86, and 465 in ./toolsets.py
- Line 73: Home Assistant smart home control gated on HASS_TOKEN via check_fn
- Line 77: Kanban toolset profile gated via check_fn
- Line 86: Computer use (macOS) gated on cua-driver being installed via check_fn
- Line 465: Home Assistant smart home control gated on HASS_TOKEN via check_fn

## Concepts
- check_fn
- conditional toolset gating

## Files
- `./toolsets.py`

_Importance: 5 · Confidence: 1_
