---
type: CommandRun
title: Himalaya email search failed due to argument parsing
description: Search for unread emails in gmail account
resource: agentmemory://observation/obs_my00ua92_8abc6de11607
tags: ["himalaya CLI", "email search query syntax", "commandrun"]
timestamp: 2026-12-23T11:00:22.502808+00:00
source: agentmemory
session_id: local-9b16f42e715390098db405a1a4a0a05b918949579abc28e8b7ca5366b7d1e2ce
importance: 4
confidence: 1
---
# Summary

A cron task attempted to search unread emails in the gmail account via himalaya. The command failed because the --query flag was not recognized, causing the full argument string to be interpreted as the query. The flag syntax needs correction before retrying.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --query 'not flag seen' --page-size 30
- Error: cannot parse search emails query `--query not flag seen --page-size 30`
- The --query flag value was not parsed; entire string treated as query text
- Suggested cause: himalaya CLI likely expects different flag syntax or positional query argument

## Concepts
- himalaya CLI
- email search query syntax

_Importance: 4 · Confidence: 1_
