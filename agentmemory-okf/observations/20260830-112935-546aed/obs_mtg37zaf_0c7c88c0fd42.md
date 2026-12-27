---
type: Error
title: skill_manage write_file refused for basic-memory SKILL.md
description: post_tool_call hook, background curator write attempt
resource: agentmemory://observation/obs_mtg37zaf_0c7c88c0fd42
tags: ["skill management", "read-before-write requirement", "SKILL.md", "background curator", "error"]
timestamp: 2026-08-30T17:32:47.843348+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

A background curator attempted to write the basic-memory skill documentation via skill_manage write_file, but the operation was refused because the SKILL.md content had not been loaded in the current review turn. The system requires calling skill_view first to read the existing content before any write can proceed, enforcing a read-before-write pattern for skill file modifications.

## Facts
- Tool: skill_manage, action: write_file, skill: basic-memory
- Error: Refusing background curator write_file — current SKILL.md content not loaded in this review turn
- Required: call skill_view(name) for SKILL.md, or skill_view(name, file_path=...) for supporting file, then retry write using returned content
- _read_before_write_required: true
- No file was actually written; write was blocked before execution

## Concepts
- skill management
- read-before-write requirement
- SKILL.md
- background curator

## Files
- `basic-memory`

_Importance: 3 · Confidence: 1_
