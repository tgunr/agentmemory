---
type: CommandRun
title: Failed Address Book SQLite query due to path quoting
description: terminal command to extract organizations from macOS Contacts database
resource: agentmemory://observation/obs_mxzufnos_2edb8c0487db
tags: ["macOS Address Book", "SQLite database querying", "shell glob path escaping", "commandrun"]
timestamp: 2026-12-23T08:01:02.380492+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

A terminal command was run to query the macOS Address Book SQLite database for distinct organizations. The AddressBook directory exists, but sqlite3 failed with a syntax error near "/" because the glob-expanded path to AddressBook-v22.abcddb was malformed, likely due to unescaped spaces or matching a directory instead of the database file. No contact data was extracted.

## Facts
- Command targeted ~/Library/Application Support/AddressBook/Sources/*/AddressBook-v22.abcddb
- Directory listing succeeded: /Users/davec/Library/Application Support/AddressBook exists
- sqlite3 failed: "near \"/\": syntax error" at Sources/2904B476-C3DC-4AE
- Glob likely matched a directory or spaces in "Application Support" broke path handling
- Shell exit code was 0 despite the sqlite3 error
- No organization/contact data was retrieved

## Concepts
- macOS Address Book
- SQLite database querying
- shell glob path escaping

## Files
- `/Users/davec/Library/Application Support/AddressBook`
- `/Users/davec/Library/Application Support/AddressBook/Sources/2904B476-C3DC-4AE`

_Importance: 3 · Confidence: 1_
