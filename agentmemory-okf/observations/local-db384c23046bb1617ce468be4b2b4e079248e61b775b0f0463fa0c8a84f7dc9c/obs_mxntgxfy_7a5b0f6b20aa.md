---
type: CommandRun
title: Himalaya CLI command failure
description: Attempting to list Gmail envelopes for a specific date
resource: agentmemory://observation/obs_mxntgxfy_7a5b0f6b20aa
tags: ["CLI argument error", "himalaya cli", "Gmail envelope list", "commandrun"]
timestamp: 2026-12-14T22:00:47.950036+00:00
source: agentmemory
session_id: local-db384c23046bb1617ce468be4b2b4e079248e61b775b0f0463fa0c8a84f7dc9c
importance: 3
confidence: 1
---
# Summary

The attempt to filter Gmail envelopes by folder using the himalaya CLI failed because the --folder argument is invalid for the 'envelope list' subcommand. The CLI output suggests checking --help for the correct usage pattern.

## Facts
- Command executed: himalaya --account gmail envelope list --folder INBOX --page-size 50 'date 2026-12-14'
- Error: unexpected argument '--folder' found
- The himalaya envelope list command does not support the --folder option in this context

## Concepts
- CLI argument error
- himalaya cli
- Gmail envelope list

_Importance: 3 · Confidence: 1_
