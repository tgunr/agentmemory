---
type: CommandRun
title: Patch apply check failed for config.yaml at line 666
description: Git apply --check on /tmp/am_patch.diff against ~/.hermes/config.yaml reported the patch did not apply
resource: agentmemory://observation/obs_mt4j4fm4_cba57f3c07f8
tags: ["git apply --check", "unified diff patch application", "patch context mismatch / conflict resolution", "config.yaml drift", "commandrun"]
timestamp: 2026-08-22T15:24:42.120778+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

The agent tried to validate an automated patch against the Hermes config by generating a unified diff from /tmp/am_hunk.diff and running git apply --check. Validation failed because the target context at config.yaml:666 no longer matched, meaning the working config had diverged from the patch's assumptions. The fix is to inspect the current config around that line and rebase the hunk manually before retrying.

## Facts
- Command ran in ~/.hermes and built /tmp/am_patch.diff by prepending diff headers to the contents of /tmp/am_hunk.diff.
- git apply --check /tmp/am_patch.diff failed with "error: patch failed: config.yaml:666" and "error: config.yaml: patch does not apply".
- The script echoed "apply check failed" because the check returned non-zero; overall exit code was 0, so the failure was masked at the shell level.
- No changes were written — only --check validation was performed, so config.yaml remains unmodified.

## Concepts
- git apply --check
- unified diff patch application
- patch context mismatch / conflict resolution
- config.yaml drift

## Files
- `/tmp/am_patch.diff`
- `/tmp/am_hunk.diff`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
