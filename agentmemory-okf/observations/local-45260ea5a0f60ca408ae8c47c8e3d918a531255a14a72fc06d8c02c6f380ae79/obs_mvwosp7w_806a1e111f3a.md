---
type: FileRead
title: Read canonical.py contract definitions
description: Lines 72-101 of 579 in tui_gateway/contracts/canonical.py
resource: agentmemory://observation/obs_mvwosp7w_806a1e111f3a
tags: ["canonical_method", "session mutation", "Python class definition", "fileread"]
timestamp: 2026-10-31T17:40:29.991238+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

Read a section of the canonical Python contract file showing session mutation parameter/result classes and a registered canonical method. This defines the ACP-style session mutation schema used by the Hermes agent, including operation validation references and revision tracking for edits.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/canonical.py
- Total lines: 579, file size: 20610 bytes
- SessionMutateParams class: fields session_id (str), request_id (str), expected_revision (int), operation (str), payload (dict[str, JsonValue]), expected_generation (int | None)
- SessionMutateResult class: committed mutation receipt plus operation projection including title, archived, branched_session_id, compress status/lines; revision absent only on read-only compress preview
- canonical_method registers "prompt.resolve_unknown" with PromptResolveUnknownParams and AdmissionStatus result

## Concepts
- canonical_method
- session mutation
- Python class definition

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/canonical.py`

_Importance: 3 · Confidence: 1_
