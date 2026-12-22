---
type: file_edit
title: Update BRIDGE path in OKF export script
description: am_export_to_okf.sh path changed from kilo-hooks to agentmemory-hooks
resource: agentmemory://observation/obs_mt5kv0gz_ab9a56b38ca7
tags: ["shell script configuration", "path migration", "OKF bridge integration", "file_edit"]
timestamp: 2026-08-23T09:01:08.001135+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

The BRIDGE path in am_export_to_okf.sh was updated to point to the new agentmemory-hooks directory and renamed bridge script, replacing the old kilo-hooks path. This ensures the export script references the correct bridge script location for OKF integration.

## Facts
- BRIDGE variable changed from "/Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py" to "/Volumes/AI/agentmemory-hooks/okf-bridge.py"
- File modified: /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/scripts/am_export_to_okf.sh
- Patch operation succeeded; diff applied at line 7
- Linting skipped for .sh files

## Concepts
- shell script configuration
- path migration
- OKF bridge integration

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/scripts/am_export_to_okf.sh`

_Importance: 4 · Confidence: 1_
