---
type: CommandRun
title: Attempted email envelope listing
description: Running himalaya CLI to list inbox messages
resource: agentmemory://observation/obs_mtx20tcl_0f37120ead24
tags: ["CLI argument parsing", "email client CLI", "himalaya", "commandrun"]
timestamp: 2026-09-11T14:31:18.927354+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_093059
importance: 3
confidence: 1
---
# Summary

The user attempted to list the first 50 emails in the INBOX using the himalaya CLI. The command failed because the syntax for specifying the folder was incorrectly placed within the search query argument.

## Facts
- Command executed: himalaya envelope list --account default folder INBOX --page-size 50
- The command failed due to a parsing error in the search query
- Error message indicates 'folder' is not a valid search query parameter; expected 'from' or 'flag'

## Concepts
- CLI argument parsing
- email client CLI
- himalaya

_Importance: 3 · Confidence: 1_
