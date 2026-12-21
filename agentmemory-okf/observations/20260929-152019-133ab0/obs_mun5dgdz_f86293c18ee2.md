---
type: FileRead
title: Read Hermes gateway run.py session key parsing and binary resolution
description: Lines 2943-2972 of /Users/davec/.hermes/hermes-agent/gateway/run.py (6210 total lines)
resource: agentmemory://observation/obs_mun5dgdz_f86293c18ee2
tags: ["secure binary resolution", "session key parsing", "PATH shadowing vulnerability", "fileread"]
timestamp: 2026-09-29T20:47:08.083506+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Read a section of the Hermes gateway run.py file containing the _resolve_hermes_bin() function, which securely resolves the Hermes CLI binary for update/restart operations by preferring the running interpreter's module over PATH lookups to prevent binary shadowing attacks (#111569). Also captured the _PROFILE_ID_KEY_RE validation regex and the start of _parse_session_key() for parsing agent session keys. The file is large (6210 lines) and the read was truncated.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/gateway/run.py, size 334099 bytes, 6210 lines total
- _resolve_hermes_bin() returns [sys.executable, "-m", "hermes_cli.main"] if hermes_cli module is importable, otherwise falls back to shutil.which("hermes"), else None
- Security rationale documented: module argv must win over PATH to prevent attacker-planted hermes binary shadowing during /update or /restart re-exec (issue #111569)
- _PROFILE_ID_KEY_RE = re.compile(r"^[a-z0-9][a-z0-9_-]{0,63}$")
- _parse_session_key() parses session keys in format agent:{ns}:{platform}:{chat_type}:{chat_id}[:{extra}...]
- Read was truncated; hint suggests continuing at offset=2973

## Concepts
- secure binary resolution
- session key parsing
- PATH shadowing vulnerability

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
