---
type: Error
title: computer_use backend unavailable during Finder capture
description: post_tool_call hook with action=capture, app=Finder, mode=som
resource: agentmemory://observation/obs_mw6nv8qs_f29dc5af0d75
tags: ["computer_use backend", "cua-driver", "backend unavailable", "error"]
timestamp: 2026-11-07T17:12:10.753552+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

The computer_use tool failed to capture the Finder application in SOM mode because the cua-driver backend session setup failed with a TaskGroup error. The system recommends installing the cua-driver binary via `hermes computer-use install` or resolving missing Python dependencies. This indicates a local environment configuration issue blocking computer control functionality.

## Facts
- Tool: computer_use
- Input: action=capture, app=Finder, mode=som
- Error: computer_use backend unavailable: cua-driver session setup failed: unhandled errors in a TaskGroup (1 sub-exception)
- Hint suggests running `hermes computer-use install` if cua-driver binary is missing
- Hint indicates missing Python dependency may require an install command shown above

## Concepts
- computer_use backend
- cua-driver
- backend unavailable

## Files
- `none`

_Importance: 5 · Confidence: 1_
