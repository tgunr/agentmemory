---
type: FileRead
title: Read WebSocket chat handler lines 450-532
description: /Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py
resource: agentmemory://observation/obs_mufczcf5_8451952adc8e
tags: ["WebSocket session resume", "PTY registry attach_or_spawn", "keep-alive PTY bridge", "HERMES_TUI_RESUME environment variable", "fileread"]
timestamp: 2026-09-24T09:57:57.275248+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

Read the middle section of chat_ws.py showing WebSocket session initialization logic. The code resolves chat arguments (resume, profile, workspace cwd), builds an attach token for PTY registry keying, and branches between a legacy 1:1 socket-to-PTY pump and a keep-alive registry path where the PTY survives socket disconnects. This is core session management for the Hermes TUI WebSocket endpoint.

## Facts
- Handles WebSocket query params: resume, profile, fresh, cwd, attach
- force_fresh clears resume and unlinks active_session_file when ?fresh=1
- Implicit resume sends {"type": "resume", "id": resume} to client (see #93518)
- resolve_kwargs includes resume, sidecar_url, profile, active_session_file, workspace_cwd
- Calls _resolve_chat_argv_async(**resolve_kwargs) to get argv, cwd, env
- registry_resume prefers env HERMES_TUI_RESUME over raw_resume when both exist
- attach_token formatted as "{attach}\0{profile}\0{registry_resume}" for keyed resumes
- Legacy path (no attach_token): spawns PtyBridge and runs _legacy_pump, killed on disconnect
- Keep-alive path: uses PTY_REGISTRY.attach_or_spawn(attach_token, spawn=_spawn) so PTY outlives socket
- Exceptions handled: PtyUnavailableError, FileNotFoundError, OSError, RegistryFull via _pty_fail

## Concepts
- WebSocket session resume
- PTY registry attach_or_spawn
- keep-alive PTY bridge
- HERMES_TUI_RESUME environment variable

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py`

_Importance: 6 · Confidence: 1_
