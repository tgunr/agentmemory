---
type: CommandRun
title: List Himalaya envelopes
description: Executing himalaya envelope list via terminal
resource: agentmemory://observation/obs_mteljpul_2cfd1fc3d478
tags: ["CLI", "IMAP", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-08-29T16:30:16.218952+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_113001
importance: 2
confidence: 1
---
# Summary

The user executed the himalaya CLI to inspect the first page of email envelopes for the default account. The command succeeded (exit code 0) despite some IMAP-related warnings in the logs.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default --page 1
- Output contains a list of email envelopes with IDs, flags, subjects, senders, and dates.
- Includes IMAP client warnings regarding missing text and untagged responses.
- Sample envelope IDs range from 111916 to 111925.

## Concepts
- CLI
- IMAP
- email envelope
- himalaya

_Importance: 2 · Confidence: 1_
