---
type: CommandRun
title: Terminal SSH command blocked: no approval channel available
description: post_tool_call hook output showing blocked execution
resource: agentmemory://observation/obs_mx97vjm6_867a7bd46a86
tags: ["terminal command execution", "SSH remote execution", "approval channel / gateway turn", "bloqueo por canal de aprobación", "commandrun"]
timestamp: 2026-12-04T16:47:31.854742+00:00
source: agentmemory
session_id: 20261204_104002_9430c4
importance: 4
confidence: 1
---
# Summary

A terminal SSH command targeting root@10.1.2.1 was blocked because the approval/gateway turn that delivers approval prompts had already ended. The command did not execute, and no user prompt could be answered from this context. The system explicitly instructs not to retry or rephrase, but to run it from an interactive turn instead.

## Facts
- Tool: terminal; command attempted: ssh root@10.1.2.1 'rm -f /root/gallery-preview-candidate.php; php -l /alpha/sites/cc/designs/index.php; ls -l /root/gallery-backups/index.php.20261204-104225'
- Timeout: 20 seconds; duration_ms: 1849; status: error/blocked
- Error: BLOCKED: no approval channel is available to ask the user — gateway turn ended, command did not run
- Task ID: sa-0-6aa25226; tool call ID: call_zPqSZg6Pa6cN8neuGd2Rcga2; turn ID: 20261204_104002_9430c4:sa-0-6aa25226:05fa24fd
- Instruction: do NOT retry or rephrase; run from an interactive turn instead

## Concepts
- terminal command execution
- SSH remote execution
- approval channel / gateway turn
- bloqueo por canal de aprobación

## Files
- `/root/gallery-preview-candidate.php`
- `/alpha/sites/cc/designs/index.php`
- `/root/gallery-backups/index.php.20261204-104225`

_Importance: 4 · Confidence: 1_
