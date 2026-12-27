---
type: Error
title: Memory add batch rejected: over 4,096 char limit
description: post_tool_call hook on memory tool
resource: agentmemory://observation/obs_mug0hsds_b0a87449d2ff
tags: ["memory limit", "TCC", "sshd-session", "OpenWarp", "Hermes agent", "all-or-nothing batch", "error"]
timestamp: 2026-09-24T20:56:08.943289+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

The memory tool rejected a batch of 5 add operations because the resulting memory would exceed the 4,096 character limit (4,521/4,096). The batch is all-or-nothing, so none of the OpenWarp/Hermes facts were stored. The user needs to remove or shorten entries before retrying.

## Facts
- Attempted to add 5 facts about OpenWarp and Hermes agent to memory in a single all-or-nothing batch
- Batch would have brought memory to 4,521/4,096 chars, exceeding the limit; no operations were applied
- Current memory usage was 3,986/4,096 chars before the failed batch
- OpenWarp source is at ~/Desktop/openwarp/ but TCC blocks access via sshd-session
- OpenWarp.app binary is at /Applications/OpenWarp.app/Contents/MacOS/warp-oss; symlink /Applications/openwarp points to it
- sshd-session requires a fresh SSH connection (new Hermes session) to pick up TCC grants
- ~/.hermes/hermes-agent/ is the Hermes Agent codebase, not OpenWarp

## Concepts
- memory limit
- TCC
- sshd-session
- OpenWarp
- Hermes agent
- all-or-nothing batch

## Files
- `~/Desktop/openwarp/`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`
- `/Applications/openwarp`
- `~/.hermes/hermes-agent/`

_Importance: 4 · Confidence: 1_
