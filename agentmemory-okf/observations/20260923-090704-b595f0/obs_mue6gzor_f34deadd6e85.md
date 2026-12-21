---
type: CommandRun
title: Enumerated macOS Mail app extension and bundle directories
description: Terminal find command searched Mail plugins, mail bundles, and Mail support folders
resource: agentmemory://observation/obs_mue6gzor_f34deadd6e85
tags: ["macOS Mail", "Mail app extension", ".appex bundle", "mail bundle", ".lproj localization", "filesystem directory enumeration", "commandrun"]
timestamp: 2026-09-23T14:07:57.095242+00:00
source: agentmemory
session_id: 20260923_090704_b595f0
importance: 3
confidence: 1
---
# Summary

A terminal find command was used to map Mail-related app extensions and mail bundle locations on macOS. The result began with Apple's MailStorageManagement app extension and its localized resources, then hit the 120-entry output limit. This establishes likely Mail component locations for further inspection but does not read file contents.

## Facts
- Command searched /System/Applications/Mail.app/Contents/PlugIns, /Library/Mail/Bundles, ~/Library/Mail/Bundles, and ~/Library/Application Support/Mail for directories with -maxdepth 4.
- Output was limited to the first 120 directory entries, and standard error was suppressed.
- First observed component was /System/Applications/Mail.app/Contents/PlugIns/MailStorageManagement.appex, containing Contents/_CodeSignature, Contents/MacOS, and Contents/Resources.
- MailStorageManagement.appex/Contents/Resources contains localized .lproj directories including ko.lproj, ja.lproj, zh_CN.lproj, zh_TW.lproj, and en.lproj, among many others; the output was truncated before the complete list.

## Concepts
- macOS Mail
- Mail app extension
- .appex bundle
- mail bundle
- .lproj localization
- filesystem directory enumeration

## Files
- `/System/Applications/Mail.app/Contents/PlugIns/MailStorageManagement.appex`
- `/System/Applications/Mail.app/Contents/PlugIns/MailStorageManagement.appex/Contents/Resources`

_Importance: 3 · Confidence: 1_
