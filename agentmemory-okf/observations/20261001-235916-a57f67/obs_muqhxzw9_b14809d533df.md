---
type: FileRead
title: Read context_compressor.py lines 1160-1199
description: Context compression module constants and redaction helper
resource: agentmemory://observation/obs_muqhxzw9_b14809d533df
tags: ["context compression", "compaction thresholds", "fileread"]
timestamp: 2026-10-02T05:02:20.406936+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

Read a slice of the context compressor module revealing compression tuning constants (tail message floor, pressure keep-recent count, image keep window, small-context thresholds) and redaction/regex helpers. Routine inspection of the module's configuration section.

## Facts
- File: /Users/davec/.hermes/hermes-agent/agent/context_compressor.py (5673 total lines)
- Read offset 1160, limit 40, covering lines 1160-1199
- Constants: _MAX_TAIL_MESSAGE_FLOOR=8, _FEASIBILITY_SKIP_MIDDLE_FRACTION=0.10, _PRESSURE_KEEP_RECENT_MESSAGES=3, _MAX_KEEP_TOOL_IMAGES=3
- Constants: _SMALL_CTX_WINDOW_LIMIT=512000, _SMALL_CTX_THRESHOLD_PERCENT=0.75
- Regex constants: _PATH_MENTION_RE, _MEDIA_DIRECTIVE_RE, _HISTORICAL_TASK_SECTION_RE
- Function _redact_compaction_text defined at line 1198

## Concepts
- context compression
- compaction thresholds

## Files
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`

_Importance: 2 · Confidence: 1_
