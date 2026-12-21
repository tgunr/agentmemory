---
type: CommandRun
title: Terminal lists Desktop and iCloud Drive contents
description: macOS filesystem exploration via ls and readlink
resource: agentmemory://observation/obs_mxvzi3o8_a63f7890320d
tags: ["macOS filesystem", "iCloud Drive", "terminal command", "directory listing", "commandrun"]
timestamp: 2026-12-20T15:11:49.784892+00:00
source: agentmemory
session_id: local-829da3ef9de6eea9508d3d2794d11102dd30bc133a7005c0b87636682294d9ba
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to inspect the macOS Desktop directory permissions and list iCloud Drive (Mobile Documents) contents. The command succeeded, confirming Desktop ownership by user davec and surfacing both local files and synced iCloud items such as PDFs and application folders.

## Facts
- Executed command: ls -ld ~/Desktop; ls ~/Library/Mobile\ Documents/com~apple~CloudDocs/ 2>/dev/null | head -20; echo "---"; readlink ~/Desktop
- Tool: terminal, exit code: 0, duration: 1165ms, status: ok
- Desktop path: /Users/davec/Desktop, permissions drwx------@, owner davec:staff, size 2400, modified Dec 19 12:01
- iCloud Drive contains items including PDFs and folders: Audio, Audiobooks, Books, Desktop, Documents, Downloads, Fonts, Fusion, GCodeGen, etc.
- readlink ~/Desktop produced no visible output after the --- separator

## Concepts
- macOS filesystem
- iCloud Drive
- terminal command
- directory listing

## Files
- `/Users/davec/Desktop`
- `~/Library/Mobile Documents/com~apple~CloudDocs/`

_Importance: 3 · Confidence: 1_
