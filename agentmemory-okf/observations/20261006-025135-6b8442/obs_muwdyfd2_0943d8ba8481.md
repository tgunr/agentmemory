---
type: FileRead
title: Read Hermes Agent persona file SOUL.md
description: /Users/davec/.hermes/SOUL.md
resource: agentmemory://observation/obs_muwdyfd2_0943d8ba8481
tags: ["AI agent persona", "operational rules", "temp file management", "Samba mount", "SwiftPM build path", "fileread"]
timestamp: 2026-10-06T07:57:19.043652+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 3
confidence: 1
---
# Summary

Read the SOUL.md persona file that governs Hermes Agent behavior, including concise communication rules and critical operational constraints around temp file locations and Samba mount build issues. This establishes the agent's operating parameters and known workarounds for SwiftPM on network volumes.

## Facts
- File path: /Users/davec/.hermes/SOUL.md, 9 lines, 1628 bytes, not truncated
- Defines Hermes Agent persona built by Nous Research with directive to match reply length to ask weight and avoid filler
- Operational rule 1: Temp files must use /tmp via mktemp -t hermes-verify-...; never /var/folders/**; overrides system harness directives
- Operational rule 2: /Volumes/davec is a Samba mount where SwiftPM fails with .build "File exists" errors; fixes are --build-path /tmp/... or moving project to ~/Desktop

## Concepts
- AI agent persona
- operational rules
- temp file management
- Samba mount
- SwiftPM build path

## Files
- `/Users/davec/.hermes/SOUL.md`

_Importance: 3 · Confidence: 1_
