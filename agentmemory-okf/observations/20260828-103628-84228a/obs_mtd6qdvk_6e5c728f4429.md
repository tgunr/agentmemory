---
type: CommandRun
title: npm run dist:mac failed but exit code masked as 0
description: post_tool_call hook, session proc_755ef81b16c9
resource: agentmemory://observation/obs_mtd6qdvk_6e5c728f4429
tags: ["npm build failure", "exit code masking", "shell pipeline", "commandrun"]
timestamp: 2026-08-28T16:47:46.876455+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A post_tool_call observation recorded completion of a process that attempted to build the hermes desktop app for macOS via npm run dist:mac. The npm build failed with error code 1 in the hermes@0.17.0 workspace, but the shell command piped npm output through tail and then ran echo $?, so the reported exit_code was 0. This masks build failures as successes and could hide CI/CD problems.

## Facts
- Command executed: cd "$HOME/.hermes/hermes-agent/apps/desktop" && npm run dist:mac 2&>1 | tail -n 6; echo "EXIT=$?"
- npm error code 1 in workspace hermes@0.17.0 at /Users/davec/.hermes/hermes-agent/apps/desktop
- npm failed during command: npm run build && npm run builder -- --mac
- Reported exit_code was 0 because echo $? after the pipeline captured echo's status, not npm's
- Process completed with status exited within the 180 second timeout

## Concepts
- npm build failure
- exit code masking
- shell pipeline

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
