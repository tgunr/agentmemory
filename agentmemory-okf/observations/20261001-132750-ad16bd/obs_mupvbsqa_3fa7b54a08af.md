---
type: CommandRun
title: Located Kanban rate-limit exit code 75
description: Search in the Hermes agent repository found the Kanban rate-limit exit constant and its CLI usage.
resource: agentmemory://observation/obs_mupvbsqa_3fa7b54a08af
tags: ["Kanban rate-limit exit code", "CLI error handling", "Codex rate limiting", "environment variable cooldown", "commandrun"]
timestamp: 2026-10-01T18:29:13.135086+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 6
confidence: 1
---
# Summary

A grep across the Hermes agent repository found that kanban_db.py defines KANBAN_RATE_LIMIT_EXIT_CODE as 75 and that cli_single_query.py returns this code for provider rate-limit or billing failures. The dispatch file had no matching 75 rate/limit/exit hits, so the exit path appears to live in the single-query CLI and database layer. Auth code also exposes CODEX_RATE_LIMITED_CODE for Codex rate limiting.

## Facts
- hermes_cli/kanban_db.py:306 defines KANBAN_RATE_LIMIT_EXIT_CODE = 75.
- hermes_cli/kanban_db.py:321 reads HERMES_KANBAN_RATE_LIMIT_COOLDOWN_SECONDS through _env_int, defaulting to DEFAULT_RATE_LIMIT_COOLDOWN_SECONDS; the constant is referenced again at line 4503.
- hermes_cli/cli_single_query.py:153 documents that a provider rate-limit or billing wall exits KANBAN_RATE_LIMIT_EXIT_CODE; lines 166-167 and 179-180 import and return it.
- No grep hits containing 75 with rate/limit/exit were found in hermes_cli/kanban_db_dispatch.py before the output separator.
- hermes_cli/auth_constants.py:133 defines CODEX_RATE_LIMITED_CODE = "codex_rate_limited"; hermes_cli/auth.py references it around lines 448 and 2027.

## Concepts
- Kanban rate-limit exit code
- CLI error handling
- Codex rate limiting
- environment variable cooldown

## Files
- `hermes_cli/kanban_db.py`
- `hermes_cli/cli_single_query.py`
- `hermes_cli/kanban_db_dispatch.py`
- `hermes_cli/auth_constants.py`
- `hermes_cli/auth.py`

_Importance: 6 · Confidence: 1_
