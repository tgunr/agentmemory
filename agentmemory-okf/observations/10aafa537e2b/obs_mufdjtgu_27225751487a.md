---
type: file_write
title: Created gateway bang_shell.py for ! shell commands
description: New module enabling !command shell execution on non-CLI Hermes surfaces
resource: agentmemory://observation/obs_mufdjtgu_27225751487a
tags: ["bang shell mode", "gateway platforms", "subprocess shell execution", "terminal approval guards", "secret environment sanitization", "Windows subprocess creationflags", "JSON-RPC sidecar", "file_write"]
timestamp: 2026-09-24T10:13:52.491375+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 7
confidence: 1
---
# Summary

A new gateway module was written so non-CLI Hermes surfaces such as gateway chat platforms and the desktop/dashboard JSON-RPC sidecar can execute ! shell commands and return merged output as plain text without a model turn. It reuses the existing terminal approval guards and secret-filtering subprocess environment, with safe fallbacks when imports fail.

## Facts
- Created /Users/davec/.hermes/hermes-agent/gateway/bang_shell.py (4659 bytes, lint ok, verified true) implementing !<command> shell mode for gateway platforms (WebUI chat, Telegram, Discord) and the desktop/dashboard sidecar JSON-RPC path, returning merged output as plain text without consuming a model turn.
- is_bang_command returns true only when stripped text starts with !, so ordinary prompts like "fix the bug!" reach the agent untouched; parse_bang_command strips the leading bang and a bare !! yields a literal !.
- run_bang_command(command, cwd=None, timeout=120) uses subprocess.Popen with shell=True, merged stdout/stderr, text mode utf-8 errors=replace, and returns (exit_code, merged_output); an invalid cwd falls back to None.
- _gateway_env reuses tools.environments.local.build_subprocess_env(); on failure it strips OPENAI_API_KEY, ANTHROPIC_API_KEY, OPENROUTER_API_KEY, ABACUS_API_KEY, KILO_API_KEY, OPENAI_COMPATIBLE_API_KEY, API_KEY, SECRET and TOKEN from the inherited environment.
- check_bang_approval calls tools.terminal_tool._check_all_guards(command, "local", has_host_access=False) so the same hardline blocklist, deny rules and dangerous-command prompt apply to typed bang commands; on import failure it falls back to approved True.
- Windows subprocess creationflags come from hermes_cli._subprocess_compat.windows_hide_flags() with a 0 fallback.

## Concepts
- bang shell mode
- gateway platforms
- subprocess shell execution
- terminal approval guards
- secret environment sanitization
- Windows subprocess creationflags
- JSON-RPC sidecar

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/bang_shell.py`

_Importance: 7 · Confidence: 1_
