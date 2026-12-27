---
type: CommandRun
title: himalaya email search query syntax error
description: Searched default and gmail accounts for deadline/urgent emails
resource: agentmemory://observation/obs_mxvy1obg_33d7367444cc
tags: ["himalaya", "email query syntax", "CLI command failure", "commandrun"]
timestamp: 2026-12-20T14:31:03.615200+00:00
source: agentmemory
session_id: local-a8b4f9810215b0cd33a85f87c8d911d8183a575c09a688cc92f58e79a9cda045
importance: 4
confidence: 1
---
# Summary

The terminal command attempted to search emails in two himalaya accounts for messages after 2026-12-18 containing "deadline" or "urgent". The himalaya query parser rejected the `and text` syntax, expecting `to` instead, causing parse errors for all four queries across both accounts. No emails were retrieved due to the invalid query syntax.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search for accounts: default, gmail
- Queries: 'after 2026-12-18 and text deadline' and 'after 2026-12-18 and text urgent'
- Error: cannot parse search emails query - found 'e' expected `to`
- himalaya query parser does not support `and text` syntax
- Same parse error occurred for both accounts and both queries
- Exit code 0 (himalaya errors on stderr; head/grep succeeded)

## Concepts
- himalaya
- email query syntax
- CLI command failure

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
