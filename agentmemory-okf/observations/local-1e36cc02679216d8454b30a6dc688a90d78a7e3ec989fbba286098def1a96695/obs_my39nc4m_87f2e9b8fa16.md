---
type: CommandRun
title: himalaya envelope search failed for unread emails
description: Searched iCloud and Gmail accounts for unseen messages
resource: agentmemory://observation/obs_my39nc4m_87f2e9b8fa16
tags: ["himalaya CLI", "email search query parsing", "unread email filtering", "コマンドラインメールクライアント", "commandrun"]
timestamp: 2026-12-25T17:30:13.414073+00:00
source: agentmemory
session_id: local-1e36cc02679216d8454b30a6dc688a90d78a7e3ec989fbba286098def1a96695
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to list unread emails from iCloud and Gmail using the himalaya CLI, but both searches failed because `unseen` is not a valid query term for himalaya's envelope search. The error indicates valid operators include `from`, `subject`, `body`, `flag`, etc., suggesting the command syntax needs correction.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope search for accounts "default" (iCloud) and "gmail" with query "unseen" and --page-size 30
- Both searches failed with error: cannot parse search query `unseen --page-size 30`
- Expected query operators: not, date, after, from, to, subject, body, flag, or nested filter
- Exit code was 0 despite the parse error; duration 1246ms

## Concepts
- himalaya CLI
- email search query parsing
- unread email filtering
- コマンドラインメールクライアント

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
