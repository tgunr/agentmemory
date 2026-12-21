---
type: Search
title: Search for Apple Mail rule, plugin, and smart mailbox files
description: Filesystem search of Mail, Application Scripts, and Preferences directories
resource: agentmemory://observation/obs_mue6gnlc_fdf3b7639b0a
tags: ["Apple Mail rules", "Mail AppleScript rules", "smart mailbox", "DEVONthink integration", "macOS Library Preferences", "filesystem search", "Mail 规则脚本", "search"]
timestamp: 2026-09-23T14:07:41.421467+00:00
source: agentmemory
session_id: 20260923_090704_b595f0
importance: 4
confidence: 1
---
# Summary

The agent searched the user's Library directories for Mail-related rule, smart mailbox, plugin, and extension files. It discovered five DEVONthink-oriented Mail rule AppleScripts in Application Scripts/com.apple.mail, but no smart mailbox plist data in ~/Library/Mail surfaced in the output. Preferences matches were noise from system settings extensions and SmartGit.

## Facts
- Command: find ~/Library/Mail, ~/Library/Application Scripts/com.apple.mail, ~/Library/Preferences -maxdepth 4 with -iname filters for *rule*, *smart*, *plugin*, *extension*, *mailbox*; exit code 0
- Found 5 Apple Mail rule AppleScripts in /Users/davec/Library/Application Scripts/com.apple.mail/: "Mail Rule - Add messages to DEVONthink.scpt", "Mail Rule - File messages & attachments hierarchically.scpt", "Mail Rule - Add attachments to DEVONthink.scpt", "Mail Rule - File messages & attachments.scpt", "Mail Rule - Add links to DEVONthink.scpt"
- No smart mailbox plist files were found under ~/Library/Mail (results truncated at head -120 shows no Mail matches)
- Only Preferences matches were unrelated system settings extension plists plus SmartGit files
- Other matches: /Users/davec/Library/Preferences/com.syntevo.smartgit.plist, /Users/davec/Library/Preferences/SmartGit/{smartgit.vmoptions,23.1/smartgit.properties,24.1/smartgit.properties}, MusicBrainz Picard plugins dir
- User home directory path: /Users/davec

## Concepts
- Apple Mail rules
- Mail AppleScript rules
- smart mailbox
- DEVONthink integration
- macOS Library Preferences
- filesystem search
- Mail 规则脚本

## Files
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - Add messages to DEVONthink.scpt`
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - File messages & attachments hierarchically.scpt`
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - Add attachments to DEVONthink.scpt`
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - File messages & attachments.scpt`
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - Add links to DEVONthink.scpt`
- `/Users/davec/Library/Preferences/com.syntevo.smartgit.plist`

_Importance: 4 · Confidence: 1_
