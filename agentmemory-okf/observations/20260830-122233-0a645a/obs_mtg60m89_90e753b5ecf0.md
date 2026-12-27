---
type: CommandRun
title: Hermes agent returns HTTP 401 for unsupported model hy3-free
description: SSH to pve.local to test local LLM activation
resource: agentmemory://observation/obs_mtg60m89_90e753b5ecf0
tags: ["hermes agent LLM", "local LLM activation test", "HTTP 401 model not supported", "commandrun"]
timestamp: 2026-08-30T18:51:03.163468+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Attempted to verify local LLM activation by SSHing into pve.local and invoking the hermes agent CLI with a controlled prompt. The agent returned an HTTP 401 indicating the model hy3-free is not supported, showing that local LLM is either not active or not properly authorized.

## Facts
- SSH command executed to pve.local running hermes agent from ~/.hermes/hermes-agent/venv/bin/hermes
- Prompt requested exact reply "LOCAL_LLM_ACTIVE" to verify local LLM activation
- Output was "HTTP 401: Model hy3-free is not supported" instead of expected activation phrase
- Exit code was 0 despite the HTTP 401 error appearing in stdout/stderr

## Concepts
- hermes agent LLM
- local LLM activation test
- HTTP 401 model not supported

## Files
- `~/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 5 · Confidence: 1_
