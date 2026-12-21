---
type: CommandRun
title: DXF Quick Look plugin test via Finder automation
description: Terminal command enabling DXFQuickLook2 plugin and previewing 1.dxf
resource: agentmemory://observation/obs_mw6oxi8e_e43a025d5c1e
tags: ["Quick Look plugin", "pluginkit", "AppleScript Finder automation", "DXF file preview", "macOS unified logging", "assertion failure", "commandrun"]
timestamp: 2026-11-07T17:41:55.979591+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

The terminal command tested the DXFQuickLook2 Quick Look plugin by enabling it, disabling a competing plugin, automating Finder to select a DXF file on the Desktop and press space to open Quick Look, then capturing a screenshot and system logs. The DXFPreview process launched but encountered an assertion failure, and the log config command to enable private data mode failed due to invalid mode syntax.

## Facts
- sudo log config --mode "private_data:on" failed with "Invalid Modes 'private_data:on'"
- Enabled Quick Look plugin com.davec.DXFQuickLook2.Preview via pluginkit -e use
- Ignored plugin com.atomicgeese.makerlook.Preview via pluginkit -e ignore
- Killed existing DXFPreview process with killall -9
- AppleScript activated Finder, set window "qt" target to /Users/davec/Desktop, selected file /Users/davec/Desktop/1.dxf, and pressed space key (key code 49) to trigger Quick Look
- Screenshot captured to /tmp/shot_ql.png after an 8-second delay
- DXFPreview process (PID 26067) launched, loaded preferences from CFPrefsD, established XPC connections, and used NSDarkAquaAppearance
- DXFPreview process hit an assertion failure in [REDACTED] at end of log capture

## Concepts
- Quick Look plugin
- pluginkit
- AppleScript Finder automation
- DXF file preview
- macOS unified logging
- assertion failure

## Files
- `/tmp/shot_ql.png`
- `/Users/davec/Desktop/1.dxf`

_Importance: 5 · Confidence: 1_
