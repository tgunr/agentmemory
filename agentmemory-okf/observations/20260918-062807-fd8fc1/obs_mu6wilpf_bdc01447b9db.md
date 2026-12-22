---
type: FileRead
title: Gateway quick command dispatch logic in run_inbound.py
description: Lines 985-1044 of run_inbound.py showing plain handler dispatch, HM canonical commands, exec quick commands, and slash access checks
resource: agentmemory://observation/obs_mu6wilpf_bdc01447b9db
tags: ["Gateway command dispatch", "Quick commands (exec/alias)", "Slash command access control", "Subprocess execution with timeout and redaction", "Comandos rápidos (exec/alias)", "Control de acceso a comandos slash", "fileread"]
timestamp: 2026-09-18T11:54:52.895221+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 6
confidence: 1
---
# Summary

Read the gateway inbound dispatch module to understand how plain, canonical, and quick commands are routed. The code shows that exec-type quick commands run arbitrary shell commands inside the gateway process (which holds all API keys in os.environ) with output redaction, while alias commands rewrite the target command. Slash access control is applied to quick commands to close a gap where non-registry commands could reach the dispatch sink unchecked.

## Facts
- File: /Users/davec/.hermes/hermes-agent/gateway/run_inbound.py (2120 lines, 117870 bytes)
- Plain handlers checked via self._gateway_plain_command_handlers().get(canonical) or self._gateway_idle_command_handlers().get(canonical)
- HM canonical commands dispatched via getattr(self, f"_hm_cmd_{canonical}")(event, source, _quick_key)
- _hm_run_exec_quick_command runs type: exec commands via asyncio.create_subprocess_shell with 30s timeout, sanitized env from build_subprocess_env(), and redaction via agent.redact.redact_sensitive_text
- _hm_dispatch_quick_and_plugin_commands checks _draining gate, then _check_slash_access(source, command) before executing quick commands (exec/alias)
- Quick commands bypass the agent loop and LLM call but are subject to the same admin/user policy as registry-known commands (issue #44727)
- Alias quick commands rewrite the command via _hm_expand_alias_quick_command(event, qcmd)

## Concepts
- Gateway command dispatch
- Quick commands (exec/alias)
- Slash command access control
- Subprocess execution with timeout and redaction
- Comandos rápidos (exec/alias)
- Control de acceso a comandos slash

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 6 · Confidence: 1_
