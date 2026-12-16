---
type: CommandRun
title: Inspect plugin admission logic
description: Searching for 'enabled' usage and function signatures in plugins_admission.py
resource: agentmemory://observation/obs_muurx5no_f01c3195ad08
tags: ["plugin admission", "dependency conflict", "admission control", "commandrun"]
timestamp: 2026-10-05T04:52:42.080254+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The user inspected the plugin admission system to understand how enabled plugins are validated. The grep results reveal the internal structure of dependency conflict handling and the signature of the admission function.

## Facts
- File hermes_cli/plugins_admission.py contains logic for dependency conflict detection
- The function 'admit_plugin_set_change' (line 50) appears to be a key entry point
- Plugin enablement is tracked via 'candidate_enabled' (lines 29, 51)
- Admission errors include 'AdmissionRefused' and 'DependencyConflict' exceptions

## Concepts
- plugin admission
- dependency conflict
- admission control

## Files
- `~/.hermes/hermes-agent/hermes_cli/plugins_admission.py`

_Importance: 5 · Confidence: 1_
