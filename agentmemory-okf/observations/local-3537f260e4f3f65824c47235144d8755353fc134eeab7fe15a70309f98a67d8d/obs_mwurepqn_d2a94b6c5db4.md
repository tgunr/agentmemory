---
type: file_edit
title: Fixed docstring quote escaping for board_slug parameter
description: projects_db.py patch parameter documentation
resource: agentmemory://observation/obs_mwurepqn_d2a94b6c5db4
tags: ["Python docstring", "parameter documentation", "patch", "string escaping", "file_edit"]
timestamp: 2026-11-24T13:57:46.319879+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 3
confidence: 1
---
# Summary

A patch operation updated the docstring in projects_db.py to properly format the empty string literal for the board_slug parameter using backticks. The change clarifies that passing an empty string clears the field (storing NULL) while None leaves it untouched, and notes that parent_id rejects cycles and self-parenting.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py
- Changed docstring to wrap empty string in backticks: ``""`` instead of bare ""
- Clarified board_slug: empty string clears field (stores NULL), None leaves it untouched
- Documented parent_id re-parenting rejects cycles and self-parenting
- Patch applied successfully, lint status ok, duration 664ms

## Concepts
- Python docstring
- parameter documentation
- patch
- string escaping

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 3 · Confidence: 1_
