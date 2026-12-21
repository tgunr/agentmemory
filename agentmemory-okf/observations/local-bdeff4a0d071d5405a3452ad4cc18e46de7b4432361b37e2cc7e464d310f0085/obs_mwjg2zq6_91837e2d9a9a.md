---
type: CommandRun
title: Searched cua_backend.py and computer_use config for driver command handling
description: post_tool_call hook, terminal command
resource: agentmemory://observation/obs_mwjg2zq6_91837e2d9a9a
tags: ["computer_use backend", "CUA driver command", "YAML configuration", "commandrun"]
timestamp: 2026-11-16T15:55:15.670783+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to locate driver_cmd usage and the _computer_use_cfg function in the CUA backend, plus inspect computer_use configuration in YAML files. The search confirmed key functions (_computer_use_cfg, _run_driver, cua_daemon_listening) in cua_backend.py and verified the active backend is "cua" in ~/.hermes/config.yaml. Exit code 1 indicates unmatched grep patterns but is not an error.

## Facts
- tools/computer_use/cua_backend.py:27 references resolve_cua_driver_cmd
- tools/computer_use/cua_backend.py:38 defines def _computer_use_cfg() -> dict[str, Any]
- tools/computer_use/cua_backend.py:207 defines def _run_driver(driver_cmd: str, *args: str, timeout: float, swallow: Any = ()) -> Any
- tools/computer_use/cua_backend.py:212 defines def cua_daemon_listening(driver_cmd: str, socket_path: Optional[str] = None, *, timeout: float = 3.0) -> Optional[bool]
- ~/.hermes/config.yaml line 1339: computer_use:, line 1340: backend: cua
- Exit code 1: some grep patterns had no matches, noted as not an error

## Concepts
- computer_use backend
- CUA driver command
- YAML configuration

## Files
- `tools/computer_use/cua_backend.py`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
