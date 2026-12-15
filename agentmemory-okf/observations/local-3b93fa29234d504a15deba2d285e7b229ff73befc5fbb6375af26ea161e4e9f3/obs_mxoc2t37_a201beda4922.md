---
type: file_write
title: Create Mail.app Envelope Index triage script
description: Writing diagnostic script to /tmp for SQLite inspection
resource: agentmemory://observation/obs_mxoc2t37_a201beda4922
tags: ["SQLite triage", "Mail.app Envelope Index", "database WAL/SHM", "Python database inspection", "file_write"]
timestamp: 2026-12-15T06:41:41.827437+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 4
confidence: 1
---
# Summary

A Python triage script was created to safely inspect the macOS Mail.app Envelope Index database. The script copies the database to a temporary location to avoid locking issues and performs schema and row count verification.

## Facts
- Script copies Mail.app Envelope Index and its WAL/SHM files to /tmp/hermes-verify-envindex.sqlite
- Script performs read-only triage of messages, mailboxes, and messageflags tables
- Target path for the script is /tmp/hermes-verify-triage-mail.py

## Concepts
- SQLite triage
- Mail.app Envelope Index
- database WAL/SHM
- Python database inspection

## Files
- `/tmp/hermes-verify-triage-mail.py`

_Importance: 4 · Confidence: 1_
