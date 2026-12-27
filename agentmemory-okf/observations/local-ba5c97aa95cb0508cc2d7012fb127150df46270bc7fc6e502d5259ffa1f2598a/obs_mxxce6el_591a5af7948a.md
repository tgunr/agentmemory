---
type: CommandRun
title: himalaya unseen email search failed
description: Terminal command to list unseen iCloud and gmail emails via himalaya
resource: agentmemory://observation/obs_mxxce6el_591a5af7948a
tags: ["himalaya CLI email search", "email query syntax", "unseen emails", "commandrun"]
timestamp: 2026-12-21T14:00:27.885216+00:00
source: agentmemory
session_id: local-ba5c97aa95cb0508cc2d7012fb127150df46270bc7fc6e502d5259ffa1f2598a
importance: 5
confidence: 1
---
# Summary

Attempted to search for unseen emails in iCloud and gmail accounts using himalaya CLI, but the query term `unseen` is not supported by himalaya's search parser. The error lists valid alternatives, indicating the search syntax needs to be corrected before unseen emails can be retrieved.

## Facts
- Tool: terminal, command ran `himalaya envelope search -a default -s 50 'unseen'` for iCloud and `-a gmail` for gmail
- Both searches failed with: `cannot parse search emails query 'unseen'`
- Himalaya expects query operators: `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Exit code was 0; tool status ok, is_error false
- Task ID: cron:4146a8cc1cca:44e227c65b894232929d69d3d0c25402

## Concepts
- himalaya CLI email search
- email query syntax
- unseen emails

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
