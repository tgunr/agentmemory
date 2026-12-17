---
type: Error
title: File read error: SKILL.md not found
description: Attempted to read a non-existent project skill file
resource: agentmemory://observation/obs_mwuoxvop_0a6b9382f276
tags: ["file not found", "filesystem error", "error"]
timestamp: 2026-11-24T12:48:41.641754+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to read a specific markdown file at the provided path, but the operation failed because the file does not exist. This prevents further processing of the project skills documentation.

## Facts
- Tool 'read_file' failed to locate the target file.
- Target path: /Users/davec/.hermes/skills/productivity/projects/SKILL.md

## Concepts
- file not found
- filesystem error

## Files
- `/Users/davec/.hermes/skills/productivity/projects/SKILL.md`

_Importance: 2 · Confidence: 0.9_
