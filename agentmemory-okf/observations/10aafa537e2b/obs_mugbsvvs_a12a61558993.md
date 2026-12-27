---
type: FileRead
title: Read hermes_constants.py path and Node helper section
description: Lines 401-477 show packaged directories, legacy path resolution, and managed Node command helpers.
resource: agentmemory://observation/obs_mugbsvvs_a12a61558993
tags: ["path resolution", "legacy migration", "Node command shims", "subprocess version probe", "fileread"]
timestamp: 2026-09-25T02:12:42.464805+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

This read captured the latter portion of hermes_constants.py, including helpers for resolving packaged skill/MCP directories, honoring populated legacy directories, and locating runnable managed Node tools. The output was truncated while showing _run_version_probe, so its full implementation was not captured.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- Read range started at line 401 with limit 100; output was truncated around line 477.
- get_optional_skills_dir, get_optional_mcps_dir, and get_bundled_skills_dir delegate to _packaged_dir with environment-variable overrides.
- get_hermes_dir returns a populated legacy old_name path when _legacy_path_has_content is true, otherwise returns home/new_subpath.
- iter_hermes_node_dirs returns [node, node/bin] on Windows and [node/bin, node] on POSIX.
- _candidate_node_command_names adds Windows .cmd/.exe variants for shimmed commands such as npm, npx, and node.
- _iter_managed_node_candidates yields existing files and requires executability on POSIX.
- _first_runnable_managed returns the first runnable candidate plus whether a broken candidate was seen.
- _run_version_probe starts a subprocess --version probe and imports windows_hide_flags from hermes_cli._subprocess_compat.

## Concepts
- path resolution
- legacy migration
- Node command shims
- subprocess version probe

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 2 · Confidence: 1_
