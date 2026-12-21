---
type: CommandRun
title: Extracted parse_partial_compress_args implementation
description: grep output from hermes_cli/partial_compress.py lines 21-50
resource: agentmemory://observation/obs_munxjyl8_c681f56d5081
tags: ["argument parsing", "CLI command handling", "partial compression", "hermes_cli", "commandrun"]
timestamp: 2026-09-30T09:56:00.857185+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Ran a grep via execute_code to inspect the parse_partial_compress_args function, which handles argument parsing for the /compress command's partial mode. The output confirms the function supports boundary-aware keep specifications and delegates unrecognized input as a focus topic for full compression. This matters for understanding how the compress CLI interprets user arguments.

## Facts
- Function parse_partial_compress_args(raw_args: str) -> Tuple[bool, int, Optional[str]] is defined at line 21 of partial_compress.py
- It parses the argument string after /compress into (partial, keep_last, focus_topic)
- Supported boundary-aware forms: "here [N]", "up to here [N]", "--keep N", "-k N", "--keep=N"
- If input is empty or unrecognized, returns (False, DEFAULT_KEEP_LAST, text or None)
- Function extract_compress_flags starts at line 50 and strips --preview/--dry-run/--aggressive flags
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/partial_compress.py

## Concepts
- argument parsing
- CLI command handling
- partial compression
- hermes_cli

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/partial_compress.py`

_Importance: 5 · Confidence: 1_
