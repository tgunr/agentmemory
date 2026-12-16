---
type: CommandRun
title: Himalaya envelope search command failed
description: Attempted to search mailbox for emails from 2026-12-15
resource: agentmemory://observation/obs_mxpimlrw_cb46077ac5c7
tags: ["CLI query parsing", "himalaya CLI", "email search syntax", "commandrun"]
timestamp: 2026-12-16T02:32:49.340835+00:00
source: agentmemory
session_id: local-18d4e42c64935fdd022d4fe991da12867a058cdc207a94a4b789342705a08798
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails using the 'himalaya' CLI tool failed because the date query format 'date:2026-12-15' is syntactically incorrect for the parser. The parser is tripping over the hyphen within the date string.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default --mailbox INBOX --query "date:2026-12-15"
- Exit code: 1
- Error: cannot parse search emails query due to the hyphen in the date format
- Parser expected keywords like 'not', 'date', 'after', 'from', etc., but encountered '-'

## Concepts
- CLI query parsing
- himalaya CLI
- email search syntax

_Importance: 3 · Confidence: 1_
