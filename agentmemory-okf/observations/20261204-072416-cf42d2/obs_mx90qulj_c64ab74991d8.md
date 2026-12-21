---
type: file_edit
title: Patched "samba-mount-access" skill with Finder tag handling notes
description: Documented how macOS Finder tags are stored and parsed on Samba-backed Linux files
resource: agentmemory://observation/obs_mx90qulj_c64ab74991d8
tags: ["Finder tags", "extended attributes (xattr)", "Samba file sharing", "binary plist parsing", "plistlib", "os.getxattr", "ENODATA error handling", "skill_manage patch", "file_edit"]
timestamp: 2026-12-04T13:27:55.495816+00:00
source: agentmemory
session_id: 20261204_072416_cf42d2
importance: 5
confidence: 1
---
# Summary

A patch operation updated the "samba-mount-access" skill with a new section documenting how Finder tags are stored as extended attributes on Samba-backed Linux files. The guidance covers the xattr name, binary-plist parsing with a single trailing NUL tolerance, Finder color encoding, and strict error handling that should not silently publish files with unreadable tags. This codifies hard-won platform-specific knowledge so future scans handle metadata correctly.

## Facts
- Tool: skill_manage, action "patch", on skill named "samba-mount-access"; returned success with 1 operation applied.
- New documentation section: "Finder tags on Samba-backed Linux files", inserted before the existing "## Pitfalls" heading.
- Finder tags on the native server may be stored in the xattr `user.DosStream.com.apple.metadata:_kMDItemUserTags:$DATA` as a binary plist followed by one NUL byte.
- Read via `os.getxattr`; try `plistlib.loads` on the raw bytes first, then retry without exactly one trailing NUL.
- Warning: stripping all trailing NULs can damage legitimate plist bytes.
- A Finder color is encoded after a newline in each tag string.
- Treat ENODATA as "no tags", but fail a scan on other xattr or parse errors rather than silently publishing excluded files.
- Duration 694 ms; no error message; task_id sa-0-0e57d39a.

## Concepts
- Finder tags
- extended attributes (xattr)
- Samba file sharing
- binary plist parsing
- plistlib
- os.getxattr
- ENODATA error handling
- skill_manage patch
- macOS metadata on Linux

## Files
- `samba-mount-access`

_Importance: 5 · Confidence: 1_
