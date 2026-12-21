---
type: FileRead
title: skills_tool.py skills directory and platform config
description: Read lines 140-179 of /Users/davec/.hermes/hermes-agent/tools/skills_tool.py
resource: agentmemory://observation/obs_mtaidvs6_6880e1f0bccb
tags: ["skills directory resolution", "HERMES_HOME profile scoping", "platform mapping", "remote environment backends", "fileread"]
timestamp: 2026-08-26T19:50:40.420315+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 3
confidence: 1
---
# Summary

Read the middle section of skills_tool.py, revealing how the active profile's skills directory is resolved lazily at call time rather than import time, plus constants for skill metadata limits, platform identifier mapping, environment variable validation, and a set of recognized remote environment backends.

## Facts
- HERMES_HOME = get_hermes_home(); SKILLS_DIR = HERMES_HOME / "skills"; _SKILLS_DIR_AT_IMPORT captures import-time value
- _skills_dir() returns patched SKILLS_DIR if changed, otherwise resolves live profile-scoped HERMES_HOME / "skills" on every call
- MAX_NAME_LENGTH = 64; MAX_DESCRIPTION_LENGTH = 1024
- _PLATFORM_MAP maps macos->darwin, linux->linux, windows->win32
- _ENV_VAR_NAME_RE = re.compile(r"^[A-Za-z_][A-Za-z0-9_]*$")
- _REMOTE_ENV_BACKENDS = frozenset({"docker", "singularity", "modal", "ssh", "daytona", "vercel_sandbox"})
- _is_remote_env_backend(backend: str) -> bool defined at line 179; file has 2187 total lines, read was truncated

## Concepts
- skills directory resolution
- HERMES_HOME profile scoping
- platform mapping
- remote environment backends

## Files
- `/Users/davec/.hermes/hermes-agent/tools/skills_tool.py`

_Importance: 3 · Confidence: 1_
