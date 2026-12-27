---
type: FileRead
title: Viewed shell-command-patterns skill
description: Guidance on terminal hardline blocklist recovery
resource: agentmemory://observation/obs_mt7hnp95_f0f57fcf6f53
tags: ["terminal hardline blocklist", "shell scripting recovery", "write_file then bash execution", "fileread"]
timestamp: 2026-08-24T17:07:00.374966+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

Read the shell-command-patterns skill, which documents how to recover when the terminal tool rejects oversized or malformed inline commands. The reliable recovery path is to persist the script to a file under /tmp and execute it via bash, rather than retrying the inline payload.

## Facts
- Skill name: shell-command-patterns, path /Users/davec/.hermes/skills/devops/shell-command-patterns/SKILL.md
- Terminal tool has an unconditional "hardline" blocklist for oversized/malformed inline command payloads (heredocs, giant one-liners, large pipelines)
- Recovery: write the command to a file with write_file (e.g. /tmp/diag.sh), then run terminal(command="bash /tmp/diag.sh")
- Preference: write non-trivial shell sequences to /tmp/*.sh first; keep scripts under /tmp, never /var/folders
- Blocklist cannot be bypassed with --yolo, /yolo, approvals.mode=off, or cron approve mode

## Concepts
- terminal hardline blocklist
- shell scripting recovery
- write_file then bash execution

## Files
- `/Users/davec/.hermes/skills/devops/shell-command-patterns/SKILL.md`

_Importance: 3 · Confidence: 1_
