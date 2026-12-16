---
type: CommandRun
title: Failed email envelope list command
description: Attempting to list all envelopes using himalaya CLI
resource: agentmemory://observation/obs_mtpdis60_c37ca359c50f
tags: ["CLI argument parsing", "email envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-09-06T05:31:03.526468+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_003047
importance: 2
confidence: 1
---
# Summary

The attempt to list all email envelopes using the --all flag failed because the CLI tool interprets arguments after 'list' as search queries. The user needs to use valid search syntax instead of the --all flag.

## Facts
- Command executed: himalaya envelope list --account default --all
- Command failed because the --all flag is not a valid search query parameter in himalaya
- Valid query parameters include: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI argument parsing
- email envelope search
- himalaya CLI

_Importance: 2 · Confidence: 1_
