---
type: CommandRun
title: Checked Everlast track and macOS AMP logs
description: SSH to mini.local; inspected Music library file, Media Preferences plist, and unified log
resource: agentmemory://observation/obs_my1i3br3_f56474ba43af
tags: ["macOS Music library", "Media Preferences plist", "Apple Music AMP", "unified log", "SSH remote command", "WiFi diagnostics", "commandrun"]
timestamp: 2026-12-24T11:51:03.999053+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A remote check on mini.local found a single Everlast track and a Music Media Preferences plist, while the targeted AMP/media-services log window contained no matching media-service events. This confirms the audio file and preference GUID are present but does not show a MediaServices/AMP failure in that timeframe.

## Facts
- SSH command to mini.local completed successfully with exit code 0 and duration 1671 ms; no error_message.
- The Everlast folder contains one file: 01 Saving Grace (Theme).m4a, size 6936941 bytes, modified Apr 9 2026.
- The Media Preferences plist contains GUID C80BB8C6-79EE-ACE6-359D-56B3EEC2F9F7 and Layout Version 1.
- Unified log query for 2026-12-24 05:11:55 through 05:12:00 filtered for amp.MediaServices, amp.AMPLibrary, ampp, and AMP returned only airportd WiFi LQM-WiFi HighBand statistics at 05:11:56.722.
- The log output included airportd corewifi HighBand counters such as txAllFrm=597 and rxAmpdu=142, with no matching AMP/media-services events.

## Concepts
- macOS Music library
- Media Preferences plist
- Apple Music AMP
- unified log
- SSH remote command
- WiFi diagnostics

## Files
- `~/Music/Music/Media.localized/Music/Everlast/01 Saving Grace (Theme).m4a`
- `/Users/davec/Music/Music/Media.localized/.Media Preferences.plist`

_Importance: 3 · Confidence: 1_
