---
type: file_edit
title: Updated OKF bridge path in export documentation
description: Corrected a local bridge script path in an Hermes agentmemory reference file.
resource: agentmemory://observation/obs_mt5kv93h_1bfe1e8076bc
tags: ["OKF export", "agentmemory bridge", "Hermes integration", "file_edit"]
timestamp: 2026-08-23T09:01:19.178192+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A documentation edit replaced an outdated bridge script path with the current hook directory path so the documented OKF export command works. This keeps the Hermes agentmemory skill instructions consistent with the installed bridge location.

## Facts
- Patch succeeded and changed one command-line path in /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/okf-export.md.
- Old path: python3 /Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py.
- New path: python3 /Volumes/AI/agentmemory-hooks/okf-bridge.py.
- The surrounding command still uses --export export.json --out ./agentmemory-okf-bundle.

## Concepts
- OKF export
- agentmemory bridge
- Hermes integration

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/okf-export.md`

_Importance: 4 · Confidence: 1_
