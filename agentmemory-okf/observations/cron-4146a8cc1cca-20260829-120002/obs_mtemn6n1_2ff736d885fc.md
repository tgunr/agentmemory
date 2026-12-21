---
type: CommandRun
title: himalaya envelope list help and search subcommand check
description: Terminal command to inspect himalaya CLI envelope list syntax
resource: agentmemory://observation/obs_mtemn6n1_2ff736d885fc
tags: ["himalaya CLI", "email envelope filtering", "himalaya query language", "commandrun"]
timestamp: 2026-08-29T17:00:57.559820+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_120002
importance: 4
confidence: 1
---
# Summary

Ran himalaya envelope list --help to learn the envelope query syntax for filtering and sorting email envelopes. Also verified that himalaya search is not a valid subcommand. This defines how to construct queries when using the himalaya CLI to list mail.

## Facts
- Usage: himalaya envelope list [OPTIONS] [QUERY]...
- Filter operators: not, and, or
- Filter conditions: date, before, after, from, to, subject, body, flag
- Sort query starts with "order by" with kinds and orders; date kind shown
- himalaya search is not a recognized subcommand (error: unrecognized subcommand 'search')
- Command exit code was 0

## Concepts
- himalaya CLI
- email envelope filtering
- himalaya query language

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
