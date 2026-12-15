---
type: CommandRun
title: Himalaya email list command failure
description: Attempting to list emails in INBOX using CLI
resource: agentmemory://observation/obs_mttweeid_deb5c3a4548e
tags: ["CLI syntax error", "email client query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-09T09:30:36.655172+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_043011
importance: 3
confidence: 1
---
# Summary

The user attempted to list emails in the INBOX folder sorted by date using the himalaya CLI. The command failed because the search query syntax is invalid, specifically regarding the 'folder' keyword usage.

## Facts
- Command: himalaya envelope list --account default folder INBOX -s date -o json
- Error: Parser failed because it expected 'from' or 'flag' instead of 'folder'
- The error indicates incorrect syntax for the search query in the himalaya CLI

## Concepts
- CLI syntax error
- email client query
- himalaya CLI

_Importance: 3 · Confidence: 1_
