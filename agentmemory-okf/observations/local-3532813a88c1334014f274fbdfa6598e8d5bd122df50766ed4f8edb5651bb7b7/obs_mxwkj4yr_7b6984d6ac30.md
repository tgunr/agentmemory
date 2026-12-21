---
type: CommandRun
title: Himalaya Gmail envelope list executed via terminal
description: Listed 30 email envelopes from Gmail account using himalaya CLI
resource: agentmemory://observation/obs_mxwkj4yr_7b6984d6ac30
tags: ["himalaya email client", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T01:00:30.051688+00:00
source: agentmemory
session_id: local-3532813a88c1334014f274fbdfa6598e8d5bd122df50766ed4f8edb5651bb7b7
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list Gmail email envelopes with page size 30. The command completed successfully in 871ms, returning a table of recent emails including multiple threads about "Hermes Agent" from davec@mac.com and various notifications from Nextdoor, Quora, and other services.

## Facts
- Tool: terminal, command: cd /tmp; /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 2&gt;1
- Status: ok, duration_ms: 871, is_error: false, error_message: null
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple emails from davec@mac.com with subject "Re: Hermes Agent" dated 2026-12-20
- Other senders include Nextdoor Local News, Quora Digest, MyMiniFactory, Kilo Code, Trending on Nextdoor, History
- Task ID: cron:4146a8cc1cca:657df174ac9d419bb680510c2a79bee6

## Concepts
- himalaya email client
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
