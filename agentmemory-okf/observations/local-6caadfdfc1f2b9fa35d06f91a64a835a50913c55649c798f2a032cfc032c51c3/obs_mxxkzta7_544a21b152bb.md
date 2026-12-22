---
type: CommandRun
title: macOS Address Book SQLite query fails on missing ZEMAILADDRESS column
description: Terminal command querying AddressBook-v22.abcddb databases returned schema errors
resource: agentmemory://observation/obs_mxxkzta7_544a21b152bb
tags: ["macOS Address Book", "SQLite database", "AddressBook-v22.abcddb", "macOS Contacts database schema", "commandrun"]
timestamp: 2026-12-21T18:01:14.239451+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to extract contact names and emails from macOS Address Book SQLite databases. The command found 5 address book sources, but every AddressBook-v22.abcddb query failed because the ZEMAILADDRESS column does not exist in the ZABCDEMAILADDRESS table, indicating a schema mismatch between the assumed and actual database structure.

## Facts
- Command listed 5 Address Book source directories under ~/Library/Application Support/AddressBook/Sources/ with UUIDs: 14FD5CE2..., 2904B476..., 6A5DBCDA..., 7B81C5EC..., C2D8DE7F...
- All sqlite3 queries on AddressBook-v22.abcddb failed with "Error: in prepare, no such column: ZEMAILADDRESS"
- SQL attempted to join ZABCDEMAILADDRESS with ZABCDRECORD to extract ZFIRSTNAME, ZLASTNAME, ZEMAILADDRESS
- Command ran on macOS user "davec" at /Users/davec/Library/Application Support/AddressBook/
- Tool call completed successfully (exit_code 0, is_error false) despite all inner SQL queries erroring

## Concepts
- macOS Address Book
- SQLite database
- AddressBook-v22.abcddb
- macOS Contacts database schema

## Files
- `/Users/davec/Library/Application Support/AddressBook/Sources/`

_Importance: 3 · Confidence: 1_
