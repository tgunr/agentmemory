---
type: CommandRun
title: Updated SPEC.md web UI bind address from loopback to all interfaces
description: patch command on /Users/davec/Desktop/DXF/imgtagplus/SPEC.md
resource: agentmemory://observation/obs_muokofb9_74b9c121aba9
tags: ["documentation update", "web UI network binding", "environment variable configuration", "commandrun"]
timestamp: 2026-09-30T20:43:20.323086+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

A patch command edited SPEC.md to document that the local web UI now binds to 0.0.0.0:5000 (all interfaces) instead of 127.0.0.1:5000, with an optional IMGTAGPLUS_LOOPBACK=1 environment variable to restrict it to loopback-only. This is a documentation update describing network binding behavior for the web UI execution mode.

## Facts
- Changed "Local web UI runs on `127.0.0.1:5000`." to "Local web UI runs on `0.0.0.0:5000` (all interfaces; loopback-only with `IMGTAGPLUS_LOOPBACK=1`)."
- Patch succeeded with success=true; lint skipped for .md files.
- Warning issued: SPEC.md was last read with offset/limit pagination (partial view).
- Only file modified: /Users/davec/Desktop/DXF/imgtagplus/SPEC.md

## Concepts
- documentation update
- web UI network binding
- environment variable configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/SPEC.md`

_Importance: 4 · Confidence: 1_
