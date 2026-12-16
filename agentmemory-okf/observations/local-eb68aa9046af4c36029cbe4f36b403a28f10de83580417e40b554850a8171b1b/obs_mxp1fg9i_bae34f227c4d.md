---
type: CommandRun
title: Himalaya envelope search help discovery
description: Inspecting command line interface for himalaya envelope search
resource: agentmemory://observation/obs_mxp1fg9i_bae34f227c4d
tags: ["command line interface", "query DSL", "himalaya CLI", "email envelope search", "commandrun"]
timestamp: 2026-12-15T18:31:22.134654+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya envelope search' tool to understand the available query DSL and filtering options. This provides the necessary syntax for searching emails across different backends using the himalaya CLI.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- The search uses a shared query DSL for filtering/sorting envelopes.
- Supported query conditions: date, after, from, to, subject, body, and flag.
- Sorting options include: order by [date|from|to|subject] [asc|desc].
- Supports backend overrides (--backend) including imap, jmap, gmail, msgraph, maildir, etc.
- Output can be formatted as JSON using the --json flag.

## Concepts
- command line interface
- query DSL
- himalaya CLI
- email envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
