---
type: CommandRun
title: Verified local backend files and upstream _dispatch_quick context
description: hermes-agent repo investigation of quick command dispatch
resource: agentmemory://observation/obs_mxiwlatt_972256f0a195
tags: ["quick_commands dispatch", "_dispatch_quick", "terminal_backends.local", "subprocess execution with redaction", "run_elsewhere_refusal", "commandrun"]
timestamp: 2026-12-11T11:29:19.889423+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command confirmed the presence of local backend modules in the hermes-agent repository and retrieved upstream source for _dispatch_quick from tui_gateway/methods_tools.py. The context shows how exec-type quick commands are dispatched: environment sanitization, shell execution with redaction, and returncode evaluation. This matters for understanding the local command execution path and security boundaries.

## Facts
- terminal_backends/local.py exists in ~/.hermes/hermes-agent
- tools/environments/local.py exists in ~/.hermes/hermes-agent
- Upstream _dispatch_quick loads quick_commands config and resolves command via registered_command_key
- For type "exec", _dispatch_quick checks run_elsewhere_refusal, builds env via terminal_backends.local.build_subprocess_env(), runs shell command with subprocess.run (30s capture)
- Command output is redacted via agent.redact.redact_sensitive_text before returncode handling

## Concepts
- quick_commands dispatch
- _dispatch_quick
- terminal_backends.local
- subprocess execution with redaction
- run_elsewhere_refusal

## Files
- `terminal_backends/local.py`
- `tools/environments/local.py`
- `tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
