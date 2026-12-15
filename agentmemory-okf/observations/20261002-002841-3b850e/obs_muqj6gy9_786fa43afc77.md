---
type: CommandRun
title: Execute probe_c5_deep.py reproduction script
description: Investigation into tag clobbering and concurrency
resource: agentmemory://observation/obs_muqj6gy9_786fa43afc77
tags: ["race conditions", "concurrency control", "file locking", "sidecar file clobbering", "XMP tags", "commandrun"]
timestamp: 2026-10-02T05:36:55.374237+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 6
confidence: 1
---
# Summary

The probe script investigated potential causes for tag data loss, specifically looking at sidecar clobbering and concurrency issues. Results suggest that the sidecar is not being clobbered by the main application path and that the image locking mechanism correctly serializes concurrent writes.

## Facts
- Reproduction A (minimal clobber) verdict: held (issue not reproduced in isolation).
- Reproduction B (real app path) confirms app.run only writes XMP and scan feedback, not derived_tags sidecar.
- Reproduction C (concurrency) shows 24/24 concurrent tags survived; _get_image_lock successfully serializes writers.
- Locks are correctly mapped: distinct paths get distinct locks, same paths get same locks.

## Concepts
- race conditions
- concurrency control
- file locking
- sidecar file clobbering
- XMP tags

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c5_deep.py`

_Importance: 6 · Confidence: 1_
