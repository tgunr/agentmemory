---
type: FileRead
title: Read _SlashWorker class in tui_gateway/server.py
description: Lines 405-484 of /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
resource: agentmemory://observation/obs_mt4ik389_ccf7a0a06d63
tags: ["subprocess worker process management", "process group isolation (start_new_session)", "environment variable isolation (HERMES_HOME)", "JSON line protocol over subprocess stdout", "UTF-8 lossy decoding for cross-platform output safety", "fileread"]
timestamp: 2026-08-22T15:08:52.949632+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Read the _SlashWorker class definition from tui_gateway/server.py. The class spawns a persistent slash_worker subprocess with a carefully constructed environment (HERMES_HOME override, scrubbed credentials, prepended tool paths) and isolated process group. Output is drained via daemon threads using a JSON line protocol over stdout with UTF-8 lossy decoding to survive invalid locale bytes.

## Facts
- Class _SlashWorker manages a persistent HermesCLI subprocess for slash commands
- Launches subprocess via sys.executable -m tui_gateway.slash_worker --session-key <key> [--model <model>]
- Environment built with build_subprocess_env(hermes_subprocess_env(inherit_credentials=True), scrub_secrets=False, inherit_profile_home=False, extra={HERMES_HOME: profile_home})
- _prepend_tool_paths(env) prepends Hermes venv bin and user-local bin to PATH for child CLI resolution
- subprocess.Popen uses start_new_session=True to detach worker into its own process group, preventing killpg from killing the TUI parent
- Popen configured with encoding="utf-8", errors="replace" to avoid UnicodeDecodeError on non-UTF-8 locales (e.g. GBK on Chinese Windows)
- Stdout drain thread parses each line as JSON into self.stdout_queue, with None sentinel on EOF
- Uses threading.Lock, sequence counter (_seq), stderr_tail list, and stdout queue for IPC

## Concepts
- subprocess worker process management
- process group isolation (start_new_session)
- environment variable isolation (HERMES_HOME)
- JSON line protocol over subprocess stdout
- UTF-8 lossy decoding for cross-platform output safety

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
