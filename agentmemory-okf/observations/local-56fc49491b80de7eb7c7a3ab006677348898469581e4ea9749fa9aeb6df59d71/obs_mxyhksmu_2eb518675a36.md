---
type: FileRead
title: Read TUI gateway methods tools for checkpoint, browser, config handlers
description: Offset 1225, limit 55 from methods_tools.py via execute_code
resource: agentmemory://observation/obs_mxyhksmu_2eb518675a36
tags: ["Hermes TUI gateway", "RPC method registration", "checkpoint policy", "browser CDP connection", "secret masking", "Python file reading", "fileread"]
timestamp: 2026-12-22T09:13:20.886921+00:00
source: agentmemory
session_id: local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71
importance: 3
confidence: 1
---
# Summary

The agent read a slice of the Hermes TUI gateway methods module to inspect RPC handlers. The slice covers container checkpoint refusal logic, browser management actions, config display with masked secrets, and the start of tools.show. This helps understand method routing, profile scoping, and secret handling in the gateway.

## Facts
- Used execute_code with hermes_tools.read_file on /home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py with offset=1225 and limit=55; returned success with exit_code 0 and 2514 stdout bytes captured.
- The read includes _container_checkpoint_refusal(session, mgr, cwd), which uses session.get("session_key") or "default", sets session context with cwd, wraps _session_profile_runtime_scope(session), calls mgr.unsupported_backend_reason(task_id), and clears context in finally.
- A browser.manage handler supports status, disconnect, and connect actions; status resolves the browser CDP URL and returns connected and url, while unknown actions return error 4015.
- config.show is registered with @_scoped_rpc("config.show", 5030), loads config, obtains HERMES_API_KEY and HERMES_BASE_URL through agent.secret_scope.get_secret with config fallback, masks the API key by last four characters or shows "(not set)", and returns model, base URL, turn limit, toolsets, verbose, working directory, and config path sections.
- The slice ends at the registration of tools.show with @_rpc("tools.show", 5034).

## Concepts
- Hermes TUI gateway
- RPC method registration
- checkpoint policy
- browser CDP connection
- secret masking
- Python file reading

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
