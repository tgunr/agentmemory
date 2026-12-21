---
type: FileRead
title: Read gateway/run.py slash-command dispatch and hook sections
description: Slash command alias expansion, per-platform access control, and pre_command hook placement in gateway cold-path dispatch
resource: agentmemory://observation/obs_mt322g27_97e7ec2e58cb
tags: ["slash command dispatch", "quick_commands alias expansion", "per-platform access control", "pre_command observer hook", "plugin hooks", "gateway command routing", "allow_admin_from / user_allowed_commands", "fileread"]
timestamp: 2026-08-21T14:39:29.738062+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

This read covers the gateway's cold-path slash-command dispatch in gateway/run.py, documenting alias expansion via quick_commands, per-platform admin access control for slash commands, and the pre_command observer hook added in #64204. The comments emphasize a deliberate design decision: plugins must not be able to observe or veto control-plane commands targeting an in-flight agent run. Exceptions in hook dispatch are swallowed to keep command handling non-fatal.

## Facts
- quick_commands alias expansion: config may be a dict or an object; if command is an "alias" type with a non-empty target, the target is normalized to a leading "/", args from event.get_command_args() are appended, event.text is rewritten, and the command is re-resolved via _resolve_cmd
- Per-platform slash command access control only activates when operator sets allow_admin_from for the source scope (DM vs group); when unset, backward-compat allows all users all commands
- When allow_admin_from is set, non-admins may only run commands in user_allowed_commands plus an always-allowed floor: /help and /whoami; plain chat is unaffected
- Access check is done by self._check_slash_access(source, canonical) and gated on is_gateway_known_command(canonical)
- pre_command observer hook (#64204) fires for every recognized slash command before core handling, mirroring cli.py process_command fire-site; observer-only in v1 (return value ignored)
- Hook placement matters: the running-agent intercept path (/stop, /approve, busy_policy dispatch via _dispatch_busy_slash_command) deliberately does NOT fire pre_command, to avoid plugins interfering with operator escape hatches on a live run
- fire_pre_command_hook is imported from hermes_cli.plugins with kwargs surface="gateway", command, alias_used, args_raw, session_key=_quick_key, platform; exceptions are caught and logged at debug (non-fatal)
- After pre_command, a command:<canonical> hook fires for any recognized slash command (built-in or plugin-registered); handlers may return {"decision": "deny" | "handled" | "rewrite", ...}

## Concepts
- slash command dispatch
- quick_commands alias expansion
- per-platform access control
- pre_command observer hook
- plugin hooks
- gateway command routing
- allow_admin_from / user_allowed_commands

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
