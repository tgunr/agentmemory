---
type: CommandRun
title: Checked PopClip extensions on pro.local and mini.local
description: SSH inventory of installed PopClip extensions and process status
resource: agentmemory://observation/obs_mxyjzb3m_7f79bbd3dec1
tags: ["PopClip extensions", "macOS remote SSH inventory", "commandrun"]
timestamp: 2026-12-22T10:20:37.234959+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

The SSH check inventoried PopClip extensions on both Macs. mini.local is actively running PopClip from Setapp, while pro.local's extension inventory was returned without a visible PopClip process entry.

## Facts
- pro.local lists 7 installed PopClip extensions: iconify, select-all, HoudahSpot, raycast, chatgpt-app, ask-perplexity, run-my-shortcut
- mini.local lists 6 installed PopClip extensions: devonthink3, perplexity-app, devdocs, rtc, ask-hermes, notes
- mini.local has PopClip running from /Applications/Setapp/PopClip.app
- pro.local showed no PopClip process in the pgrep output
- Both hosts have Extensions.plist under ~/Library/Application Support/PopClip/

## Concepts
- PopClip extensions
- macOS remote SSH inventory

_Importance: 4 · Confidence: 1_
