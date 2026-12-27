---
type: CommandRun
title: Harness execution throws "useValue is not defined" during render
description: post_tool_call hook after terminal command
resource: agentmemory://observation/obs_mu9mvj2m_fa2dfdf0252c
tags: ["verification harness", "render error", "node_modules symlink", "commandrun"]
timestamp: 2026-09-20T09:48:18.376875+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A verification harness was run after symlinking the agent's node_modules into the kilo-verify directory. The harness registered one contribution but the render phase threw "useValue is not defined", indicating a missing definition or import issue despite a successful exit code.

## Facts
- Symlinked /Users/davec/.hermes/hermes-agent/node_modules to /tmp/kilo-verify/node_modules
- Executed node /tmp/kilo-verify/harness.mjs from /Users/davec/.hermes/hermes-agent
- Harness output: "registered contributions: 1" followed by "RENDER THREW: useValue is not defined"
- Command exited with code 0 and no error

## Concepts
- verification harness
- render error
- node_modules symlink

## Files
- `/tmp/kilo-verify/harness.mjs`
- `/Users/davec/.hermes/hermes-agent/node_modules`
- `/tmp/kilo-verify/node_modules`

_Importance: 5 · Confidence: 1_
