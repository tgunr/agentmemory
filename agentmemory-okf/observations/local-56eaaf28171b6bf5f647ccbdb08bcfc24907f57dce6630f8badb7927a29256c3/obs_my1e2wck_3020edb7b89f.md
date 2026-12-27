---
type: Error
title: AppleScript Notes folder coercion error after failed sed edit
description: macOS sed syntax issue prevented script edit; osascript then hit type error
resource: agentmemory://observation/obs_my1e2wck_3020edb7b89f
tags: ["macOS BSD sed -i backup suffix", "AppleScript Notes automation", "type coercion error -1700", "error"]
timestamp: 2026-12-24T09:58:45.572521+00:00
source: agentmemory
session_id: local-56eaaf28171b6bf5f647ccbdb08bcfc24907f57dce6630f8badb7927a29256c3
importance: 5
confidence: 1
---
# Summary

The attempted sed replacement never applied because macOS BSD sed requires a backup extension argument after -i. Consequently the original AppleScript ran and failed in the Notes app with a type-coercion error (-1700): a folder id (x-coredata://.../ICFolder/p869) could not be converted to an integer. The script needs a corrected sed invocation (e.g. sed -i '' ...) and the folder reference handled as an object rather than coerced to integer.

## Facts
- sed -i failed on macOS: "invalid command code m" due to BSD sed requiring a backup suffix after -i
- osascript /tmp/mknote.applescript then executed the unmodified script and failed at line 70:149
- Notes error: "Can't make folder id x-coredata://5ED1DD32-8E48-4395-BFD2-240C4CDF12AA/ICFolder/p869 into type integer." (-1700)
- The AppleScript variable f held a folder id object that could not be coerced to integer when passed to make new note at folder

## Concepts
- macOS BSD sed -i backup suffix
- AppleScript Notes automation
- type coercion error -1700

## Files
- `/tmp/mknote.applescript`

_Importance: 5 · Confidence: 1_
