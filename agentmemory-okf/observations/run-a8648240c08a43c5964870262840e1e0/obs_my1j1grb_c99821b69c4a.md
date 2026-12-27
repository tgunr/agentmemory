---
type: Error
title: SSH TCC.db query failed - unable to open database
description: Diagnostic command to inspect Music app TCC permissions on mini.local exited with code 1
resource: agentmemory://observation/obs_my1j1grb_c99821b69c4a
tags: ["TCC.db", "Apple TCC (Transparency, Consent, and Control)", "macOS permissions", "sqlite3", "SSH", "error"]
timestamp: 2026-12-24T12:17:36.791423+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A terminal command run over SSH to mini.local attempted to read Apple TCC permissions for the Music app from both system and user databases. The user-level TCC.db could not be opened, producing "unable to open database file", and the command exited with code 1 after 910ms. This failure prevents inspection of Music app accessibility or automation permissions on the remote Mac.

## Facts
- Command executed via SSH on mini.local targeting system and user TCC.db databases
- System query used sudo -n on /Library/Application Support/com.apple.TCC/TCC.db for client com.apple.Music
- User query targeted $HOME/Library/Application Support/com.apple.TCC/TCC.db for clients like %Music%
- Error: unable to open database file "/Users/davec/Library/Application Support/com.apple.TCC/TCC.db"
- Exit code: 1, duration: 910ms, task ID: run_a8648240c08a43c5964870262840e1e0

## Concepts
- TCC.db
- Apple TCC (Transparency, Consent, and Control)
- macOS permissions
- sqlite3
- SSH

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 4 · Confidence: 1_
