---
type: CommandRun
title: Inspected macOS Address Book SQLite database schema
description: Terminal command located AddressBook-v22.abcddb and queried ZABCDEMAILADDRESS table structure
resource: agentmemory://observation/obs_mxxkzv98_d066a335c5b4
tags: ["macOS Address Book database", "SQLite schema inspection", "Core Data ZABCD tables", "Contacts database schema", "commandrun"]
timestamp: 2026-12-21T18:01:16.796717+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 5
confidence: 1
---
# Summary

Explored the macOS Contacts/Address Book Core Data SQLite database to understand its table structure, specifically examining the email address table schema. This reveals how contact email addresses are stored, including address, normalized address, label, unique ID, and ownership fields.

## Facts
- Command used ls -d to find ~/Library/Application Support/AddressBook/Sources/*/AddressBook-v22.abcddb
- sqlite3 .tables listed Core Data tables with ZABCD prefix including ZABCDEMAILADDRESS, ZABCDPHONENUMBER, ZABCDRECORD, ZCNCDUNIFIEDCONTACTINFO
- ZABCDEMAILADDRESS schema columns: Z_PK, Z_ENT, Z_OPT, ZIOSLEGACYIDENTIFIER, ZISPRIMARY, ZISPRIVATE, ZORDERINGINDEX, ZOWNER, Z22_OWNER, ZADDRESS, ZADDRESSNORMALIZED, ZLABEL, ZUNIQUEID
- Command exited with code 0 and no error

## Concepts
- macOS Address Book database
- SQLite schema inspection
- Core Data ZABCD tables
- Contacts database schema

## Files
- `~/Library/Application Support/AddressBook/Sources/*/AddressBook-v22.abcddb`

_Importance: 5 · Confidence: 1_
