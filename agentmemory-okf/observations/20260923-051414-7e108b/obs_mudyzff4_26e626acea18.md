---
type: CommandRun
title: Locate auth config files for kilo and opencode
description: Filesystem search for auth* files plus inspection of config directories
resource: agentmemory://observation/obs_mudyzff4_26e626acea18
tags: ["auth.json credentials", "opencode CLI config", "kilo CLI config directories", "filesystem discovery", "commandrun"]
timestamp: 2026-09-23T10:38:20.364822+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 2
confidence: 1
---
# Summary

A diagnostic search located the auth credential files for both the kilo and opencode CLIs in their local share directories, while the kilo opencode config directory exists with project dependencies and plugins. The empty ~/.config/opencode/ result suggests opencode configuration is tracked under the kilo config path instead.

## Facts
- Found auth files at /Users/davec/.local/share/kilo/auth.json and /Users/davec/.local/share/opencode/auth.json.
- Searched ~/.local/share/kilo, ~/.local/share/opencode, ~/Library/Application Support/kilo, ~/Library/Application Support/Kilo, and ~/.kilo at maxdepth 2 for auth*; only the two local share auth.json files matched.
- ~/.config/kilo/opencode/ contains bun.lock, commands, node_modules, opencode.jsonc, package-lock.json, package.json, and plugins.
- ~/.config/opencode/ produced no output (empty or nonexistent) after the second separator.

## Concepts
- auth.json credentials
- opencode CLI config
- kilo CLI config directories
- filesystem discovery

## Files
- `/Users/davec/.local/share/kilo/auth.json`
- `/Users/davec/.local/share/opencode/auth.json`
- `/Users/davec/.config/kilo/opencode/opencode.jsonc`

_Importance: 2 · Confidence: 1_
