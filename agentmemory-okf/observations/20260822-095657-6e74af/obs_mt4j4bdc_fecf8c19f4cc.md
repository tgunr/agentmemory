---
type: CommandRun
title: git apply patch check failed in ~/.hermes
description: Attempted to validate /tmp/am_hunk.diff against config.yaml; patch lacked a header.
resource: agentmemory://observation/obs_mt4j4bdc_fecf8c19f4cc
tags: ["git apply --check", "patch header", "unified diff hunk", "commandrun"]
timestamp: 2026-08-22T15:24:36.622107+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A post-tool terminal call tried to check whether a diff could be applied to config.yaml in the ~/.hermes repository. Git rejected the patch because the first hunk had no patch header, so the apply check did not succeed despite a reported exit code of 0.

## Facts
- Ran in ~/.hermes: git apply --include='config.yaml' --check /tmp/am_hunk.diff
- Patch check failed with: error: patch fragment without header at /tmp/am_hunk.diff:1: @@ -666,9 +666,11 @@ quick_commands:
- The command printed "apply check failed"; tool-reported exit_code was 0 because the fallback echo succeeded.

## Concepts
- git apply --check
- patch header
- unified diff hunk

## Files
- `/tmp/am_hunk.diff`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
