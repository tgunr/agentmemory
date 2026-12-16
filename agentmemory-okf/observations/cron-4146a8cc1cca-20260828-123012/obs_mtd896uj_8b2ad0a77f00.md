---
type: CommandRun
title: Failed attempt to list Himalaya envelopes
description: Running himalaya envelope list command via terminal
resource: agentmemory://observation/obs_mtd896uj_8b2ad0a77f00
tags: ["CLI argument parsing", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-08-28T17:30:23.847868+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_123012
importance: 3
confidence: 1
---
# Summary

The attempt to list the 10 most recent envelopes using the --max flag failed because the himalaya CLI interpreted the flag as a search query. This indicates that the envelope list command requires specific query syntax rather than standard CLI flags for limiting results.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --max 10
- Error: The --max flag is not recognized by the search query parser
- Expected query keywords: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI argument parsing
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
