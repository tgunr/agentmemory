---
type: CommandRun
title: Query macOS TCC.db access entries on mini.local
description: SSH to mini.local and inspect TCC privacy permissions filtered for Music/SystemPolicy/Desktop/MediaLibrary services
resource: agentmemory://observation/obs_my1iu04t_46781fb0d4f9
tags: ["TCC.db", "macOS privacy permissions", "sqlite3", "SSH remote execution", "kTCCServiceAccessibility", "kTCCServiceSystemPolicyAllFiles", "commandrun"]
timestamp: 2026-12-24T12:11:48.653756+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

The agent queried the macOS TCC privacy database on the remote host mini.local to check permission grants for accessibility, system policy, screen capture, and media-related services. The filtered results showed several desktop apps with permissions but no matches for the specific Music or download/removable-system-policy services being investigated; the access table contains 224 total entries.

## Facts
- Command run remotely via SSH to mini.local using sudo -n sqlite3 against /Library/Application Support/com.apple.TCC/TCC.db, querying the access table for service, client, client_type, auth_value, auth_reason, indirect_object_identifier
- Output filtered with grep for com.apple.Music, SystemPolicyRemovable, SystemPolicyDownloads, Desktop, and MediaLibrary
- Filtered results returned TCC entries for clients including io.flot.desktop, com.anthropic.claudefordesktop, com.setapp.DesktopClient.SetappAgent, com.todesktop.240716u3u1yy41w, com.nextcloud.desktopclient, com.deepagent.desktopListener, com.parallels.desktop.appstore, ai.opencode.desktop, and ai.kilo.desktop
- Services observed included kTCCServiceAccessibility, kTCCServiceSystemPolicyAllFiles, kTCCServicePostEvent, and kTCCServiceScreenCapture; no com.apple.Music or SystemPolicyDownloads/Removable entries appeared in the filtered output
- Total rows in the TCC access table is 224
- Command exited with code 0 and no error message

## Concepts
- TCC.db
- macOS privacy permissions
- sqlite3
- SSH remote execution
- kTCCServiceAccessibility
- kTCCServiceSystemPolicyAllFiles

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 4 · Confidence: 1_
