---
type: discovery
title: Viewed session-librarian skill definition
description: post_tool_call hook, skill_view tool, name=session-librarian
resource: agentmemory://observation/obs_muuwzqi6_520e84f42a5f
tags: ["Session library management", "session_search FTS5", "hermes sessions CLI", "Plan-before-act mutation safety", "Parallel workstreams delegate_task", "discovery"]
timestamp: 2026-10-05T07:14:40.491334+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

The agent retrieved the session-librarian skill definition via skill_view. The skill defines a conversational workflow for managing a user's session library, including finding sessions by topic, summarizing decisions, renaming, archiving, and pruning. It emphasizes a mandatory plan-before-act step for any mutation, prefers soft-delete archive over destructive removal, and supports parallel investigation via delegate_task.

## Facts
- Skill name: session-librarian, version 1.0.0, author: Hermes Agent + Teknium, license: MIT
- Description: Organize sessions by prompt: find, rename, archive, prune
- Tags: Sessions, Organization, Cleanup, Library, Productivity; category: productivity
- Related skill: weekly-review-planning; platforms: linux, macos, windows
- Uses session_search (FTS5 over message store) and hermes sessions CLI: list, stats, rename, archive, delete, prune, export
- Procedure: Discover → Summarize → Plan (mandatory before mutations) → Act → Report
- Safety rules: prefer reversible archive over delete/prune; require --dry-run then --yes for destructive commands; offer export before deleting meaningful content
- Parallel workstreams use delegate_task with one task per workstream, not driving live sessions

## Concepts
- Session library management
- session_search FTS5
- hermes sessions CLI
- Plan-before-act mutation safety
- Parallel workstreams delegate_task

_Importance: 4 · Confidence: 1_
