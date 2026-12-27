---
type: CommandRun
title: Inspected macOS user launchd domain gui/501
description: Ran launchctl print gui/$(id -u) to view login session services
resource: agentmemory://observation/obs_mto9uccj_7ef3b8d170b4
tags: ["macOS launchd", "launchctl", "XQuartz", "macOS user session", "commandrun"]
timestamp: 2026-09-05T11:00:18.305147+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 2
confidence: 1
---
# Summary

The terminal command printed the per-user launchd domain for UID 501, showing the Aqua login session, environment variables (including XQuartz DISPLAY and SSH agent socket), and running system/user services. This provides a snapshot of the user's launchd-managed processes and session context on macOS.

## Facts
- User UID is 501; launchd domain gui/501 is type login with handle 100002
- Creator is loginwindow[182] with euid 0; session is Aqua; security context uid=501 asid=100002
- Environment includes DISPLAY=/var/run/com.apple.launchd.oyRrmRw2Dc/org.xquartz:0 and SSH_AUTH_SOCK
- Active count 521, service count 520, active service count 285; bringup time 96 ms
- Notable services include homebrew.mxcl.selenium-server, com.apple.assistantd, com.apple.chronod, com.apple.syncdefaultsd

## Concepts
- macOS launchd
- launchctl
- XQuartz
- macOS user session

## Files
- `/dev/null`

_Importance: 2 · Confidence: 1_
