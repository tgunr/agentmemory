---
type: CommandRun
title: Extract contact records via contacts.py script
description: Ran python3 contacts.py in /tmp/hermes-triage to dump AddressBook contact data
resource: agentmemory://observation/obs_my3cwear_07a5421f9c23
tags: ["macOS Address Book database", "Core Data ZABCD schema", "contact relationship extraction", "commandrun"]
timestamp: 2026-12-25T19:01:14.979000+00:00
source: agentmemory
session_id: local-d866d8c6c1b946f21dc06d4e7c18355d871abdf7ab7536cb6b17a7f437703ec3
importance: 4
confidence: 1
---
# Summary

A terminal command ran the contacts.py extraction script in /tmp/hermes-triage (resolved to /private/tmp/hermes-triage on macOS). The script dumped contact records from what appears to be the macOS Address Book SQLite database, printing several contact UUIDs along with related-name rows for spouses, children, and a work email address. The ZABCD-prefixed table names indicate Core Data storage used by Apple's Contacts application.

## Facts
- Executed: cd /tmp/hermes-triage && python3 contacts.py 2>&1 | head -40
- Exit code 0, duration 132 ms, status ok
- Output lists contact UUIDs (e.g., 14FD5CE2-E2EB-438D-B22E-F0E7473D6CA4) with relationship rows: Spouse, Child, Other, Work
- Database schema uses ZABCD-prefixed Core Data tables: ZABCDRECORD, ZABCDEMAILADDRESS, ZABCDRELATEDNAME, ZABCDDELETEDRECORDLOG
- Relationship labels use macOS AddressBook format '_$!<Spouse>!$_', '_$!<Child>!$_'
- Work email found: ACHP/America's Health Care Plan for record 2904B476-C3DC-4AE1-A749-E40EA4182A35

## Concepts
- macOS Address Book database
- Core Data ZABCD schema
- contact relationship extraction

## Files
- `/tmp/hermes-triage/contacts.py`
- `/tmp/hermes-triage`

_Importance: 4 · Confidence: 1_
