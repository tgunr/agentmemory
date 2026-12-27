---
type: CommandRun
title: Queried macOS TCC.db permissions via SSH on mini.local
description: Ran sqlite3 against /Library/Application Support/com.apple.TCC/TCC.db to inspect access records
resource: agentmemory://observation/obs_my1jgfmc_75bf9f5e1b11
tags: ["macOS TCC.db", "Transparency Consent and Control", "sqlite3", "macOS permissions", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-24T12:29:15.156539+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

An SSH command was run on mini.local to inspect the macOS TCC (Transparency, Consent, and Control) database. The query checked for MediaLibrary or RecentDocuments access records and then enumerated all distinct TCC services present. Seven system policy services were found, but no entries matching MediaLibrary or RecentDocuments appeared, indicating those permission categories have no recorded grants on this host.

## Facts
- Command executed over SSH to mini.local using sudo -n sqlite3 on TCC.db
- Searched access table for services matching "%MediaLibrary%" or "%RecentDocuments%"
- Listed all distinct services from the access table
- Returned services: kTCCServiceAccessibility, kTCCServiceDeveloperTool, kTCCServiceEndpointSecurityClient, kTCCServiceListenEvent, kTCCServicePostEvent, kTCCServiceScreenCapture, kTCCServiceSystemPolicyAllFiles
- No MediaLibrary or RecentDocuments entries were returned in the output
- Exit code 0, no error, duration 694ms

## Concepts
- macOS TCC.db
- Transparency Consent and Control
- sqlite3
- macOS permissions
- SSH remote command execution

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 4 · Confidence: 1_
