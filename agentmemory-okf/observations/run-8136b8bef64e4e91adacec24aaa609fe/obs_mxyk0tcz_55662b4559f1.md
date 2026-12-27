---
type: discovery
title: PopClip extension: installed v1 (bash) vs downloaded v2 (JS) format mismatch
description: Inspected installed extension and downloaded Hermes.popclipext.zip over SSH
resource: agentmemory://observation/obs_mxyk0tcz_55662b4559f1
tags: ["PopClip extension v1 vs v2 format", "Config.plist schema migration", "JavaScript-based PopClip extension", "discovery"]
timestamp: 2026-12-22T10:21:47.555425+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 6
confidence: 1
---
# Summary

SSH inspection revealed the installed PopClip extension uses the legacy v1 format (bash shell script, "Ask Hermes" name, software version 4151) while the downloaded Hermes.popclipext.zip contains a newer v2 JavaScript-based bundle with a different identifier (com.davec.popclip.hermes), popclipVersion 5992, and network entitlements. This indicates a format/identifier mismatch between what's installed and the new bundle.

## Facts
- Installed extension path: ~/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext
- Installed Config.plist uses v1 format: "Extension Name" = "Ask Hermes", identifier com.hermes.popclip.extension.ask-hermes, Required Software Version 4151, /bin/bash Shell Script action
- Downloaded zip ~/Downloads/Hermes.popclipext.zip (16062 bytes, Dec 19) contains Hermes.popclipext/ with hermes.js, lib/hermes-client.js, Config.plist, README.md
- New bundle Config.plist uses v2 format: keys "name"="Hermes", "identifier"=com.davec.popclip.hermes, popclipVersion 5992, macosVersion 13.5, entitlements [network], JS-based with options array
- Installed extension is old v1 bash-based; downloaded bundle is new v2 JavaScript-based with different identifier and naming

## Concepts
- PopClip extension v1 vs v2 format
- Config.plist schema migration
- JavaScript-based PopClip extension

## Files
- `~/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext/Config.plist`
- `~/Downloads/Hermes.popclipext.zip`
- `/home/davec/.hermes/kanban/attachments/t_025d5325/Hermes.popclipext.zip`

_Importance: 6 · Confidence: 1_
