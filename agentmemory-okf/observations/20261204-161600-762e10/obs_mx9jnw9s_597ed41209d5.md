---
type: FileRead
title: Read tagged-integration-notes.md
description: Integration details for Staged Red review system
resource: agentmemory://observation/obs_mx9jnw9s_597ed41209d5
tags: ["atomic file replacement", "Finder tags", "SHA-256 source hashing", "POSIX path mapping", "xattr (extended attributes)", "Staged Red review", "fileread"]
timestamp: 2026-12-04T22:17:30.400281+00:00
source: agentmemory
session_id: 20261204_161600_762e10
importance: 7
confidence: 1
---
# Summary

The file outlines the technical contract for the "Staged Red review" integration. It specifies how private review data (status, hashes, reasons) must be structured in a JSON file to be consumed by a renderer that updates public manifests with visual badges.

## Facts
- The system uses `renderer-tagged.py` to read Finder tags but does not write them.
- A private review writer must maintain `/opt/panelrender/cut-review.json` as a single JSON object mapping POSIX paths to status/reasons/hashes.
- Eligible statuses are `review`, `risky`, and `unverifiable`.
- Valid reason codes include `open_contours`, `self_intersections`, `duplicate_geometry`, `unsupported_entities`, `invalid_geometry`, `small_features`, `disconnected_parts`, `unverifiable`, and `manual_review`.
- Public manifests receive a `review: {"tagged": true}` field; a specific `reason` is only added if the private entry matches status, SHA-256, and recognized reason.
- Atomic file replacement and specific xattr/tag precedence (exclude/Gray) are required.

## Concepts
- atomic file replacement
- Finder tags
- SHA-256 source hashing
- POSIX path mapping
- xattr (extended attributes)
- Staged Red review

## Files
- `/tmp/hermes-verify-panel-audit/tagged-integration-notes.md`

_Importance: 7 · Confidence: 1_
