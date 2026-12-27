---
type: FileRead
title: Read tui_gateway/server.py header and panic logger
description: First 74 lines of the TUI gateway server module
resource: agentmemory://observation/obs_mufcqwdt_8c58163d6ff6
tags: ["TUI gateway server", "panic logger", "split modules / method_ctx.bind_module", "JSON-RPC pipe", "fileread"]
timestamp: 2026-09-24T09:51:23.246234+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read the header of server.py, revealing the import structure and panic logging setup for the TUI gateway. The module acts as a namespace that split modules close over, with certain imports preserved solely for runtime rebinding. The crash log mechanism ensures forensics survive when stdout is the JSON-RPC pipe.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- Imports span standard library, agent modules, hermes_constants, tui_gateway submodules, and utils
- Several imports are marked noqa F401 because they are resolved bare by split-module bodies rebound via method_ctx.bind_module at call time
- Panic logger writes unhandled exceptions to os.path.join(_hermes_home, "logs", "tui_gateway_crash.log") and prints a one-line summary to stderr
- load_hermes_dotenv is called at import time with hermes_home and project .env path

## Concepts
- TUI gateway server
- panic logger
- split modules / method_ctx.bind_module
- JSON-RPC pipe

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
