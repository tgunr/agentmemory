---
type: CommandRun
title: Himalaya email search failed due to invalid query syntax
description: Attempted to search INBOX for emails matching "not flag seen" using himalaya envelope search
resource: agentmemory://observation/obs_mxxdgusy_9ed4091266ee
tags: ["Himalaya CLI", "email search query syntax", "INBOX filtering", "commandrun"]
timestamp: 2026-12-21T14:30:32.434999+00:00
source: agentmemory
session_id: local-12829d32f6cbb87474c57715014ab923ffedd6514da111790c40c255ece1f607
importance: 2
confidence: 1
---
# Summary

A cron task attempted to search the default email account's INBOX for messages matching a query, but the Himalaya CLI rejected the combined search query and flags. The failure is due to incorrect placement of the -s and -w flags inside the search string rather than as separate command arguments.

## Facts
- Command run: cd /tmp && /opt/homebrew/bin/himalaya envelope search --account default -m INBOX "not flag seen" -s 40 -w 200 2>&1 | head -50
- Himalaya CLI errored: cannot parse search emails query `not flag seen -s 40 -w 200`
- Error indicates expected a space between filters but found '-' at position 15, near the "-s 40" flag
- Exit code was 0 and no error_message field was set, though the tool output contains the CLI error text
- Working directory was /private/tmp

## Concepts
- Himalaya CLI
- email search query syntax
- INBOX filtering

_Importance: 2 · Confidence: 1_
