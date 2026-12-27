---
type: CommandRun
title: Git tag fetch command timed out after 180s
description: Ran in /Volumes/AI/agentmemory with exit code 124
resource: agentmemory://observation/obs_mwteth6y_4fcc8b2a4f98
tags: ["git tags", "command timeout", "exit code 124", "commandrun"]
timestamp: 2026-11-23T15:17:33.894846+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A git tag fetch and version-sorted tag listing command timed out after 180 seconds in /Volumes/AI/agentmemory, returning exit code 124. The system suggests increasing the foreground timeout limit to 600s or running the command in the background with notification on completion.

## Facts
- Command: cd /Volumes/AI/agentmemory && git fetch --tags 2>&1 | tail -5; echo "---all tags---"; git tag | sort -V | tail -10
- Exit code: 124 (command timed out)
- Timeout duration: 180 seconds
- Hint: Raise timeout up to 600s foreground or use background=true with notify_on_complete=true

## Concepts
- git tags
- command timeout
- exit code 124

## Files
- `/Volumes/AI/agentmemory`

_Importance: 3 · Confidence: 1_
