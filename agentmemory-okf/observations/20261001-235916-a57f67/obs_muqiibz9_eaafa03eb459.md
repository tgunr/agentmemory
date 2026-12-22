---
type: CommandRun
title: Session request dump JSON validation test
description: Ran measure_token_overhead.py and glob-tested ~/.hermes/sessions/request_dump_*.json files
resource: agentmemory://observation/obs_muqiibz9_eaafa03eb459
tags: ["JSON file validation", "glob pattern matching", "Python runpy", "session dumps", "commandrun"]
timestamp: 2026-10-02T05:18:09.185565+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command measured token overhead and validated session request dump JSON files. It found 108 interactive dump files but none of the first 40 could be parsed because the test snippet omitted `import json`, causing NameError on every file. This indicates a test script bug rather than corrupted data.

## Facts
- Executed runpy.run_path on /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py
- Glob found 108 interactive request_dump_*.json files excluding _cron_ files in ~/.hermes/sessions/
- Attempted json.load on first 40 files sorted by mtime descending; all 40 failed with NameError
- NameError caused by missing `import json` in the inline Python snippet
- 0 of first 40 dumps were readable/parseable

## Concepts
- JSON file validation
- glob pattern matching
- Python runpy
- session dumps

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py`
- `~/.hermes/sessions/request_dump_*.json`

_Importance: 4 · Confidence: 1_
