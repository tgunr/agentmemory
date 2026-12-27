---
type: file_write
title: Python script written to inspect macOS AddressBook SQLite databases
description: write_file created /tmp/hermes-triage/contacts.py
resource: agentmemory://observation/obs_my3cwcss_018640cb52d8
tags: ["SQLite database inspection", "macOS AddressBook", "AddressBook-v22.abcddb", "file_write"]
timestamp: 2026-12-25T19:01:13.036782+00:00
source: agentmemory
session_id: local-d866d8c6c1b946f21dc06d4e7c18355d871abdf7ab7536cb6b17a7f437703ec3
importance: 5
confidence: 1
---
# Summary

A Python triage script was written to /tmp/hermes-triage/contacts.py that enumerates macOS AddressBook SQLite databases under ~/Library/Application Support/AddressBook/Sources/*/. It connects read-only to AddressBook-v22.abcddb files, inspects sqlite_master for RECORD/EMAIL/RELAT tables, and prints record counts and sample relationship rows. The write succeeded with 907 bytes and passed linting.

## Facts
- Tool: write_file, path: /tmp/hermes-triage/contacts.py (resolved: /private/tmp/hermes-triage/contacts.py)
- Bytes written: 907, dirs created: true, verified: true, lint status: ok
- Script opens AddressBook-v22.abcddb SQLite files in read-only mode via file: URI
- Script lists tables and filters for RECORD, EMAIL, and RELAT table names
- Script prints table counts, record counts, and sample rows from relationship tables

## Concepts
- SQLite database inspection
- macOS AddressBook
- AddressBook-v22.abcddb

## Files
- `/tmp/hermes-triage/contacts.py`
- `/private/tmp/hermes-triage/contacts.py`

_Importance: 5 · Confidence: 1_
