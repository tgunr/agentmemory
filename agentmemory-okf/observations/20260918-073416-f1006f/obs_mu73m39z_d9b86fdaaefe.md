---
type: FileRead
title: macOS MCP sandbox troubleshooting skill (lines 110-135)
description: Extracted operational gotchas from SKILL.md
resource: agentmemory://observation/obs_mu73m39z_d9b86fdaaefe
tags: ["TCC macOS sandbox", "MCP server troubleshooting", "agentmemory integration", "EPERM volume access", "fileread"]
timestamp: 2026-09-18T15:13:32.948548+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

Read lines 110-135 of the macOS MCP sandbox troubleshooting skill to review documented gotchas. The section covers TCC-blocked volume behavior, symlinked path pitfalls, agentmemory false positives, and an outdated sibling skill reference.

## Facts
- `ls` succeeds but `open()` fails on TCC-blocked volumes; always test with the actual spawned binary.
- Symlinked paths /Users/davec/AI/... and /Users/davec/MCP/... resolve to /Volumes/AI; repoint to a real /Users/davec/... path.
- Do not `cp` from a blocked volume as the agent (EPERM); have the user move it via Finder or their own Terminal.
- A burst of "Connection closed" across servers sharing a volume is usually one environmental cause, not N bugs.
- `hermes memory status` "agentmemory missing" is a known false positive; no Python MemoryProvider module by design; integration runs via observer plugin + MCP bridge.
- Outdated sibling skill autonomous-ai-agents/agentmemory-hermes-integration §6 documents the dead Kilo wrapper path and omits the dist/standalone.mjs bridge + TCC relocation; user-owned, patch via `hermes curator adopt agentmemory-hermes-integration`.

## Concepts
- TCC macOS sandbox
- MCP server troubleshooting
- agentmemory integration
- EPERM volume access

## Files
- `~/.hermes/skills/mcp/macos-mcp-sandbox-troubleshooting/SKILL.md`

_Importance: 6 · Confidence: 1_
