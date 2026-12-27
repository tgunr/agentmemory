---
type: CommandRun
title: macOS AddressBook SQLite database inspection failed
description: Terminal command run as user davec on 2026-12-25
resource: agentmemory://observation/obs_my3cwa8r_dd816ab127c7
tags: ["macOS AddressBook", "AddressBook-v22.abcddb", "sqlite3 database inspection", "ZABCDRECORD table", "commandrun"]
timestamp: 2026-12-25T19:01:09.723059+00:00
source: agentmemory
session_id: local-d866d8c6c1b946f21dc06d4e7c18355d871abdf7ab7536cb6b17a7f437703ec3
importance: 5
confidence: 1
---
# Summary

A shell command attempted to locate macOS AddressBook SQLite databases and count ZABCDRECORD rows across three source databases. The databases were found but the table ZABCDRECORD does not exist, and sqlite3 could not open the database files, likely due to path quoting issues with spaces in "Application Support" or incorrect table schema. The command completed with exit code 0 despite the errors.

## Facts
- Command searched for AddressBook-v22.abcddb files under ~/Library/Application Support/AddressBook/Sources/*/
- Three database files found in source directories: 14FD5CE2-E2EB-438D-B22E-F0E7473D6CA4, 2904B476-C3DC-4AE1-A749-E40EA4182A35, 6A5DBCDA-B175-4DB9-BF83-3E8A98CF4492
- sqlite3 query "select count(*) from ZABCDRECORD;" failed on all databases with "no such table: ZABCDRECORD"
- Errors also reported "unable to open database file", with paths appearing truncated in error output
- Command exit code was 0 despite query failures; tool result status ok, is_error false
- Task ID: cron:4146a8cc1cca:590ac544fde24e6599d7d4d3aadcc13e

## Concepts
- macOS AddressBook
- AddressBook-v22.abcddb
- sqlite3 database inspection
- ZABCDRECORD table

## Files
- `/Users/davec/Library/Application Support/AddressBook/Sources/14FD5CE2-E2EB-438D-B22E-F0E7473D6CA4/AddressBook-v22.abcddb`
- `/Users/davec/Library/Application Support/AddressBook/Sources/2904B476-C3DC-4AE1-A749-E40EA4182A35/AddressBook-v22.abcddb`
- `/Users/davec/Library/Application Support/AddressBook/Sources/6A5DBCDA-B175-4DB9-BF83-3E8A98CF4492/AddressBook-v22.abcddb`

_Importance: 5 · Confidence: 1_
