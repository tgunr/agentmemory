---
type: CommandRun
title: Samba log diagnosis reveals AFP_AfpInfo open failures on Media.localized
description: SSH to root@pve.local; searched /var/log/samba/log.mini and log.mini.old
resource: agentmemory://observation/obs_my24fe3q_717ad3ecd761
tags: ["Samba logs", "AFP_AfpInfo", "NT_STATUS", "Proxmox VE", "PVE", "commandrun"]
timestamp: 2026-12-24T22:16:18.470500+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command inspected Samba logs on pve.local for permission errors involving specific media paths. The logs show many failures opening AFP_AfpInfo extended attribute streams under media/itunes/Music/Media.localized, including The Essential_ 5th Dimension compilation, but no NT_STATUS error lines were captured. This indicates AFP fork/EA access issues on the Samba share rather than outright access-denied errors.

## Facts
- Command ran via SSH on root@pve.local, exit_code 0, duration 1570ms, no error
- Searched for Orange Air/Essential/5th Dimension/Media.localized combined with denied/error/failed/contest
- Repeated failures: synthetic_pathref: opening [media/itunes/Music/Media.localized/...:AFP_AfpInfo] failed
- Affected paths include .localized, .., .Media Preferences.plist, .m4a files, and Apple Music/Compilations/The Essential_ 5th Dimension
- Second grep for "Error opening file ... (NT_STATUS_...)" returned no matches

## Concepts
- Samba logs
- AFP_AfpInfo
- NT_STATUS
- Proxmox VE
- PVE

## Files
- `/var/log/samba/log.mini`
- `/var/log/samba/log.mini.old`

_Importance: 5 · Confidence: 1_
