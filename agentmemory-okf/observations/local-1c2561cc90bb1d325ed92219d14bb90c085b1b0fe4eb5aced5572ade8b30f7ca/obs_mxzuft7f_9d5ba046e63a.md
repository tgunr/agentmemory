---
type: CommandRun
title: Queried macOS AddressBook SQLite databases for group names
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxzuft7f_9d5ba046e63a
tags: ["macOS AddressBook", "SQLite database query", "ZABCDGROUP", "AddressBook-v22.abcddb", "commandrun"]
timestamp: 2026-12-23T08:01:09.531510+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to enumerate address book group names from macOS AddressBook-v22.abcddb SQLite databases in readonly mode. The query returned no results (empty output) but completed successfully with exit code 0, indicating either no matching databases or no groups with non-null names.

## Facts
- Command searched ~/Library/Application Support/AddressBook/Sources for AddressBook-v22.abcddb databases
- SQLite query selected ZNAME from ZABCDGROUP where ZNAME is not null, readonly mode
- Output was empty, exit code 0, no error
- Results sorted uniquely and limited to 40 entries via sort -u | head -40

## Concepts
- macOS AddressBook
- SQLite database query
- ZABCDGROUP
- AddressBook-v22.abcddb

## Files
- `~/Library/Application Support/AddressBook/Sources`

_Importance: 2 · Confidence: 1_
