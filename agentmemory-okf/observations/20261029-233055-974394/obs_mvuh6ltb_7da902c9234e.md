---
type: CommandRun
title: Inspected Hermes session export and import code
description: Read export methods in hermes_state_portability.py around lines 340-420 and 789-880
resource: agentmemory://observation/obs_mvuh6ltb_7da902c9234e
tags: ["Hermes state portability", "session export/import", "SQLite batching", "compaction lineage", "archived and inactive messages", "commandrun"]
timestamp: 2026-10-30T04:31:49.483531+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

The command inspected Hermes state portability code to understand how sessions and messages are exported, including compaction and inactive-row handling. The export path shows explicit flags and SQL batching for large session sets, which matters for backup/restore round-trips. The output was truncated before the import section, so only export-side behavior is confirmed.

## Facts
- Command ran sed on /Users/davec/.hermes/hermes-agent/hermes_state_portability.py, printing lines 340-420 and 789-880.
- _with_messages fetches messages via get_messages with include_inactive and include_compacted, then returns session plus messages and timings from _export_timings.
- export_session returns a single session with all messages or None if missing; include_compacted adds archived in-place compaction turns but stays off for import payloads because import_sessions dedupes and orders them for display and importing would make them live context.
- export_session docstring says include_inactive exports every row in storage order with its active/compacted flags, which import_sessions restores as archived.
- export_session_lineage exports a compression lineage as one logical session dict, using get_compression_lineage, concatenating segment messages, and including lineage_session_ids, message_count, messages, and timings.
- export_all exports all sessions up to limit 100000 via search_sessions; with include_compacted it uses _with_messages per session, otherwise batches messages in chunks of 900 to stay below SQLite's legacy 999-variable limit and avoids N+1 reads.
- The batched export uses _read_all with SELECT * FROM messages WHERE session_id IN (...) ORDER BY session_id, id, applies _active_clause(include_inactive, False), and converts rows via _row_to_message_dict with warn_context=get_messages and summary_flag=True.
- The export_all docstring notes the display read dedupes per session and skips the batched read, while backups going through import_sessions pass include_inactive so compaction-archived turns survive the round trip as archived rows.
- Observed output was truncated before the import section at lines 789-880 completed, so import behavior was not captured.

## Concepts
- Hermes state portability
- session export/import
- SQLite batching
- compaction lineage
- archived and inactive messages

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_portability.py`

_Importance: 5 · Confidence: 1_
