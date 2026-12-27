---
type: FileRead
title: Read gateway exec command argument handling and env sanitization
description: Partial read of /Users/davec/.hermes/hermes-agent/gateway/run.py lines 17910-17934
resource: agentmemory://observation/obs_mt4j2esm_18a8d1ccfff3
tags: ["Python quick command execution", "shell argument substitution", "shlex quoting", "subprocess environment sanitization", "credential leakage prevention", "Hermes gateway", "fileread"]
timestamp: 2026-08-22T15:23:07.747894+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

This code region implements quick exec command handling in the Hermes gateway, including shell-safe argument substitution for user-provided values. The implementation also sanitizes subprocess environment variables to avoid exposing gateway API keys, making the security behavior important. The read was truncated and can continue from offset 17935.

## Facts
- Tool read_file requested limit 25 and offset 17910 for /Users/davec/.hermes/hermes-agent/gateway/run.py, returning lines 17910-17934 and truncating at line 17935.
- The file has 31290 total lines and is 1515421 bytes.
- For a quick command whose type is "exec", the code extracts exec_cmd from qcmd["command"] and, when user args exist, substitutes them into $1 and $@ placeholders using shlex.quote().
- It first replaces quoted forms such as "$1", "$@", '$1', and '$@' before bare $1/$@ replacements to avoid nesting single-quoted shlex output inside existing quotes.
- Before execution it imports build_subprocess_env from tools.environments.local and sanitizes the environment to prevent credential leakage from the gateway process, whose os.environ contains API keys.

## Concepts
- Python quick command execution
- shell argument substitution
- shlex quoting
- subprocess environment sanitization
- credential leakage prevention
- Hermes gateway

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 3 · Confidence: 1_
