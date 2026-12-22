---
type: FileRead
title: Quick command execution and environment sanitization in gateway run.py
description: Read of gateway/run.py lines 17905-17944 showing quick-command exec handling and security controls.
resource: agentmemory://observation/obs_mt4grwxt_e3161b97370e
tags: ["quick commands", "gateway", "subprocess environment sanitization", "credential leakage prevention", "shlex quoting", "asyncio subprocess timeout", "output redaction", "fileread"]
timestamp: 2026-08-22T14:18:58.813555+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 6
confidence: 1
---
# Summary

A read of gateway/run.py revealed the quick-command exec path and its safety controls. It checks slash access, substitutes user arguments with shell quoting, runs the command with a sanitized subprocess environment and a 30-second timeout, then redacts sensitive output. This matters for preventing credential leakage and unsafe command execution.

## Facts
- Read window was lines 17905-17944 of /Users/davec/.hermes/hermes-agent/gateway/run.py, a 31282-line file of 1514779 bytes; the read was truncated and pointed to offset=17945 for continuation.
- Quick command dispatch calls _check_slash_access(source, command) and returns a denial if it is not None.
- For a quick command with type "exec", the command comes from qcmd.get("command", ""); nonempty user arguments replace "$1" and "$@" with shlex.quote(user_args) so prompts reach the script.
- Execution uses asyncio.create_subprocess_shell with stdout and stderr set to asyncio.subprocess.PIPE and an environment from build_subprocess_env imported from tools.environments.local, with a 30-second asyncio.wait_for timeout.
- Output is decoded and stripped; empty output returns "Command returned no output.", timeout returns "Quick command timed out (30s).", and exceptions return "Quick command error: {e}".
- Before returning output, redact_sensitive_text from agent.redact is applied; the code comment says sanitization prevents credential leakage because the gateway process has all API keys in os.environ.

## Concepts
- quick commands
- gateway
- subprocess environment sanitization
- credential leakage prevention
- shlex quoting
- asyncio subprocess timeout
- output redaction

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 6 · Confidence: 1_
