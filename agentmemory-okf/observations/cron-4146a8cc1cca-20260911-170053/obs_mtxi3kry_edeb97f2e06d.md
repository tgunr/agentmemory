---
type: CommandRun
title: Explore himalaya envelope list command
description: Checking CLI help for envelope filtering and sorting syntax
resource: agentmemory://observation/obs_mtxi3kry_edeb97f2e06d
tags: ["CLI query language", "email envelope filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T22:01:21.643239+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_170053
importance: 3
confidence: 1
---
# Summary

The user executed the help command for 'himalaya envelope list' to understand the query language for filtering and sorting email envelopes. This provides the necessary syntax for complex searches using operators and conditions.

## Facts
- Command usage: himalaya envelope list [OPTIONS] [QUERY]...
- Filter operators include: not, and, or
- Filter conditions: date, before, after, from, to, subject, body, flag
- Sort syntax: starts with 'order by' followed by kinds (date, from, to, subject) and orders (asc, desc)
- The --folder (-f) option specifies the target folder

## Concepts
- CLI query language
- email envelope filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
