---
type: CommandRun
title: Himalaya list command rejected --account flag
description: Testing whether himalaya list can query mail; failed on unsupported argument
resource: agentmemory://observation/obs_mta1odxp_2a807f424cf6
tags: ["Himalaya CLI", "command-line argument validation", "email/IMAP client testing", "commandrun"]
timestamp: 2026-08-26T12:02:57.034916+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_070051
importance: 2
confidence: 1
---
# Summary

Attempted to test whether himalaya list can query mail with an account option and page size. The CLI rejected --account before performing the list operation, so no mail or IMAP connection test succeeded. The reported exit 0 is unreliable for himalaya itself because the pipeline ended with head.

## Facts
- Ran /opt/homebrew/bin/himalaya --account default list --page-size 5.
- Himalaya returned: error: unexpected argument '--account' found.
- Usage displayed as himalaya [OPTIONS] [COMMAND], indicating --account is not recognized by this invocation.
- The observed pipeline exit was 0, likely because the exit status came from head after piping himalaya output, so it does not confirm himalaya succeeded.

## Concepts
- Himalaya CLI
- command-line argument validation
- email/IMAP client testing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
