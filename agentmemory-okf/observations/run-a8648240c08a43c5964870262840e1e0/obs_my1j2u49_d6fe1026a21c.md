---
type: CommandRun
title: SSH query of macOS TCC.db for volume/media permissions
description: Ran sqlite3 on mini.local to check TCC access entries
resource: agentmemory://observation/obs_my1j2u49_d6fe1026a21c
tags: ["macOS TCC database", "TCC.db permissions audit", "sqlite3 query", "volume access policies", "commandrun"]
timestamp: 2026-12-24T12:18:40.761005+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A read-only sqlite3 query was executed over SSH against the macOS TCC database to inspect which applications have authorization for volume and media folder access. No matching TCC entries were found, indicating no recorded authorizations for these specific services at the time of the check.

## Facts
- Executed SSH command on mini.local querying /Library/Application Support/com.apple.TCC/TCC.db
- Query searched for services matching NetworkVolumes, RemovableVolumes, MediaLibrary, SystemPolicyDesktopFolder, SystemPolicyMusicFolder
- Query returned empty output with exit code 0 and no error
- Command duration was 633ms, task ID run_a8648240c08a43c5964870262840e1e0

## Concepts
- macOS TCC database
- TCC.db permissions audit
- sqlite3 query
- volume access policies

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
