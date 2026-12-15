---
type: Error
title: skill_manage tool call failure
description: Failed to update xtool-material-merge skill metadata
resource: agentmemory://observation/obs_mx7e2his_efc9dc782e63
tags: ["JSON parsing error", "skill management", "metadata patching", "error"]
timestamp: 2026-12-03T10:05:21.076992+00:00
source: agentmemory
session_id: local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1
importance: 4
confidence: 1
---
# Summary

An attempt to update the xtool-material-merge skill metadata failed because the operations list was incorrectly formatted as a string. This prevented the application of patches to the skill's header and documentation.

## Facts
- The tool 'skill_manage' returned an error: "operations[0] needs an 'action'."
- The input 'operations' was passed as a stringified JSON array instead of a JSON object/array.
- The intended operation was to patch the 'xtool-material-merge' skill with new metadata and documentation structure.

## Concepts
- JSON parsing error
- skill management
- metadata patching

## Files
- `xtool-material-merge`

_Importance: 4 · Confidence: 1_
