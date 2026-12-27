---
type: CommandRun
title: SSH permission test on Plex media directories
description: Executed on pve.local to verify davec write access with setgid and xattr
resource: agentmemory://observation/obs_my21q1h3_4ae44bb8ce73
tags: ["Linux file permissions", "setgid directory", "extended attributes (xattr)", "Plex media server", "SSH command execution", "commandrun"]
timestamp: 2026-12-24T21:00:36.471488+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A permission test was executed over SSH to verify that user davec could write to Plex-owned directories with setgid bit (2775) and an extended attribute (user.protected="true"). Both directories allowed writes with 2775, but removing the setgid bit (755) denied write access. The test directory was cleaned up afterward. This validates Plex media server write permission behavior under different permission modes.

## Facts
- SSH command ran as root on pve.local with exit code 0 and no error
- Created /alpha/media/itunes/.hermes_test/d1 and d2 owned by plex:plex with chmod 2775
- Set extended attribute user.protected="true" on d2 via setfattr
- User davec successfully touched files in both d1 (OK1) and d2 (OK2) with 2775 permissions
- After chmod 755 on d1, user davec could not write to d1 (permission denied)
- Test directory .hermes_test was removed with rm -rf after testing
- /tmp is tmpfs with 2% usage (105326168 of 107215220 KB available)
- Command was flagged for delete in root path and auto-approved by smart approval

## Concepts
- Linux file permissions
- setgid directory
- extended attributes (xattr)
- Plex media server
- SSH command execution

## Files
- `/alpha/media/itunes/.hermes_test/d1`
- `/alpha/media/itunes/.hermes_test/d2`

_Importance: 5 · Confidence: 1_
