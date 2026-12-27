---
type: file_edit
title: Documented permanently unrecoverable empty observations and state store scanning procedure
description: Patched references/compression-recovery.md in agent-memory-infrastructure skill
resource: agentmemory://observation/obs_mwurfn3d_b1bfc32e25ec
tags: ["compression recovery", "state store scanning", "ghost observations", "agent memory infrastructure", "file_edit"]
timestamp: 2026-11-24T13:58:29.545621+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

Patched the compression-recovery reference to document that many failed observations are permanently empty ghost captures with no content fields, and added a Python script to scan the raw state store to distinguish recoverable failures (with content) from empty ones that should be counted but not retried.

## Facts
- Tool: skill_manage patch on references/compression-recovery.md for skill "agent-memory-infrastructure"; success true, 1 operation applied, 32ms
- Added "Permanently unrecoverable: empty observations" failure mode: ghost captures from hooks with hookType: null and no content in toolOutput, toolInput, userPrompt, or assistantResponse; /compression/retry will fail them permanently; count but do not retry
- Added scanning procedure to distinguish recoverable from empty: load each mem%3Aobs%3A*.bin file in $AGENTMEMORY_DATA_DIR/data/state_store.db/, parse JSON, check compression.status == "failed", then test whether any content field is non-empty
- State store path: $AGENTMEMORY_DATA_DIR/data/state_store.db/ as directory of *.bin files, one per session's observation collection

## Concepts
- compression recovery
- state store scanning
- ghost observations
- agent memory infrastructure

## Files
- `references/compression-recovery.md`

_Importance: 5 · Confidence: 1_
