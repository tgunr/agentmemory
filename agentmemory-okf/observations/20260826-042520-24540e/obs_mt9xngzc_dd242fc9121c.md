---
type: CommandRun
title: Investigate webui deployment state vs home repo tracking
description: Terminal check of ~/.hermes/webui gitignore, symlink, contents, and state dir references
resource: agentmemory://observation/obs_mt9xngzc_dd242fc9121c
tags: ["dotfiles gitignore management", "webui runtime state directory", "HERMES_WEBUI_STATE_DIR", "commandrun"]
timestamp: 2026-08-26T10:10:15.861408+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to understand whether ~/.hermes/webui is tracked, symlinked, or gitignored by the home dotfiles repo, and to inspect its runtime state contents and HERMES_WEBUI_STATE_DIR references. Results show webui is intentionally ignored and untracked, exists as a real directory holding session/auth/cache state, and the webui source references a separate state directory concept.

## Facts
- ~/.hermes/webui is gitignored by the home repo at .gitignore line 2: `/*	webui`
- No files under webui are tracked by the home git repo
- ~/.hermes/webui is a real directory (drwxr-xr-x), NOT a symlink to ~/hermes-webui
- Deploy slot contains runtime state: .login_attempts.json, .pbkdf2_key, .sessions.json, .signing_key, attachments/, bootstrap-8787.log, extension-install-manifest.json, extensions/, last_workspace.txt, models_cache.personal.json, models_cache.ranch.json, projects.json, sessions/, settings.json, workspaces.json
- HERMES_WEBUI_STATE_DIR is referenced in /Users/davec/hermes-webui/bootstrap.py and /Users/davec/hermes-webui/ARCHITECTURE.md

## Concepts
- dotfiles gitignore management
- webui runtime state directory
- HERMES_WEBUI_STATE_DIR

## Files
- `/Users/davec/.hermes/.gitignore`
- `/Users/davec/.hermes/webui`
- `/Users/davec/hermes-webui/bootstrap.py`
- `/Users/davec/hermes-webui/ARCHITECTURE.md`

_Importance: 5 · Confidence: 1_
