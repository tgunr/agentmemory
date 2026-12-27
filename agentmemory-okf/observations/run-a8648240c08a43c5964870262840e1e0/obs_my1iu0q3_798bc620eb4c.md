---
type: CommandRun
title: Query macOS TCC database for SystemPolicy AllFiles access entries
description: Ran over SSH to mini.local, reading /Library/Application Support/com.apple.TCC/TCC.db with sudo sqlite3
resource: agentmemory://observation/obs_my1iu0q3_798bc620eb4c
tags: ["macOS TCC", "SystemPolicyAllFiles", "Full Disk Access", "sqlite3 TCC.db", "SSH remote command", "commandrun"]
timestamp: 2026-12-24T12:11:49.419760+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A remote SSH command inspected the macOS Transparency, Consent, and Control (TCC) database on mini.local to map which applications hold Full Disk Access via the SystemPolicyAllFiles service. The results show a mix of granted permissions (auth_value 2) and denied ones (auth_value 0), useful for diagnosing file-access or automation issues on that machine.

## Facts
- Distinct TCC services found: kTCCServiceAccessibility, kTCCServiceDeveloperTool, kTCCServiceEndpointSecurityClient, kTCCServiceListenEvent, kTCCServicePostEvent, kTCCServiceScreenCapture, kTCCServiceSystemPolicyAllFiles.
- The SystemPolicy AllFiles query returned rows in format service|client|auth_value|auth_reason.
- Most entries show auth_value 2 with auth_reason 4, e.g. com.anthropic.claudefordesktop, dev.warp.Warp-Stable, com.googlecode.iterm2, /opt/homebrew/Cellar/bash/5.2.37/bin/bash, /Users/davec/.pyenv/versions/3.12.9/bin/python3.12.
- Entries with auth_value 0 and auth_reason 5: com.pgmusic.Band-in-a-Box, com.todesktop.240716u3u1yy41w, com.mcneel.rhinoceros.8, com.symless.synergy.
- Other clients include HoudahSpot, Zed, Hazel, CleanMyMac-setapp, PopClip-setapp, LaunchControl, Forklift, CloudMounter, Warp-Preview, Windsurf, KnockKnock, GoogleUpdater, SetappAgent, StabilityMatrix, SoundSource, ScriptDebugger8, Xcode, Zen Browser, ollama, Obs Studio, nextcloud desktop client, and more.
- Command exited with code 0; no error output.

## Concepts
- macOS TCC
- SystemPolicyAllFiles
- Full Disk Access
- sqlite3 TCC.db
- SSH remote command

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 4 · Confidence: 1_
