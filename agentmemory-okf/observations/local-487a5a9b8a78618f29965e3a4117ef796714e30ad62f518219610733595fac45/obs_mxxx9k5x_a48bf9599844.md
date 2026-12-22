---
type: CommandRun
title: sqlite3 query searches Hermes state.db for powder messages
description: Searched messages table for content containing 'powder' or 'powder-coat'
resource: agentmemory://observation/obs_mxxx9k5x_a48bf9599844
tags: ["sqlite3 database query", "Hermes state database", "message content search", "commandrun"]
timestamp: 2026-12-21T23:44:44.373221+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A sqlite3 command was executed against the local Hermes state database at ~/.hermes/state.db to find messages containing 'powder' or 'powder-coat'. The query returned 5 results spanning multiple sessions, showing message IDs, session IDs, session titles, and local timestamps. The command succeeded with no errors.

## Facts
- Command: sqlite3 -separator ' | ' ~/.hermes/state.db with a SELECT query joining messages and sessions tables
- Query filtered for role in ('user','assistant') and content LIKE '%powder%' OR '%powder-coat%'
- Query returned 5 matching messages across sessions including "hello #5", "Using borax for wood engraving", "Pick atomm.com categories for P3 and UV1", and "Initialize session librarian"
- Command completed successfully with exit_code 0, no error, duration 547ms

## Concepts
- sqlite3 database query
- Hermes state database
- message content search

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
