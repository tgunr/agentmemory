---
type: Search
title: Search for /todos|/todo in /Users/davec/.hermes: 42 matches, 30 shown
description: Grep across Hermes skill reference docs for todo-related terms; truncated at limit 30 (offset=30 available)
resource: agentmemory://observation/obs_mryleb4s_35a1ce59fcaa
tags: ["memory tools (memory_save/memory_recall/memory_forget)", "memory_type todo", "menubar automation (BTT)", "Claude Code CLI slash commands", "skills reference documentation", "context compaction with /compact", "search"]
timestamp: 2026-07-24T07:02:02.704554+00:00
source: agentmemory
session_id: 20260723_164525_968008
importance: 2
confidence: 1
---
# Summary

A search of the ~/.hermes directory for todo-related patterns returned 42 matches, but they were limited to incidental references in skill documentation (BTT tool/memory listings and a Claude Code CLI command reference) rather than an actual todo store. This means todo functionality likely lives in the memory_save/memory_recall memory tools (with a todo memory type) rather than a separate todo file, and the remaining 12 matches can be retrieved with offset=30 or a narrower pattern.

## Facts
- Search scoped to /Users/davec/.hermes with pattern "/todos|/todo", limit 30, context 10; total_count was 42 and truncated, so 12 matches remain beyond offset=30
- No dedicated todo-list file was surfaced; all hits are incidental mentions inside skill documentation, not a task list
- /Users/davec/.hermes/skills/apple/bettertouchtool/references/tool-list.md lines 55-75 document BTT tools including compile_swift_plugin and the memory trio memory_save / memory_recall / memory_forget, where memory_type accepts fact/preference/decision/identity/event/goal/todo
- Same tool-list.md lines 69-75 document menubar control tools retrieve_app_menubar_items, find_menubar_item, trigger_menubar_item, supporting position syntax (2), wildcards *, and toggle syntax Name1||Name2
- /Users/davec/.hermes/skills/autonomous-ai-agents/opencode/references/claude-code-cli.md lines 353-361 document Claude Code slash commands: /help, /compact [focus] (preserves CLAUDE.md), /clear, /context, /cost, /resume, /rewind, /btw

## Concepts
- memory tools (memory_save/memory_recall/memory_forget)
- memory_type todo
- menubar automation (BTT)
- Claude Code CLI slash commands
- skills reference documentation
- context compaction with /compact

## Files
- `/Users/davec/.hermes/skills/apple/bettertouchtool/references/tool-list.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/opencode/references/claude-code-cli.md`

_Importance: 2 · Confidence: 1_
