---
type: CommandRun
title: Grep search for api_server references in hermes-agent gateway
description: Searched Python files, READMEs, and config.py for api_server usage
resource: agentmemory://observation/obs_mxuwlzc7_c461d0ba0f46
tags: ["api_server platform", "gateway platform adapter", "Python codebase search", "commandrun"]
timestamp: 2026-12-19T21:03:05.767549+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched the hermes-agent gateway codebase for references to the "api_server" platform identifier. The search found api_server used extensively across 17 Python files as a platform name, session source, adapter key, and configuration constant, confirming it is a first-class platform in the gateway architecture. No matches were found in README files or the config example section.

## Facts
- Command searched /home/davec/.hermes/hermes-agent/gateway/*.py and platforms/__init__.py for "api_server" string
- Found api_server referenced across 17 Python files in the gateway module
- config.py line 252 defines API_SERVER = "api_server"
- config.py line 361 maps "api_server" to path "/v1" in SHARED_LISTENER_MIRROR_PATHS
- api_server appears in frozensets: _SKIP_SESSION_DISCOVERY, PLATFORMS_WITHOUT_MESSAGING_INGRESS, SHARED_LISTENER_MIRROR_PLATFORMS, _GATEWAY_RAW_TEXT_PLATFORMS
- run.py line 3081 maps Platform.API_SERVER to ("api_server", "APIServerAdapter", "check_api_server_requirements")
- session_api.py uses 'api_server' as storage source for session lookup and fallback
- README docs and config example grep returned no visible matches

## Concepts
- api_server platform
- gateway platform adapter
- Python codebase search

## Files
- `/home/davec/.hermes/hermes-agent/gateway/channel_directory.py`
- `/home/davec/.hermes/hermes-agent/gateway/config.py`
- `/home/davec/.hermes/hermes-agent/gateway/display_config.py`
- `/home/davec/.hermes/hermes-agent/gateway/hosted_room_execution_policy.py`
- `/home/davec/.hermes/hermes-agent/gateway/kanban_watchers_notifier.py`
- `/home/davec/.hermes/hermes-agent/gateway/run_auto_resume.py`
- `/home/davec/.hermes/hermes-agent/gateway/run_notifications.py`
- `/home/davec/.hermes/hermes-agent/gateway/run.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_api.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_api_turn.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_bot.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_context.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_ingress_context.py`
- `/home/davec/.hermes/hermes-agent/gateway/platforms/__init__.py`

_Importance: 5 · Confidence: 1_
