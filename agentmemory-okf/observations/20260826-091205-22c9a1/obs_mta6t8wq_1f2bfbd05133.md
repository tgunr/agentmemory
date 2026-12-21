---
type: FileRead
title: Gateway slash quick-command dispatch with access checks and exec safety
description: Reading gateway/run.py lines 18240-18359: quick_commands dict handling in slash dispatch
resource: agentmemory://observation/obs_mta6t8wq_1f2bfbd05133
tags: ["quick commands", "slash command access control", "shell argument quoting / shlex.quote", "subprocess env sanitization", "sensitive data redaction", "gateway execution safety", "fileread"]
timestamp: 2026-08-26T14:26:41.879962+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 6
confidence: 1
---
# Summary

This section of gateway/run.py implements the dispatch sink for user-defined quick commands, applying the same admin/user slash-access policy that registry-known commands get at the early gate. It documents and mitigates three security concerns: privilege escalation via admin-only quick commands, credential leakage into gateway subprocesses (sanitized env plus output redaction), and shell-quoting hazards when substituting user args into configured exec commands. Exec commands have a 30-second timeout.

## Facts
- Quick commands live in a `quick_commands` dict; non-dict values are coerced to {} before lookup.
- Quick commands are slash capabilities but are never in the command registry, so the earlier gate does not cover them; dispatch applies `self._check_slash_access(source, command)` on the raw typed name so non-admins cannot invoke admin-only quick commands (issue #44727).
- type:exec quick commands run a shell command in the gateway process via `asyncio.create_subprocess_shell`.
- Placeholder substitution: `$1` = whole prompt as one argument, `$@` = each word as its own argument, using `shlex.split` + `shlex.quote`; quoted forms (\"$1\", '$1', \"$@\", '$@') are replaced before bare forms to avoid nesting single quotes inside double quotes.
- Environment is sanitized with `tools.environments.local.build_subprocess_env()` to prevent API key/credential leakage into quick commands.
- Subprocess is bounded by `asyncio.wait_for(proc.communicate(), timeout=30)`; output prefers stdout, falls back to stderr, decoded and stripped.
- Output is additionally redacted using `agent.redact.redact_sensitive_text` when non-empty.

## Concepts
- quick commands
- slash command access control
- shell argument quoting / shlex.quote
- subprocess env sanitization
- sensitive data redaction
- gateway execution safety

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 6 · Confidence: 1_
