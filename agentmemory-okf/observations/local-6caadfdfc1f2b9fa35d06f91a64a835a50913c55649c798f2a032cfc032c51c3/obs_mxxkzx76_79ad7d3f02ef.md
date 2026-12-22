---
type: CommandRun
title: Extracted contacts from macOS Address Book SQLite database
description: Terminal query of AddressBook-v22.abcddb for names and email addresses
resource: agentmemory://observation/obs_mxxkzx76_79ad7d3f02ef
tags: ["macOS Address Book SQLite database", "ZABCDEMAILADDRESS", "ZABCDRECORD", "SQLite contact extraction", "commandrun"]
timestamp: 2026-12-21T18:01:19.314783+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 5
confidence: 1
---
# Summary

A terminal command extracted contact names and email addresses from macOS Address Book's SQLite database files. The query joined email address records with person records across all Address Book sources. The output included roughly 80 pipe-delimited entries, though some rows contained non-email values like dates and phone numbers in the address field.

## Facts
- Command iterated over ~/Library/Application Support/AddressBook/Sources/*/AddressBook-v22.abcddb SQLite databases
- SQL joined ZABCDEMAILADDRESS with ZABCDRECORD on ZOWNER = Z_PK, selecting ZFIRSTNAME, ZLASTNAME, ZADDRESS where ZADDRESS is not null
- Results were pipe-delimited name|email pairs, sorted unique, limited to 80 lines via head
- Command completed successfully with exit code 0 and no error message
- Output contained approximately 80 entries, including data quality issues such as dates, phone numbers, and URLs appearing in the email field

## Concepts
- macOS Address Book SQLite database
- ZABCDEMAILADDRESS
- ZABCDRECORD
- SQLite contact extraction

## Files
- `~/Library/Application Support/AddressBook/Sources/*/AddressBook-v22.abcddb`

_Importance: 5 · Confidence: 1_
