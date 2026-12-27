---
type: CommandRun
title: Local LLM activation probe over SSH failed with HTTP 401
description: Ran hermes -z on pve.local; model hy3-free rejected as unsupported
resource: agentmemory://observation/obs_mtg5gvx9_dc06d2964f74
tags: ["SSH remote execution", "hermes-agent CLI", "local LLM backend", "HTTP 401 authentication error", "model not supported / model registry mismatch", "pipeline exit status masking failure", "commandrun"]
timestamp: 2026-08-30T18:35:42.611144+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

A diagnostic check was run over SSH to pve.local to confirm whether a local LLM backend was active, using the hermes-agent CLI with a minimal prompt. The call did not return the expected marker; instead the server rejected the model "hy3-free" with HTTP 401. This means the local LLM configuration on pve.local points to an invalid model or an endpoint requiring credentials, so downstream local-model assumptions should be treated as unverified.

## Facts
- Command SSHed to host pve.local and executed ~/.hermes/hermes-agent/venv/bin/hermes -z with the prompt "Reply with exactly the words LOCAL_LLM_ACTIVE and nothing else." plus --cli, output piped through head -50 with a 150s timeout and 160s tool timeout.
- Expected output was the literal string LOCAL_LLM_ACTIVE but the actual output was "HTTP 401: Model hy3-free is not supported".
- The probe reported exit_code 0 even though it failed, because the pipeline exit status came from head rather than hermes.
- Failure is an authentication/authorization error (401) paired with an unsupported model name "hy3-free", indicating the configured local LLM endpoint/model is wrong or not reachable.

## Concepts
- SSH remote execution
- hermes-agent CLI
- local LLM backend
- HTTP 401 authentication error
- model not supported / model registry mismatch
- pipeline exit status masking failure

## Files
- `~/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 6 · Confidence: 1_
