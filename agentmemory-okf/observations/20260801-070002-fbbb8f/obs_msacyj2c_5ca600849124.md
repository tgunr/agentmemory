---
type: Error
title: read_file denied by background review hook
description: Non-whitelisted tool blocked during post_tool_call background review
resource: agentmemory://observation/obs_msacyj2c_5ca600849124
tags: ["tool allowlist / whitelist restriction", "post_tool_call hook", "background review permissions", "memory/skill tools only", "error"]
timestamp: 2026-08-01T12:39:03.677342+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

The agent tried to read lines 300-320 of workspace-groups.ts but the post_tool_call hook's background review blocked the read_file tool as non-whitelisted, permitting only memory/skill tools. This indicates background review runs under a restricted tool allowlist, so file inspection cannot happen there and must occur in the main agent context.

## Facts
- Attempted read_file on /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts with limit 20 and offset 300
- Call was rejected: "Background review denied non-whitelisted tool: read_file. Only memory/skill tools are allowed."
- No file content was returned; the read never executed
- The restriction applies to a background review context, where only memory and skill tools are permitted

## Concepts
- tool allowlist / whitelist restriction
- post_tool_call hook
- background review permissions
- memory/skill tools only

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 4 · Confidence: 1_
