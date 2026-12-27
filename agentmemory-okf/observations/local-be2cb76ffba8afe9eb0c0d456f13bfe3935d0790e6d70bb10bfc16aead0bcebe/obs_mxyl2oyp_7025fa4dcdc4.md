---
type: CommandRun
title: SQLite query against Hermes state DB failed with IndexError
description: Terminal command querying /home/davec/.hermes/state.db via Python heredoc
resource: agentmemory://observation/obs_mxyl2oyp_7025fa4dcdc4
tags: ["SQLite database query", "Python sqlite3 module", "Hermes state.db", "IndexError on fetchone()", "commandrun"]
timestamp: 2026-12-22T10:51:14.785105+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A Python one-off script queried the Hermes SQLite state database to inspect assistant messages with tool calls, but crashed because the secondary SELECT for tool_calls returned no rows for one of the matched message IDs, causing an IndexError when accessing tc[0]. The failure indicates the messages table rows may not have corresponding tool_calls entries as expected, or the schema/relationship differs from the script's assumption.

## Facts
- Command exited with code 1 after 743ms; is_error=true
- Error: IndexError: No item with that key at line 6 of the Python script
- Line 6 is `tc[0]` after `fetchone()` returned None for the tool_calls subquery
- Query targets messages table filtering session_id like 'local-be2cb76ffba8%', role='assistant', tool_calls is not null
- Command was auto-approved via a saved 'always' approval for heredoc script execution
- Tool call ID: call_3d6f70e5e3cd44699aded433; task/turn ID local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe

## Concepts
- SQLite database query
- Python sqlite3 module
- Hermes state.db
- IndexError on fetchone()

## Files
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
