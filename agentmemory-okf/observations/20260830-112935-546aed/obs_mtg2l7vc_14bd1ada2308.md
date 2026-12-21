---
type: Error
title: skill_manage write_file failed: missing file_content parameter
description: Attempted to write SQLite schema docs to references/sqlite-schema.md via basic-memory skill
resource: agentmemory://observation/obs_mtg2l7vc_14bd1ada2308
tags: ["SQLite schema", "skill management", "write_file error", "error"]
timestamp: 2026-08-30T17:15:05.878142+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

A post_tool_call observation shows skill_manage attempted to write SQLite database schema documentation to references/sqlite-schema.md under the basic-memory skill name, but the call failed because the write_file action expects a file_content parameter rather than content. The documentation described the basic-memory MCP watcher's live SQLite index including entity, relation, observation, and project tables with their indexes and useful SQL queries.

## Facts
- Tool: skill_manage with action write_file
- Error returned: file_content is required for 'write_file'
- Success: false
- Target path: references/sqlite-schema.md
- Skill name: basic-memory
- Content covered entity, relation, observation, and project SQLite tables plus read-only queries

## Concepts
- SQLite schema
- skill management
- write_file error

## Files
- `references/sqlite-schema.md`

_Importance: 4 · Confidence: 1_
