---
type: CommandRun
title: remindctl --help and list Systems reminders
description: Terminal command run to inspect remindctl CLI and Systems reminder list
resource: agentmemory://observation/obs_mxma8htq_2557e2ff2597
tags: ["remindctl", "Apple Reminders CLI", "task management", "commandrun"]
timestamp: 2026-12-13T20:14:35.582736+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 3
confidence: 1
---
# Summary

Ran remindctl to view its help output and list reminders in the Systems list. The tool is a CLI for Apple Reminders with standard CRUD and management commands. The Systems list contains a mix of completed and pending tasks across several years, including system administration reminders like DKIM changes, OctoPrint checks, and Proxmox configuration updates.

## Facts
- remindctl version 0.3.7 manages Apple Reminders from the terminal
- Available commands: show, list, search, info, add, edit, complete, delete, status, authorize, doctor, export, link, open, completion
- Systems list contains 29 reminders with completion statuses, due dates, and priorities
- Notable incomplete reminders: Raise DKIM TTL on carltontc.com (2026-10-22), Check OctoPrint container when starting Prusa XL (priority=high), Compile Buster, DXF Quicklook, Fix touchguard, GCodeDebugger, Investigate Qdrant storage path, Stop logging not to syslog, gCodeGEN
- Command exit code was 0 with no errors

## Concepts
- remindctl
- Apple Reminders CLI
- task management

## Files
- `remindctl`

_Importance: 3 · Confidence: 1_
