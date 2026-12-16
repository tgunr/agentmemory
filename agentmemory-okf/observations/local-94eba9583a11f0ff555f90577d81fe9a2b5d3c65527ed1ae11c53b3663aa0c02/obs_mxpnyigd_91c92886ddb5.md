---
type: CommandRun
title: Himalaya CLI help discovery
description: Exploring 'himalaya envelope search' command syntax
resource: agentmemory://observation/obs_mxpnyigd_91c92886ddb5
tags: ["CLI help", "Query DSL", "Email backend protocols", "himalaya envelope search", "commandrun"]
timestamp: 2026-12-16T05:02:02.989006+00:00
source: agentmemory
session_id: local-94eba9583a11f0ff555f90577d81fe9a2b5d3c65527ed1ae11c53b3663aa0c02
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the Himalaya CLI 'envelope search' subcommand to understand the available filtering, sorting, and configuration options. This provides the necessary syntax for querying mail envelopes across different backends using a unified DSL.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --help
- Supports a shared search query DSL for cross-protocol envelope searching
- Search conditions include date, from, to, subject, body, and flag (seen|answered|flagged|draft)
- Supports sorting with 'order by' clause
- Supports multiple backends: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Output can be toggled to JSON via --json flag

## Concepts
- CLI help
- Query DSL
- Email backend protocols
- himalaya envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
