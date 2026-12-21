---
type: CommandRun
title: Discovered Finder tag exclusion logic in panel renderer
description: SSH command inspected render_panels.py exclusion function and panelrender.timer status
resource: agentmemory://observation/obs_mx95pq6p_0a5a9c7ebbdd
tags: ["macOS Finder tags extended attributes", "plistlib parsing", "case-insensitive exclude matching", "Finderタグ 拡張属性", "commandrun"]
timestamp: 2026-12-04T15:47:01.201340+00:00
source: agentmemory
session_id: local-055bbd7cf9eb875d3d657f2d69a9ce1e06cb55e11f1d881b45bd9d79ce7d96ee
importance: 6
confidence: 1
---
# Summary

An SSH command inspected the exclusion logic in render_panels.py, revealing that files are skipped based on macOS Finder tags stored in extended attributes. The code parses the tag plist, tolerates a Samba-appended NUL byte, and excludes any file with a tag matching "exclude" case-insensitively. This is the core business logic determining which design files get processed by the panel renderer.

## Facts
- Command ran via SSH as root@10.1.2.1 against /opt/panelrender/render_panels.py
- The excluded() function reads macOS Finder tags from extended attribute user.DosStream.com.apple.metadata:_kMDItemUserTags:$DATA using os.getxattr
- Tag data is parsed as a plist; Samba-appended trailing NUL is handled by stripping one trailing \0 before plistlib.loads
- A file is excluded if any tag, split on newline and casefolded, equals exactly "exclude"
- Invalid tag data raises ValueError(f"Invalid Finder tags on {src}") unless it ends with NUL
- main() enforces that SRC is /beta/design mount and cache must not be inside source; uses fcntl file lock .scanner.lock
- panelrender.timer status and manifest.json Flow category file listing were also requested but output was truncated

## Concepts
- macOS Finder tags extended attributes
- plistlib parsing
- case-insensitive exclude matching
- Finderタグ 拡張属性

## Files
- `/opt/panelrender/render_panels.py`
- `/beta/design/PanelWebcache/manifest.json`

_Importance: 6 · Confidence: 1_
