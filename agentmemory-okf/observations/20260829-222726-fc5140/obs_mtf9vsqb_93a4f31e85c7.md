---
type: FileRead
title: Read profile management and export functions in profiles.py
description: Read lines 2030-2099 of /Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py
resource: agentmemory://observation/obs_mtf9vsqb_93a4f31e85c7
tags: ["profile name resolution", "export/import filtering", "shutil.copytree ignore callable", "secret redaction", "fileread"]
timestamp: 2026-08-30T03:51:30.608551+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 2
confidence: 1
---
# Summary

Read a section of profiles.py containing get_active_profile_name() which resolves the active Hermes profile from HERMES_HOME, and _default_export_ignore() which implements two-tier filtering for profile exports using an allow-list and universal exclusions. The read was truncated at line 2099 where _make_profile_archive() begins, requiring a continuation read at offset 2100.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py, 2560 total lines, 102763 bytes
- Read offset 2030-2099 (70 lines), truncated; hint to use offset=2100 to continue
- get_active_profile_name() infers profile name from HERMES_HOME: returns "default", profile name, or "custom"
- _default_export_ignore() returns a shutil.copytree ignore callable with root-level allow-list and universal exclusions (__pycache__, .sock, .tmp, package.json, package-lock.json)
- Export secrets are scrubbed by _scrub_export_secrets before archive is written
- _make_profile_archive() begins at line 2099

## Concepts
- profile name resolution
- export/import filtering
- shutil.copytree ignore callable
- secret redaction

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py`

_Importance: 2 · Confidence: 1_
