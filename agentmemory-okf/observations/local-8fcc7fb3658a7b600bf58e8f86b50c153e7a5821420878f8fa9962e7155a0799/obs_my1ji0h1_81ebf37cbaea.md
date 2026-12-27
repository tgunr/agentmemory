---
type: CommandRun
title: himalaya CLI command failed with exit code 2
description: Post-tool-call hook capturing a failed terminal command querying email via himalaya
resource: agentmemory://observation/obs_my1ji0h1_81ebf37cbaea
tags: ["himalaya email CLI", "command-line query parsing", "CLI subcommand error", "commandrun"]
timestamp: 2026-12-24T12:30:28.837483+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 3
confidence: 1
---
# Summary

A terminal command using the himalaya email CLI failed with exit code 2. The search query syntax was invalid because `-s 10` was concatenated into the query string, and `folder list` is not a supported himalaya subcommand. The hook captured the stderr/stdout output for diagnosis.

## Facts
- Tool: terminal, task_id: cron:4146a8cc1cca:9d089db1c53e458fa903b84404e38124
- Command attempted: himalaya envelope search --account default 'subject Sanoid -s 10', then himalaya folder list --account default, then himalaya folder list --account gmail
- Error 1: cannot parse search emails query `subject Sanoid -s 10`; himalaya expects space between filters, `and`, `or`, or end of input after `subject Sanoid`
- Error 2: `folder` is an unrecognized subcommand in himalaya (default and gmail accounts both failed)
- Exit code: 2, duration: 1093 ms, is_error: true

## Concepts
- himalaya email CLI
- command-line query parsing
- CLI subcommand error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
