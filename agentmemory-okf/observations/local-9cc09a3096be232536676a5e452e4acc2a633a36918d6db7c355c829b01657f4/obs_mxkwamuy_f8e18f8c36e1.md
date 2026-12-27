---
type: Error
title: Background curator patch rejected: references/atomm-catalog.md not loaded
description: post_tool_call hook for write_file operation on web-scraping skill
resource: agentmemory://observation/obs_mxkwamuy_f8e18f8c36e1
tags: ["skill patch validation", "batch rollback", "skill_view file loading prerequisite", "references/atomm-catalog.md", "error"]
timestamp: 2026-12-12T20:56:34.618696+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A patch operation on the web-scraping skill targeting references/atomm-catalog.md was rejected because the file content was not loaded in the current review turn. The system requires calling skill_view to load the file before writing, and the entire batch was rolled back as a result. The caller must refresh the file content via skill_view and retry the write operation.

## Facts
- Tool call failed with status: error, duration_ms: 91
- Error: Refusing background curator patch for skill 'web-scraping' because references/atomm-catalog.md content has not been loaded in this review turn
- Required: call skill_view(name) for SKILL.md or skill_view(name, file_path=...) for supporting file, then retry the write
- Batch aborted, all touched skills rolled back
- Task ID: 3abf5be8-a361-4362-8f73-313960582cee
- Tool call ID: call_01a26c0b07a57400adede4eb

## Concepts
- skill patch validation
- batch rollback
- skill_view file loading prerequisite
- references/atomm-catalog.md

## Files
- `references/atomm-catalog.md`

_Importance: 5 · Confidence: 1_
