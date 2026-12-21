---
type: file_write
title: Wrote debug reference for desktop quick-command dispatch failures
description: Documented `command.dispatch` JSON-RPC bug path in hermes-desktop skill
resource: agentmemory://observation/obs_mtf2ylof_40c9cedad400
tags: ["JSON-RPC command.dispatch", "quick commands (type: exec)", "HandlerRegistry handler rebinding", "NameError module-local helper", "editable install gateway debug", "launchctl gateway restart", "file_write"]
timestamp: 2026-08-30T00:37:44.122291+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 6
confidence: 1
---
# Summary

The agent captured a troubleshooting reference explaining why desktop `type: exec` slash commands fail with a generic `internal error` while working in the CLI. It documents the `command.dispatch` WebSocket handler, the handler-rebinding `NameError` trap, and the fix plus in-place verification procedure for the editable gateway install.

## Facts
- Created `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/quick-command-dispatch-debug.md` in skill `hermes-desktop`.
- Desktop `type: exec` quick commands (`/classify`, `/route`, `/optimize`) dispatch over local WebSocket via `command.dispatch` handled in `tui_gateway/methods_tools.py` using `subprocess.run(..., shell=True)` and helper `_substitute_quick_command_args`.
- CLI path (`hermes_cli.main gateway run`) in `gateway/run.py` uses `asyncio.create_subprocess_shell` and expands `~`, so CLI success does not prove desktop path is healthy.
- Desktop shows generic `internal error` (JSON-RPC -32603) from `tui_gateway/ws.py` `handle_ws` when `server.dispatch` raises; real traceback appears in `~/.hermes/logs/errors.log` after `ws dispatch crash peer=... method=command.dispatch`.
- Root cause: `method_ctx.HandlerRegistry.install()` rebinds handlers onto `server.py` globals via `types.FunctionType(..., g=vars(server))`, so module-local helpers are missing → `NameError: name '_substitute_quick_command_args' is not defined`.
- Fix pattern: import the helper by absolute module path inside the handler (`from tui_gateway.methods_tools import _substitute_quick_command_args`).
- Package is an editable install at `/Users/davec/.hermes/hermes-agent`; edit source (not the bundled `.hermes-runtime/python` cpython), run `python3 -m py_compile`, then restart gateway with `launchctl kickstart -k gui/$UID/ai.hermes.gateway`.
- Verification recipe: import `tui_gateway.server`, call `mc._registry.install(server)`, then invoke `server._methods["command.dispatch"](99999, {"name": "classify", "arg": "...", "session_id": ""})` and expect `{'result': {'type': 'exec', 'output': '...'}}`.

## Concepts
- JSON-RPC command.dispatch
- quick commands (type: exec)
- HandlerRegistry handler rebinding
- NameError module-local helper
- editable install gateway debug
- launchctl gateway restart

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/quick-command-dispatch-debug.md`

_Importance: 6 · Confidence: 1_
