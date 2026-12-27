---
type: CommandRun
title: Patch transferred to pro.local and apply-check passed
description: Hermes agent working tree diff was copied to the remote host and validated
resource: agentmemory://observation/obs_mvulan76_a891e2c6a8f5
tags: ["git diff patch", "scp remote transfer", "ssh remote execution", "git apply --check", "commandrun"]
timestamp: 2026-10-30T06:26:56.367575+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

The agent created a patch of local changes in the Hermes agent repository, moved it to the pro.local host, and verified that it applies cleanly without modifying files. This confirms the patch is ready for the next deployment or application step.

## Facts
- Generated a patch from git diff in ~/.hermes/hermes-agent and saved it to /tmp/hermes-move-to-profile.patch
- The patch contains 625 lines
- Copied the patch to pro.local:/tmp/ with scp -q
- Ran git apply --check remotely and received APPLY_CHECK_OK with exit code 0

## Concepts
- git diff patch
- scp remote transfer
- ssh remote execution
- git apply --check

## Files
- `/tmp/hermes-move-to-profile.patch`

_Importance: 5 · Confidence: 1_
