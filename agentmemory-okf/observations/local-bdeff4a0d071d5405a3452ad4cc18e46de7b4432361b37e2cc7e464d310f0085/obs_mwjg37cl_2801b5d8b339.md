---
type: CommandRun
title: Inspected CUA backend overlay logic and driver_cmd usage
description: Ran sed/grep in ~/.hermes/hermes-agent to examine telemetry, overlay, and driver command resolution
resource: agentmemory://observation/obs_mwjg37cl_2801b5d8b339
tags: ["CUA driver telemetry", "cursor overlay auto-detection", "driver_cmd resolution", "computer_use config block", "commandrun"]
timestamp: 2026-11-16T15:55:25.553759+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

Inspected the CUA backend to understand how the CUADriver telemetry gate, overlay flag, and driver command are configured. Found that telemetry defaults to ON unless CUA_DRIVER_RS_TELEMETRY_ENABLED=0, overlay auto-detection depends on platform/display/WSL, and driver_cmd is resolved centrally then threaded through session, driver, and daemon modules.

## Facts
- cua_backend.py lines 30-60 define _CUA_TELEMETRY_ENV_VAR="CUA_DRIVER_RS_TELEMETRY_ENABLED" and _CUA_NATIVE_WAYLAND_ENV_VAR="CUA_DRIVER_RS_ENABLE_WAYLAND"
- _computer_use_cfg() loads the computer_use config block via hermes_cli.config.load_config, defaulting to {} on failure
- _cua_no_overlay() auto-disables overlay on macOS, headless Linux/WSL2/containers, and Linux X11; enables on Windows and Linux Wayland; overridable via computer_use.no_overlay
- driver_cmd = _driver.resolve_cua_driver_cmd() appears in cua_backend_session.py:225
- driver_cmd is used in cua_backend_driver.py:136 via _mcp_args_with_overlay_flag
- driver_cmd is used in cua_backend_daemon.py:159 and :166 for serve_args resolution

## Concepts
- CUA driver telemetry
- cursor overlay auto-detection
- driver_cmd resolution
- computer_use config block

## Files
- `tools/computer_use/cua_backend.py`
- `tools/computer_use/cua_backend_session.py`
- `tools/computer_use/cua_backend_driver.py`
- `tools/computer_use/cua_backend_daemon.py`

_Importance: 5 · Confidence: 1_
