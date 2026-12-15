---
type: Error
title: YAML syntax error in projects.yaml patch
description: Failed to add Multiboard project to hermes profiles
resource: agentmemory://observation/obs_mv2oz478_f6c10b3a063d
tags: ["YAML syntax error", "configuration management", "multi-line strings", "error"]
timestamp: 2026-10-10T17:52:24.064430+00:00
source: agentmemory
session_id: 20261010_124753_a8bc94
importance: 5
confidence: 1
---
# Summary

An attempt to programmatically update the Hermes projects configuration file failed. The multi-line YAML content provided for the 'Multiboard' entry contained syntax errors that violated YAML validation rules, preventing the file from being updated.

## Facts
- Attempted to patch /Users/davec/.hermes/profiles/default/projects.yaml via execute_code
- The patch failed due to a YAMLError: could not find expected ':'
- Error specifically points to a line-breaking/parsing issue near 'multiboard_gapfill.py (PrusaSlic ...'
- The error occurs within the multi-line string description of the Multiboard project

## Concepts
- YAML syntax error
- configuration management
- multi-line strings

## Files
- `/Users/davec/.hermes/profiles/default/projects.yaml`

_Importance: 5 · Confidence: 1_
