---
type: file_write
title: Wrote internal-error.md reference for hermes-slash-command-dispatch skill
description: Diagnosis guide for bare "internal error" from desktop slash box
resource: agentmemory://observation/obs_mtfb2qm3_3e2a98e18326
tags: ["command.dispatch handler", "subprocess.TimeoutExpired", "Ollama cold model load", "gateway restart launchctl", "JSON-RPC internal error", "file_write"]
timestamp: 2026-08-30T04:24:54.072872+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

A reference document was added to the hermes-slash-command-dispatch skill documenting how to diagnose bare "internal error" responses from the desktop slash box. It identifies two confirmed command.dispatch handler bugs in tui_gateway/methods_tools.py (a missing helper import causing NameError, and an uncaught subprocess.TimeoutExpired with a 30s timeout), provides fixes, and explains that the long-running gateway must be restarted via launchctl for changes to take effect.

## Facts
- File written: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/internal-error.md
- Bare "internal error" from desktop slash box is the gateway's command.dispatch handler surfacing an uncaught child-subprocess exception, not a script bug.
- Bug A: NameError '_substitute_quick_command_args' is not defined — handler runs in server.py globals where module-local helper is absent after rebound; fix import from tui_gateway.methods_tools.
- Bug B: subprocess.TimeoutExpired uncaught; subprocess.run used timeout=30 with no try/except; build_subprocess_env strips OLLAMA_HOST/OLLAMA_ORIGINS, so cold Ollama loads exceed 30s.
- Fix for Bug B: wrap subprocess.run, raise timeout 30->120s, catch TimeoutExpired returning error 4019, catch Exception returning error 4020.
- Gateway is long-running; patched methods_tools.py only takes effect after restart via launchctl kickstart of ai.hermes.gateway.
- Reproduce exact desktop path in-process: call server._methods["command.dispatch"](rid, params) to reveal real traceback.
- Verify guard by monkeypatching subprocess.run to raise TimeoutExpired and expect error 4019 instead of crash.

## Concepts
- command.dispatch handler
- subprocess.TimeoutExpired
- Ollama cold model load
- gateway restart launchctl
- JSON-RPC internal error

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/internal-error.md`

_Importance: 6 · Confidence: 1_
