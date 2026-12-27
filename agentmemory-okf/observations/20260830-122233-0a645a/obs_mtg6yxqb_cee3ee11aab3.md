---
type: CommandRun
title: Hermes CLI command timed out on pve.local
description: SSH execution of local LLM agent via CLI
resource: agentmemory://observation/obs_mtg6yxqb_cee3ee11aab3
tags: ["CLI timeout", "SSH remote execution", "hermes agent", "local LLM", "exit code 124", "commandrun"]
timestamp: 2026-08-30T19:17:44.384425+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

The hermes agent CLI was invoked on pve.local via SSH with a 150-second timeout to test local LLM activation. The command exited with code 124, indicating it was killed by the timeout before producing any output. The outer SSH wrapper succeeded (exit 0), but the hermes CLI itself did not complete within the allotted time.

## Facts
- Command executed via SSH to pve.local
- Used ~/.hermes/hermes-agent/venv/bin/hermes with -z flag and --cli
- timeout 150 was applied to the hermes command
- cli exit=124 indicates the command was killed by timeout
- CLI output was empty after tail -10
- Outer SSH command exit_code was 0

## Concepts
- CLI timeout
- SSH remote execution
- hermes agent
- local LLM
- exit code 124

## Files
- `/tmp/hermes_cli_out.txt`

_Importance: 4 · Confidence: 1_
