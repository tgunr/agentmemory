---
type: CommandRun
title: Inspected OpenWarp bundle script and macOS app plist
description: Terminal command in /Users/davec/Desktop/openwarp read script/bundle and OpenWarp app Info.plist
resource: agentmemory://observation/obs_mumz0l9t_6699e7accce2
tags: ["cross-platform bundling", "macOS app bundle Info.plist", "document type and uniform type identifier declarations", "Windows PowerShell bundling script", "commandrun"]
timestamp: 2026-09-29T17:49:10.188671+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

The inspection confirmed how OpenWarp packages and launches itself across macOS, Linux, and Windows, including argument handling for Windows PowerShell. The macOS app bundle metadata shows the display name and several file associations and document roles relevant to Finder and terminal integration.

## Facts
- script/bundle is a Bash launcher that dispatches by uname -s.
- Darwin runs ./script/macos/bundle with all arguments.
- Linux runs ./script/linux/bundle with all arguments.
- Windows MINGW64_NT or MSYS_NT environments run ./script/windows/bundle.ps1, converting double hyphens to single hyphens and renaming -debug to -debug_build.
- Unknown platforms print an error and exit with status 1.
- /Applications/OpenWarp.app/Contents/Info.plist reports CFBundleDisplayName as OpenWarp.
- The app declares document types for Folder as Editor, Terminal shell script as Shell, Unix Executable File as Shell, Markdown File as Editor with UTIs net.daringfireball.markdown, com.unknown.md, net.ia.markdown, and public.markdown, and Plain Text File as Editor with public.plain-text.
- The command exited with status 0.

## Concepts
- cross-platform bundling
- macOS app bundle Info.plist
- document type and uniform type identifier declarations
- Windows PowerShell bundling script

## Files
- `/Users/davec/Desktop/openwarp/script/bundle`
- `/Applications/OpenWarp.app/Contents/Info.plist`

_Importance: 3 · Confidence: 1_
