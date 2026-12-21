---
type: Search
title: Source release resolution functions located in source_releases.py
description: grep on tg/main branch of hermes_cli/source_releases.py
resource: agentmemory://observation/obs_mv2ly5o8_87bc4d65d02e
tags: ["release pointer resolution", "channel-based release targeting", "pointer de referencia de lanzamiento", "search"]
timestamp: 2026-10-10T16:27:40.468707+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 5
confidence: 1
---
# Summary

Searched the Hermes CLI source_releases.py file on the tg/main branch to locate functions and logic related to source release resolution. Found resolve_source_target, resolve_source_release, and the internal _release_pointer helper, along with validation errors for malformed pointers and a note that channel pointers take precedence over GitHub release listings.

## Facts
- Line 75: def resolve_source_target(channel: str, git_cmd=None, cwd=None, *, repository=None) -> SourceTarget
- Line 222: def _release_pointer(channel: str) -> tuple[str | None, str | None]
- Lines 231 and 239 raise ValueError for invalid stable/channel release pointers
- Line 243: def resolve_source_release(channel: str, git_cmd=None, cwd=None, *, repository=None) -> tuple[str | None, str | None]
- Line 247 comment: channel pointers outrank GitHub's release listing; malformed pointers are handled
- Line 257 unpacks tag, pinned_sha from _release_pointer(channel)
- Command exit code: 0

## Concepts
- release pointer resolution
- channel-based release targeting
- pointer de referencia de lanzamiento

## Files
- `hermes_cli/source_releases.py`

_Importance: 5 · Confidence: 1_
