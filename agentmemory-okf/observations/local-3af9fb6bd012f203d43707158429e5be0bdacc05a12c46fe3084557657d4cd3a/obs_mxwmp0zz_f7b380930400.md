---
type: CommandRun
title: Query macOS AddressBook contacts via SQLite
description: Terminal command extracted contact records from AddressBook-v22.abcddb
resource: agentmemory://observation/obs_mxwmp0zz_f7b380930400
tags: ["SQLite database query", "macOS AddressBook", "AddressBook-v22.abcddb", "ZABCDRecord table", "read-only database access", "commandrun"]
timestamp: 2026-12-21T02:01:04.079244+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to read macOS AddressBook contacts directly from the SQLite database. The command located AddressBook-v22.abcddb in the user's Application Support directory, opened it read-only via sqlite3 URI, and extracted 5 contact records with names, organizations, and job titles. This demonstrates direct database access to macOS system contacts without using AppleScript or Contacts framework APIs.

## Facts
- Located AddressBook SQLite database at /Users/davec/Library/Application Support/AddressBook/Sources/14FD5CE2-E2EB-438D-B22E-F0E7473D6CA4/AddressBook-v22.abcddb
- Queried ZABCDRecord table selecting ZFIRSTNAME, ZLASTNAME, ZORGANIZATION, ZJOBTITLE with limit 5
- Used sqlite3 URI mode=ro for read-only database access
- Returned 5 contact records including Tee Tee Carlton, Melinda Malek (Lowes Conroe), Marsha Burkholder, John Martin
- Command completed in 192ms with exit code 0 and no error

## Concepts
- SQLite database query
- macOS AddressBook
- AddressBook-v22.abcddb
- ZABCDRecord table
- read-only database access

## Files
- `/Users/davec/Library/Application Support/AddressBook/Sources/14FD5CE2-E2EB-438D-B22E-F0E7473D6CA4/AddressBook-v22.abcddb`

_Importance: 4 · Confidence: 1_
