---
type: CommandRun
title: Listed macOS skills via skills_list tool
description: post_tool_call hook returned 4 skills in the macos category
resource: agentmemory://observation/obs_mu5oc9x5_a7ad22681e6c
tags: ["skills_list", "macOS skills", "Hermes scripts", "macOS process management", "commandrun"]
timestamp: 2026-09-17T15:18:14.583367+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 2
confidence: 1
---
# Summary

The skills_list tool was called to enumerate available skills in the macos category. Four macOS-specific skills were returned covering memory optimization, process control, Python process examination, and Samba mount access. These skills provide capabilities for managing macOS backend resources from Hermes/SSH contexts.

## Facts
- skills_list tool invoked with category filter "macos"
- Returned 4 skills: macos-memory-optimization, macos-process-control, python-examine, samba-mount-access
- macos-memory-optimization: quit idle GUI apps over SSH to free RAM on a Mac backend
- macos-process-control: control macOS processes and daemons from Hermes scripts
- python-examine: snapshot and classify python processes by real RSS on macOS
- samba-mount-access: use when SSH backend can't write to macOS Samba mounts
- Hint recommends skill_view(name) to see full content, tags, and linked files

## Concepts
- skills_list
- macOS skills
- Hermes scripts
- macOS process management

_Importance: 2 · Confidence: 1_
