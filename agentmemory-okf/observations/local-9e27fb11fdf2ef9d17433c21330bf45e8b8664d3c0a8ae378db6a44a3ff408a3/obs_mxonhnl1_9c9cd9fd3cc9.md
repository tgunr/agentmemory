---
type: CommandRun
title: Inspect himalaya CLI help documentation
description: Exploring envelope search syntax and CLI options
resource: agentmemory://observation/obs_mxonhnl1_9c9cd9fd3cc9
tags: ["CLI help documentation", "Query DSL", "email envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T12:01:10.309910+00:00
source: agentmemory
session_id: local-9e27fb11fdf2ef9d17433c21330bf45e8b8664d3c0a8ae378db6a44a3ff408a3
importance: 3
confidence: 1
---
# Summary

The user ran help commands for 'himalaya envelope search' and the base 'himalaya' CLI to understand the command structure and query language. This provides the necessary syntax for filtering and searching email envelopes through the tool.

## Facts
- himalaya envelope search uses a shared search query DSL
- Query conditions include date, from, to, subject, body, and flag (seen|answered|flagged|draft)
- Supports boolean logic (and, or, not) and grouping with parentheses
- Sorting is available via 'order by [date|from|to|subject] [asc|desc]'
- Backends supported include: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Output can be enabled in JSON format using --json

## Concepts
- CLI help documentation
- Query DSL
- email envelope search
- himalaya CLI

_Importance: 3 · Confidence: 1_
