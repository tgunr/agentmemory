---
type: CommandRun
title: Search discovered agentmemory configuration in Kilo editor config
description: Python terminal via hermes_tools searched ~/.config and ~/Library/Application Support for agentmemory-wrapper
resource: agentmemory://observation/obs_mxvy9qlt_c92b0ab430c9
tags: ["agentmemory", "Kilo editor configuration", "shell wrapper hooks", "memory database", "commandrun"]
timestamp: 2026-12-20T14:37:19.985065+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A terminal search for agentmemory-wrapper in the user's config directories discovered active agentmemory integration inside the Kilo editor's kilo.jsonc configuration, including the wrapper script path and multiple memory-related tool definitions, plus a separate basic-memory database file. This reveals how agentmemory hooks are wired into the editor environment.

## Facts
- grep found agentmemory-wrapper references in /Users/davec/.config/kilo/kilo.jsonc.bak-aux-20260927
- agentmemory-wrapper.sh path: /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh
- Multiple kilo.jsonc backup files exist under /Users/davec/.config/kilo/
- /Users/davec/.config/basic-memory/memory.db was found
- Kilo Desktop directory exists in ~/Library/Application Support/
- Agentmemory config keys include agentmemory_memory_smart_search, memory_save, memory_recall, memory_lesson_save, memory_lesson_recall, memory_profile, memory_sessions, memory_audit

## Concepts
- agentmemory
- Kilo editor configuration
- shell wrapper hooks
- memory database

## Files
- `/Users/davec/.config/kilo/kilo.jsonc.bak-aux-20260927`
- `/Users/davec/.config/kilo/kilo.jsonc`
- `/Users/davec/.config/basic-memory/memory.db`
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`

_Importance: 5 · Confidence: 1_
