---
type: CommandRun
title: Verified pinned Ruff 0.15.22 via temporary uvx shim
description: post_tool_call terminal command in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mwhvnf1b_496bdfbcb465
tags: ["Ruff", "uvx", "version pinning", "code health", "commandrun"]
timestamp: 2026-11-15T13:35:30.432890+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 4
confidence: 1
---
# Summary

The terminal command read the repository's pinned Ruff version, created a temporary executable shim to invoke that exact version via uvx, and checked the resulting binary. The check succeeded with Ruff 0.15.22, confirming the pinned toolchain is usable from the current environment.

## Facts
- Pinned Ruff version resolved from scripts.code_health.ruff_runner.pinned_version as 0.15.22
- Created executable /tmp/hermes-verify-ruffbin/ruff shim that runs uvx ruff@0.15.22
- ruff --version returned ruff 0.15.22 and command exit code was 0 within 180 second timeout

## Concepts
- Ruff
- uvx
- version pinning
- code health

## Files
- `/tmp/hermes-verify-ruffbin/ruff`

_Importance: 4 · Confidence: 1_
