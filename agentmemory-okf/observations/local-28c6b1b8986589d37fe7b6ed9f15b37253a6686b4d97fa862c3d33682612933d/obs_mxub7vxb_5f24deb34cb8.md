---
type: Search
title: Web search: PopClip extension Config.json options and environment variables
description: Documentation for PopClip shell script extensions
resource: agentmemory://observation/obs_mxub7vxb_5f24deb34cb8
tags: ["PopClip extension", "Config.json", "shell script environment variables", "POPCLIP_TEXT", "POPCLIP_OPTION", "search"]
timestamp: 2026-12-19T11:04:16.223659+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

A web search returned documentation for PopClip extensions covering Config file structure, shell script action types, environment variables (POPCLIP_TEXT, POPCLIP_OPTION_*), and testing procedures. The results confirm how to pass selected text and user-configured options to shell scripts.

## Facts
- PopClip extension requires a Config file (Config.json/Config.yaml/Config.plist) in a .popclipext directory
- Shell scripts access selected text via $POPCLIP_TEXT environment variable
- Options defined in Config produce POPCLIP_OPTION_* env vars (uppercase), one per option identifier
- Boolean options yield string values "0" or "1" in POPCLIP_OPTION_* variables
- Shell script file is passed as parameter to /bin/sh and must exist in extension package
- Scripts can be tested from command line by exporting POPCLIP_TEXT and POPCLIP_OPTION_* variables
- Other script fields available include {popclip text} for AppleScript

## Concepts
- PopClip extension
- Config.json
- shell script environment variables
- POPCLIP_TEXT
- POPCLIP_OPTION

_Importance: 4 · Confidence: 1_
