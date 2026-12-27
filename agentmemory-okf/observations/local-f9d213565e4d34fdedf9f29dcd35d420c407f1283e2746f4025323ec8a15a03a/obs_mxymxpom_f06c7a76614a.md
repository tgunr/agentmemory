---
type: CommandRun
title: Inspected Hermes terminal backend environment sanitization code
description: Ran sed/grep on ~/.hermes/hermes-agent/terminal_backends/local.py via execute_code
resource: agentmemory://observation/obs_mxymxpom_f06c7a76614a
tags: ["Environment variable sanitization", "Credential scrubbing", "Subprocess environment management", "Hermes agent terminal backend", "commandrun"]
timestamp: 2026-12-22T11:43:21.670107+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The agent read sections of the Hermes local terminal backend to understand how subprocess environments are sanitized. The code reveals a layered security model: always-stripped secrets, conditionally-stripped provider/tool credentials, PATH manipulation to prioritize Hermes user tools, and turn-child environment stamping. This matters because it governs which secrets leak into spawned commands and how credentials are handled across terminal and non-terminal spawn paths.

## Facts
- File inspected: ~/.hermes/hermes-agent/terminal_backends/local.py, lines 400-470 and 680-740
- _sanitize_subprocess_env filters Hermes-managed secrets from subprocess environments for background/PTY spawns, search workers, computer-use driver, and user-script runners
- _terminal_env puts user tools first on PATH (_user_tools_first) and marks env as a turn's child (_make_run_env style)
- hermes_subprocess_env sanitizes non-terminal children with no skill passthrough; Bot/GitHub/remote-compute secrets never pass through; provider/tool credentials only with inherit_credentials=True
- _scrub_credentials removes Tier 1 (always) and Tier 2 provider/tool credentials in place; credential names fold to uppercase for Windows case-insensitive env blocks
- Bootstrap tokens are Tier 1 at call time and strip even under inherit_credentials (issue #161034)
- hermes_subprocess_env setdefault("PYTHONUTF8", "1") for Windows UTF-8 safety on spawned processes

## Concepts
- Environment variable sanitization
- Credential scrubbing
- Subprocess environment management
- Hermes agent terminal backend

## Files
- `~/.hermes/hermes-agent/terminal_backends/local.py`

_Importance: 5 · Confidence: 1_
