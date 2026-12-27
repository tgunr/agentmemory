---
type: FileRead
title: Read hermes_constants.py shared constants
description: Import-safe, stdlib-only shared constants for Hermes Agent
resource: agentmemory://observation/obs_mugbnd76_e5d950ef8813
tags: ["context-local override", "hermes home resolution", "platform defaults", "sudo user home", "import-safe constants", "fileread"]
timestamp: 2026-09-25T02:08:24.976141+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Read the shared constants module for Hermes Agent, which centralizes TUI indicator styles, context-local home overrides, platform default paths, sudo-aware home resolution, and profile-fallback warnings. The file is intentionally import-safe and stdlib-only to avoid circular imports.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_constants.py (content truncated at line 93 of 100 requested)
- Defines INDICATOR_STYLES = ("ascii", "emoji", "kaomoji", "unicode") and DEFAULT_INDICATOR_STYLE = "kaomoji", kept in sync with ui-tui/src/app/interfaces.ts
- Provides context-local Hermes home override API: set_hermes_home_override, reset_hermes_home_override, get_hermes_home_override using ContextVar (does not mutate os.environ)
- _expand_hermes_home expands env vars and user-home syntax in a path
- _get_platform_default_hermes_home returns ~/.hermes on Unix and %LOCALAPPDATA%/hermes on Windows
- sudo_invoker_default_home returns invoking user's ~/.hermes when process is root under sudo, else None
- _warn_profile_fallback_once warns once when HERMES_HOME unset but a non-default profile is sticky-active (one-shot latch fixed for #90065)
- Imports from hermes_platform.host.runtime: _detect_container, is_container, is_termux, is_wsl

## Concepts
- context-local override
- hermes home resolution
- platform defaults
- sudo user home
- import-safe constants

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 3 · Confidence: 1_
