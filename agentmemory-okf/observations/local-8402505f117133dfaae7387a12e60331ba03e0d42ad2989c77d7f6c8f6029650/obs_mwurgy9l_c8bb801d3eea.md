---
type: file_edit
title: Patch agentmemory-hermes-integration skill: add compression metrics + secret display prefs
description: Skill patched via skill_manage
resource: agentmemory://observation/obs_mwurgy9l_c8bb801d3eea
tags: ["agentmemory compression metrics", "secret display preference", "worker process management", "file_edit"]
timestamp: 2026-11-24T13:59:30.681506+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A skill patch appended two operational notes to the agentmemory-hermes-integration skill: real-time compression success/fail should be monitored via stderr log rather than cumulative /health metrics, and secrets should be displayed fully (not redacted) in command examples for this single-user Mac setup.

## Facts
- Skill "agentmemory-hermes-integration" patched successfully (1 operation applied)
- Added note: compression metrics in /health are lifetime cumulative; check /tmp/agentmemory.stderr.log for real-time success/fail ("Observation compressed" vs "Failed to parse compression XML")
- Added note: single-user Mac user does not want secrets redacted with *** placeholders in command examples; expand secrets fully in curl headers and command output
- Existing note retained: never run two node dist/index.mjs workers simultaneously; overlapping workers cause function-registry corruption (all /agentmemory/* → 404); after model swap verify only ONE via pgrep -fl; if two appear, re-run §11.9 safe restart

## Concepts
- agentmemory compression metrics
- secret display preference
- worker process management

## Files
- `skill:agentmemory-hermes-integration`

_Importance: 5 · Confidence: 1_
