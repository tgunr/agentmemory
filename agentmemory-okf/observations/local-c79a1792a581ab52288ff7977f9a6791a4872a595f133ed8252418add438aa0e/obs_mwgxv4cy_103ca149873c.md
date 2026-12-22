---
type: CommandRun
title: Inspected config_defaults.py compression config history
description: Compared upstream commit eb417a9c89 against local commit 15578ef21
resource: agentmemory://observation/obs_mwgxv4cy_103ca149873c
tags: ["config defaults registration", "auxiliary configuration", "compression context length", "commandrun"]
timestamp: 2026-11-14T21:49:42.992052+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the git history of hermes_cli/config_defaults.py to compare the upstream compression configuration against a local commit that registered the context_length key. The diff shows commit 15578ef21 added context_length=None to the compression _aux() declaration so the config key is recognized by the config reader validation, with no behavioral change.

## Facts
- Upstream commit eb417a9c89 has compression at line 751: _aux(120, no_progress_timeout=None)
- skills_hub referenced only in a comment at line 747 in upstream
- Commit 15578ef21 by Dave Carlton added context_length=None parameter to the compression _aux() call
- The change registers auxiliary.compression.context_length so hermes config set does not warn 'Hermes may not read it'
- Verification passed: check_config_yaml_readers.py OK (2486 files), test_aux_config 5 passed
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py

## Concepts
- config defaults registration
- auxiliary configuration
- compression context length

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 5 · Confidence: 1_
