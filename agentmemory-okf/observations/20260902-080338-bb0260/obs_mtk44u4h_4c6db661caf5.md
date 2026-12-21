---
type: CommandRun
title: Failed find+sed command in ~/.hermes
description: Shell command to locate config/yaml/json files failed due to sed escaping error
resource: agentmemory://observation/obs_mtk44u4h_4c6db661caf5
tags: ["shell command escaping", "sed substitute delimiter", "find file discovery", "commandrun"]
timestamp: 2026-09-02T13:09:25.500698+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to enumerate configuration files under ~/.hermes and pipe them through sed to prepend a slash, but sed failed because the # delimiter was misinterpreted, likely due to shell escaping of the substitute pattern. The command returned exit code 0 despite the sed error, so no file list was produced.

## Facts
- Command: find ~/.hermes -maxdepth 3 -type f \( -name 'config.*' -o -name '*.yaml' -o -name '*.yml' -o -name '*.json' \) | sed 's#^#/##' | head -200
- Error: sed: 1: "s#^#/##\n": bad flag in substitute command: '#'
- Exit code: 0 (error appeared on stderr; pipeline did not halt)
- Target directory: ~/.hermes, max depth 3
- File patterns sought: config.*, *.yaml, *.yml, *.json

## Concepts
- shell command escaping
- sed substitute delimiter
- find file discovery

## Files
- `~/.hermes`

_Importance: 3 · Confidence: 1_
