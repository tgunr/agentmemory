---
type: CommandRun
title: Extracted organization names from macOS Address Book SQLite databases
description: Ran sqlite3 queries against multiple AddressBook-v22.abcddb files in the user's AddressBook Sources directory
resource: agentmemory://observation/obs_mxzufqlm_dacd7c3a319c
tags: ["macOS Address Book", "SQLite database query", "AddressBook-v22.abcddb", "contact organization extraction", "commandrun"]
timestamp: 2026-12-23T08:01:06.154225+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 4
confidence: 1
---
# Summary

A terminal command queried multiple macOS Address Book SQLite databases to extract distinct organization names from contact records. It successfully read five AddressBook-v22.abcddb sources, returning organization lists spanning businesses, medical providers, and personal groups. This demonstrates accessing local system contact data via read-only SQLite queries.

## Facts
- Command looped through */AddressBook-v22.abcddb under ~/Library/Application Support/AddressBook/Sources
- SQL query selected distinct ZORGANIZATION from ZABCDRECORD where organization is not null and not empty, limited to 30 per database
- Five address book sources were found; four returned organization lists, one (6A5DBCDA-...) returned none
- Organizations included Lowes Conroe, Redfin, Kaiser Permanente, USS Missouri, Carlton's Cabin, USAA, DAV, Polymicro Systems, and others
- Command completed successfully with exit code 0 in 149ms; working directory was /Users/davec/Library/Application Support/AddressBook/Sources

## Concepts
- macOS Address Book
- SQLite database query
- AddressBook-v22.abcddb
- contact organization extraction

## Files
- `/Users/davec/Library/Application Support/AddressBook/Sources/14FD5CE2-E2EB-438D-B22E-F0E7473D6CA4/AddressBook-v22.abcddb`
- `/Users/davec/Library/Application Support/AddressBook/Sources/2904B476-C3DC-4AE1-A749-E40EA4182A35/AddressBook-v22.abcddb`
- `/Users/davec/Library/Application Support/AddressBook/Sources/6A5DBCDA-B175-4DB9-BF83-3E8A98CF4492/AddressBook-v22.abcddb`
- `/Users/davec/Library/Application Support/AddressBook/Sources/7B81C5EC-5B91-493E-8711-63D4BDFBAC8C/AddressBook-v22.abcddb`
- `/Users/davec/Library/Application Support/AddressBook/Sources/C2D8DE7F-F80C-4189-8086-1BE8D19178EF/AddressBook-v22.abcddb`

_Importance: 4 · Confidence: 1_
