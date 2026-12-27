---
type: CommandRun
title: Migrated kilocode path from macOS to Linux VS Code storage in two scripts
description: Ran sed replacement, grep verification, and py_compile on Hermes scripts
resource: agentmemory://observation/obs_mxu6n0hi_1a99a0fc106b
tags: ["path migration", "sed in-place edit", "Python py_compile verification", "VS Code global storage", "commandrun"]
timestamp: 2026-12-19T08:56:03.894833+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command updated the default kilocode storage path in two Hermes Python scripts from the macOS Application Support location to the Linux .config location, verified the changes with grep, and confirmed both files still compile successfully. This path migration ensures the conversation export/consolidation tools work on Linux instead of macOS.

## Facts
- Command ran in /home/davec with exit_code 0 and no errors
- sed replaced "~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code" with "~/.config/Code/User/globalStorage/kilocode.kilo-code"
- Files modified: ~/.hermes/scripts/consolidate_conversations.py and ~/.hermes/scripts/kilocode_conversation_export.py
- DEFAULT_KILO assignment confirmed at line 32 of consolidate_conversations.py and line 49 of kilocode_conversation_export.py
- python3 -m py_compile succeeded on both files, output "OK"

## Concepts
- path migration
- sed in-place edit
- Python py_compile verification
- VS Code global storage

## Files
- `/home/davec/.hermes/scripts/consolidate_conversations.py`
- `/home/davec/.hermes/scripts/kilocode_conversation_export.py`

_Importance: 5 · Confidence: 1_
