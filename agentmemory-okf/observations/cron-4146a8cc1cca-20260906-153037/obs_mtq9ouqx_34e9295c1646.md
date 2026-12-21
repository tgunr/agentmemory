---
type: CommandRun
title: Himalaya message list command failed
description: Attempted to list INBOX messages after 2026-09-06T16:31:58Z
resource: agentmemory://observation/obs_mtq9ouqx_34e9295c1646
tags: ["Himalaya email CLI", "mailbox INBOX query", "CLI subcommand syntax", "commandrun"]
timestamp: 2026-09-06T20:31:34.563689+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_153037
importance: 2
confidence: 1
---
# Summary

The terminal command attempted to query the default INBOX for messages matching a date and time filter, but Himalaya rejected the list subcommand. The || true mask made the overall exit status 0, so the failure was hidden from shell-level error handling.

## Facts
- Ran TZ=UTC; himalaya message list --account default --folder INBOX --query 'date 2026-09-06 and after 2026-09-06T16:31:58Z' with a 30 second timeout.
- Himalaya returned error: unrecognized subcommand 'list' for message.
- Usage shown: himalaya message [OPTIONS] COMMAND.
- Command exit code was 0 because the command was suffixed with || true.

## Concepts
- Himalaya email CLI
- mailbox INBOX query
- CLI subcommand syntax

_Importance: 2 · Confidence: 1_
