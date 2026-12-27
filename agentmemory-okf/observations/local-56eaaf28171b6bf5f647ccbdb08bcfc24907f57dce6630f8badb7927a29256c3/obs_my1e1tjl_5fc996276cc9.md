---
type: CommandRun
title: List Apple Notes folders via osascript
description: macOS Notes app folder enumeration
resource: agentmemory://observation/obs_my1e1tjl_5fc996276cc9
tags: ["Apple Notes", "osascript", "macOS automation", "commandrun"]
timestamp: 2026-12-24T09:57:55.281379+00:00
source: agentmemory
session_id: local-56eaaf28171b6bf5f647ccbdb08bcfc24907f57dce6630f8badb7927a29256c3
importance: 2
confidence: 1
---
# Summary

Enumerated all folders in the user's Apple Notes app via AppleScript. The Notes library is organized by year, topic, and project, with some duplicate folder names and dedicated folders for credentials (API Keys, Passwords, Keys, Serials).

## Facts
- Command: osascript -e 'tell application "Notes" to get name of every folder'
- Exit code 0, no error; completed in 2175 ms
- Folders returned: 2005, 2012, 2013, 2016, 2017, 2018, 3D, AI, AM Notes, API Keys, ARM, BB-63, Brewing, Businesses, Cards, CC, Checklists, CNC, Code, CTC, Daily, DMC2, Docs, Electronics, Equipment, Factor, Fishing, Government, Ham, Hardware, House, Ideas, Ideas, Info, Keys, Lake House, Laser, Legal, Legal, LLDB, LLDB Init, Maslow, Medical, Medical, Moving, Notes, Notes, Notes, OMR, Passwords, Personal, Pix, Playnet, Polymicro, Prints, Projects, Properties, PVE, Quick Notes, Ranch, Receipts, Receipts, Recent 3 months, Recipes, Recipies, Reference, Serials, Serials, Shopping, Snapmaker, Software, Stories, Swift, Systems, Texas, UV, VA, Vehicles, Warranty, Windows, Woodwork, Workshop, ZFS Boot
- Several duplicate folder names exist (Ideas, Legal, Medical, Notes, Receipts, Serials)

## Concepts
- Apple Notes
- osascript
- macOS automation

_Importance: 2 · Confidence: 1_
