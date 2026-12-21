---
type: CommandRun
title: Grep for CUA driver config in computer_use tools
description: Searched tools/computer_use/*.py for driver path/MCP invocation/env references
resource: agentmemory://observation/obs_mwjg2q6b_d210b26e507f
tags: ["CUA driver", "MCP invocation", "code signing validation", "macOS TCC permissions", "computer use backend", "commandrun"]
timestamp: 2026-11-16T15:55:03.263910+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

Ran a grep across tools/computer_use Python files to locate CUA driver configuration, MCP invocation resolution, and code-signing permission logic. Results show the driver backend uses HERMES_CUA_DRIVER_CMD env override, defaults to "cua-driver mcp" stdio MCP, enforces a minimum runtime contract version, and the daemon validates the CuaDriver.app identity (bundle ID com.trycua.driver, allowed team IDs) before spawning. This surfaces the core mechanisms for how the computer-use backend discovers and trusts the native CUA driver.

## Facts
- cua_backend_driver.py defines _CUA_DRIVER_CMD_ENV = "HERMES_CUA_DRIVER_CMD", _CUA_DRIVER_DEFAULT_CMD = "cua-driver", _CUA_DRIVER_ARGS = ["mcp"], runtime contract min version (0, 20, 0)
- _resolve_mcp_invocation(driver_cmd) function exists in cua_backend_driver.py at line 110
- cua_backend_daemon.py validates CuaDriver.app bundle ID com.trycua.driver and team IDs 4YEC26S9KF, YCK386LBJ7 via code signing checks
- permissions.py defines CUA_DRIVER_BUNDLE_ID = "com.trycua.driver" and includes TCC reset logic for macOS permissions
- cua_backend.py references env vars CUA_DRIVER_RS_TELEMETRY_ENABLED and CUA_DRIVER_RS_ENABLE_WAYLAND
- cua_backend_session.py line 232 references _driver._resolve_mcp_invocation(driver_cmd) as MCP invocation fallback

## Concepts
- CUA driver
- MCP invocation
- code signing validation
- macOS TCC permissions
- computer use backend

## Files
- `tools/computer_use/cua_backend_driver.py`
- `tools/computer_use/cua_backend_daemon.py`
- `tools/computer_use/permissions.py`
- `tools/computer_use/cua_backend.py`
- `tools/computer_use/cua_backend_session.py`

_Importance: 5 · Confidence: 1_
