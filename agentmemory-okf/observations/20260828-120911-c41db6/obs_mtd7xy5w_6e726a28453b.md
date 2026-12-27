---
type: CommandRun
title: Extract app names from Hermes cache spillover file
description: Python regex parsing of /Users/davec/.hermes/cache/spillover/chatcmpl-tool-88ceea6ed4d4f06d.txt
resource: agentmemory://observation/obs_mtd7xy5w_6e726a28453b
tags: ["regex extraction", "app inventory", "cache file parsing", "macOS applications", "commandrun"]
timestamp: 2026-08-28T17:21:39.377312+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Python code was executed to parse a Hermes cache/spillover text file, scanning for app entries with name, bundle_id, and PID. The Hermes-specific filter returned no matches, but the full app name extraction produced a long inventory of installed macOS applications, revealing a heavy development and AI toolchain presence.

## Facts
- Read cache file /Users/davec/.hermes/cache/spillover/chatcmpl-tool-88ceea6ed4d4f06d.txt
- Used regex to find entries with name, bundle_id, and pid fields
- Filtered for entries containing 'hermes' in name or bundle_id; no matches printed
- Dumped all app names via regex findall on "name" field
- Output shows a long list of macOS applications including iTerm2, Xcode, Chrome, Obsidian, Docker, Blender, and many developer tools

## Concepts
- regex extraction
- app inventory
- cache file parsing
- macOS applications

## Files
- `/Users/davec/.hermes/cache/spillover/chatcmpl-tool-88ceea6ed4d4f06d.txt`

_Importance: 3 · Confidence: 1_
