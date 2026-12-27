---
type: file_edit
title: Patch api-key-testing skill: add GUI app env var guidance
description: Added third audience (Dock-launched GUI apps) with login-shell caveat and wiring reference
resource: agentmemory://observation/obs_mwa4cgo2_68a50a0c56fa
tags: ["environment variables", "login shell", "launchd daemon", "GUI app environment inheritance", "zshenv vs zshrc", "file_edit"]
timestamp: 2026-11-10T03:16:46.557896+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

Patched the api-key-testing skill to extend its environment-variable guidance beyond interactive shells and daemon services, adding GUI apps as a third audience. GUI apps inherit env only from login shells, so keys must be placed in ~/.zshenv and the app restarted; verification uses a login-shell invocation. A dangling-reference lint warning was emitted because references/client-key-wiring.md does not yet exist.

## Facts
- Skill "api-key-testing" patched successfully with 1 operation applied
- New content adds GUI apps as third audience: Dock-launched apps have no shell env, but spawn a login shell and adopt its environment at startup
- Key must live in ~/.zshenv (read by non-interactive login shells), not ~/.zshrc; app must be fully quit and relaunched
- Verification command: env -u KEY /bin/zsh -l -c 'echo ${#KEY}' should yield non-zero length
- Lint warning: dangling reference to 'references/client-key-wiring.md' which does not exist in skill directory
- Wiring detail reference: api-access → references/client-key-wiring.md

## Concepts
- environment variables
- login shell
- launchd daemon
- GUI app environment inheritance
- zshenv vs zshrc

## Files
- `~/.hermes/skills/api-key-testing`

_Importance: 5 · Confidence: 1_
