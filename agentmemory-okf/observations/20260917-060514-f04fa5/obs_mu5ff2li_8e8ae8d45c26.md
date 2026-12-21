---
type: Search
title: Multiplexing gateway profile-scoped credentials search
description: Searched hermes-agent codebase for "multiplex" content matches
resource: agentmemory://observation/obs_mu5ff2li_8e8ae8d45c26
tags: ["multiplexing gateway", "profile-scoped credentials", "fail-closed secret resolution", "search"]
timestamp: 2026-09-17T11:08:28.515740+00:00
source: agentmemory
session_id: 20260917_060514_f04fa5
importance: 6
confidence: 1
---
# Summary

A content search for "multiplex" across the Hermes agent codebase surfaced a profile-scoped credential resolution system where a multiplexed gateway serves many profiles in one process. The core enforcement lives in agent/secret_scope.py, which marks the process as a multiplexer and causes get_secret to fail closed (raise) when no profile scope is installed, preventing cross-profile credential leaks. This pattern is referenced consistently across daemon pools, browser tools, message senders, URL safety, and process registry modules.

## Facts
- Search target: /Users/davec/.hermes/hermes-agent, pattern: "multiplex", limit: 50, total_count: 50
- Key file agent/secret_scope.py defines set_multiplex_active() and is_multiplex_active() for fail-closed credential reads
- Multiplexed gateway serves many profiles from one process; unscoped reads RAISE instead of falling back to os.environ
- Design doc referenced: website/docs/developer-guide/multiplexing-gateway.md
- Matches span 12+ files including docker/stage2-hook.sh, hermes_logging.py, daemon_pool.py, browser_use_cli.py, bot_relay.py, openrouter_client.py, send_message_tool.py, process_registry.py, file_tools_write_guards.py, send_message_senders.py, url_safety.py

## Concepts
- multiplexing gateway
- profile-scoped credentials
- fail-closed secret resolution

## Files
- `/Users/davec/.hermes/hermes-agent/agent/secret_scope.py`
- `/Users/davec/.hermes/hermes-agent/tools/daemon_pool.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py`
- `/Users/davec/.hermes/hermes-agent/tools/bot_relay.py`
- `/Users/davec/.hermes/hermes-agent/tools/openrouter_client.py`
- `/Users/davec/.hermes/hermes-agent/tools/send_message_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/process_registry.py`
- `/Users/davec/.hermes/hermes-agent/tools/file_tools_write_guards.py`
- `/Users/davec/.hermes/hermes-agent/tools/send_message_senders.py`
- `/Users/davec/.hermes/hermes-agent/tools/url_safety.py`
- `/Users/davec/.hermes/hermes-agent/hermes_logging.py`
- `/Users/davec/.hermes/hermes-agent/docker/stage2-hook.sh`

_Importance: 6 · Confidence: 1_
