---
type: CommandRun
title: Inspect tag state and sidecar logic
description: Searching imgtagplus/server.py for user tag/override handling
resource: agentmemory://observation/obs_muqjidew_4e3becf192a9
tags: ["sidecar metadata", "user overrides", "tag reconciliation", "CRUD testing", "commandrun"]
timestamp: 2026-10-02T05:46:10.661775+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

The user ran grep and sed commands to investigate how user-provided tags and overrides are stored in the sidecar file and handled by the server. This helps understand the precedence between derived tags and user feedback.

## Facts
- Lines 372-478 in imgtagplus/server.py show usage of user_tags and user_overrides from a sidecar object.
- The server implementation extracts user_tags and user_overrides as dictionaries from the sidecar metadata.
- test_tag_crud.py contains tests for feedback application, rescan behavior, and sidecar merging.
- A specific test 'test_rescan_does_not_resurrect_deleted_axis' verifies that human deletions in user_tags persist through rescans.

## Concepts
- sidecar metadata
- user overrides
- tag reconciliation
- CRUD testing

## Files
- `imgtagplus/server.py`
- `tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
