---
type: CommandRun
title: TCC.db Full Disk Access permissions queried via SSH
description: SSH to mini.local querying TCC.db for SystemPolicy and music entries
resource: agentmemory://observation/obs_my1ittjm_4cd9546ee61f
tags: ["macOS TCC.db", "Full Disk Access", "kTCCServiceSystemPolicyAllFiles", "sqlite3", "SSH command execution", "commandrun"]
timestamp: 2026-12-24T12:11:40.114668+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

An SSH command was run on mini.local to inspect macOS TCC (Transparency, Consent, and Control) database entries for Full Disk Access permissions. The query revealed dozens of applications with kTCCServiceSystemPolicyAllFiles rights, mostly marked as allowed. This matters for understanding which applications have broad file system access on the machine.

## Facts
- Executed SSH command on mini.local using sudo -n sqlite3 against /Library/Application Support/com.apple.TCC/TCC.db
- Query selected service, client, client_type, auth_value, auth_reason, indirect_object_identifier from the access table
- Results filtered for music|SystemPolicy and limited to 60 lines, output truncated
- Most returned rows show kTCCServiceSystemPolicyAllFiles with auth_value=2 (allowed), auth_reason=4, client_type=0 (bundle ID)
- Some entries use client_type=1 (executable path), e.g. /opt/homebrew/Cellar/bash/5.2.37/bin/bash and /Users/davec/.pyenv/versions/3.12.9/bin/python3.12
- Some entries have auth_value=0, auth_reason=5, e.g. com.pgmusic.Band-in-a-Box, com.mcneel.rhinoceros.8, com.symless.synergy
- Applications with allowed Full Disk Access include Windsurf, Claude for Desktop, Google Chrome, Dropbox, Xcode, Warp, iTerm2, and many others

## Concepts
- macOS TCC.db
- Full Disk Access
- kTCCServiceSystemPolicyAllFiles
- sqlite3
- SSH command execution

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
