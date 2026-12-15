---
type: CommandRun
title: Inspect OKF export file and remote scripts
description: Validating JSON structure and verifying remote hook scripts
resource: agentmemory://observation/obs_mxommb33_54e3f42be34d
tags: ["OKF bundle", "split-run design", "agent memory hooks", "JSON schema validation", "commandrun"]
timestamp: 2026-12-15T11:36:47.775603+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The user ran a python script to validate the integrity and scale of an exported OKF JSON file, followed by an SSH command to inspect remote hook scripts on pve.local. The export data appears consistent and correctly sorted, and the remote environment is prepared with the necessary shell and python scripts.

## Facts
- JSON version: 0.9.33
- Data content: 10,492 sessions, 10,440 observation sessions, 63,641 total observations, 7,778 memories, 33,976 graphNodes
- Observations in sample are correctly sorted by timestamp
- Remote scripts found on pve.local: /beta/ai/agentmemory-hooks/mirror-okf-remote.sh and /beta/ai/agentmemory-hooks/okf-bridge.py
- mirror-okf-remote.sh uses a split-run design where export occurs on mini.local

## Concepts
- OKF bundle
- split-run design
- agent memory hooks
- JSON schema validation

## Files
- `/tmp/okf-export-test2-merged.json`
- `/beta/ai/agentmemory-hooks/mirror-okf-remote.sh`
- `/beta/ai/agentmemory-hooks/okf-bridge.py`

_Importance: 5 · Confidence: 1_
