---
type: CommandRun
title: SSH Hermes CLI probe returned HTTP 401
description: Remote check on pve.local for local LLM activation failed due to unsupported model hy3-free
resource: agentmemory://observation/obs_mtg5f8v1_8c3c4769ca13
tags: ["SSH remote execution", "Hermes CLI", "LLM model routing", "HTTP 401", "pipeline exit status masking", "commandrun"]
timestamp: 2026-08-30T18:34:26.072951+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

The probe was intended to verify that a local LLM could be activated by SSH into pve.local and running the Hermes CLI. Instead it received an HTTP 401 for model hy3-free, so the expected LOCAL_LLM_ACTIVE response was not produced. The zero exit status should not be treated as success because the tail pipeline can hide the real command failure.

## Facts
- Executed an SSH command to pve.local that ran the Hermes agent CLI from ~/.hermes/hermes-agent/venv/bin/hermes under a 150-second timeout.
- The Hermes invocation used -z with a prompt requesting exactly LOCAL_LLM_ACTIVE and --cli, then piped output through tail -25.
- The command output was: HTTP 401: Model hy3-free is not supported.
- The tool reported exit_code 0, but the pipeline likely masked the underlying Hermes failure because tail was the final command.
- The outer tool timeout was 160 seconds.

## Concepts
- SSH remote execution
- Hermes CLI
- LLM model routing
- HTTP 401
- pipeline exit status masking

## Files
- `~/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 6 · Confidence: 1_
