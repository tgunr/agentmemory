---
type: Error
title: Patch operation failed on hermes-desktop documentation
description: post_tool_call hook returned error: could not find match for old_string
resource: agentmemory://observation/obs_mxlypjr4_478b75cb8bfc
tags: ["patch operation string matching", "hermes desktop documentation", "file edit rollback on error", "error"]
timestamp: 2026-12-13T14:51:55.840020+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook reported an error when attempting to patch documentation in the hermes-desktop file. The patch could not locate the specified old_string, causing the batch to abort and roll back all changes. The error surfaced contextual snippets around SSH launch failures and release build signing, suggesting the target text may have already been modified or differs from expectations.

## Facts
- Tool call failed with status error and duration 316ms
- Task ID: 0b24be72-44ae-4a5e-80f4-8e047ac6413c
- Two patch operations targeted the file "hermes-desktop"
- First operation failed: old_string did not match any content in the file
- Error suggested nearby sections around lines 352-359 and 120-126 discussing launchctl SSH failures and app.asar signing
- Second operation's old_string was truncated in the output
- The attempted new_string added a section on upgrading to an upstream release tag and restoring the local build after hermes update
- Error message indicates all touched skills were rolled back due to batch abort

## Concepts
- patch operation string matching
- hermes desktop documentation
- file edit rollback on error

## Files
- `hermes-desktop`

_Importance: 5 · Confidence: 1_
