---
type: CommandRun
title: Find command located Apple Mail files
description: Searched /tmp, ~/Library, ~/bin, ~/scripts for mail-related files
resource: agentmemory://observation/obs_mue6g9xs_bb43797975f4
tags: ["file system search", "Apple Mail configuration", "email client", "commandrun"]
timestamp: 2026-09-23T14:07:23.724978+00:00
source: agentmemory
session_id: 20260923_090704_b595f0
importance: 3
confidence: 1
---
# Summary

A terminal find command searched common locations for mail/email-related files and returned 14 results, primarily Apple Mail configuration files, crash logs, application scripts, and a private emails database. The results reveal the user relies on Apple Mail with DEVONthink integration scripts for message and attachment management.

## Facts
- Command: find /tmp ~/Library ~/bin ~/scripts -maxdepth 3 -type f -iname '*mail*' -o -iname '*imap*' -o -iname '*email*' -o -iname '*msg*' 2>/dev/null | head -50
- Exit code: 0, no errors
- User home directory: /Users/davec
- Found Apple Mail preferences: com.apple.mail-shared.plist, group.com.apple.mail.plist, com.apple.icloudmailagent.plist
- Found crash reporter plists for Mail and maild services
- Found privateEmails.db at /Users/davec/Library/Application Support/com.apple.akd/privateEmails.db
- Found Mail application scripts including DEVONthink integration rules for filing messages and attachments

## Concepts
- file system search
- Apple Mail configuration
- email client

## Files
- `/Users/davec/Library/Application Support/com.apple.akd/privateEmails.db`
- `/Users/davec/Library/Preferences/com.apple.mail-shared.plist`
- `/Users/davec/Library/Preferences/group.com.apple.mail.plist`
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - File messages & attachments hierarchically.scpt`

_Importance: 3 · Confidence: 1_
