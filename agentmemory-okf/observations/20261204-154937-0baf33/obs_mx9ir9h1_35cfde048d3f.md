---
type: file_edit
title: Add red-tag review badge logic with public-safe reason codes
description: Refactors Finder tag and cut-review.json lookup into validated helpers
resource: agentmemory://observation/obs_mx9ir9h1_35cfde048d3f
tags: ["macOS Finder tags extended attributes", "Samba NUL-terminated xattr", "plistlib parsing", "public-safe reason codes", "SHA-256 source hash verification", "red tag authoritative review badge", "exclude gray tag filtering", "输入数据白名单校验", "file_edit"]
timestamp: 2026-12-04T21:52:07.861050+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 6
confidence: 1
---
# Summary

The edit adds hardened helper functions for reading macOS Finder tags and the private cut-review.json file, then using them to build review badges. Only whitelisted reason codes may leave the private file, and reason text is shown only when the file's SHA-256 digest matches the recorded source_hash, preventing stale or leaky diagnostics. Finder Red remains the sole trigger for a badge, so review records can refine but never create one.

## Facts
- TAG constant remains "user.DosStream.com.apple.metadata:_kMDItemUserTags:$DATA".
- REVIEW_FILE = Path('/opt/panelrender/cut-review.json').
- REASON_TEXT maps 9 fixed reason codes to public-safe descriptions: open_contours, self_intersections, duplicate_geometry, unsupported_entities, invalid_geometry, small_features, disconnected_parts, unverifiable, manual_review.
- finder_tags() reads xattr via os.getxattr with follow_symlinks=False, returns [] on ENODATA/ENOATTR, parses with plistlib.loads, and retries without a trailing NUL if Samba appended one; raises ValueError if result is not a list of strings.
- excluded_tags() matches tag prefix before newline casefolded against "exclude" or "gray"; red_tagged() matches 'red' the same way; excluded(src) wraps them.
- load_review() returns {} on FileNotFoundError and prints a warning to stderr on OSError/ValueError/UnicodeError.
- review_for() treats Finder Red tag as authoritative: records alone never make a badge; requires record status in ('review','risky','unverifiable'), 64-char source_hash, and list of reasons.
- Reasons are converted only through REASON_TEXT whitelist and deduplicated; SHA-256 of the source file must match source_hash for the reason text to appear.
- Tool result: status ok, duration_ms 56, no error.

## Concepts
- macOS Finder tags extended attributes
- Samba NUL-terminated xattr
- plistlib parsing
- public-safe reason codes
- SHA-256 source hash verification
- red tag authoritative review badge
- exclude gray tag filtering
- 输入数据白名单校验

## Files
- `/opt/panelrender/cut-review.json`

_Importance: 6 · Confidence: 1_
