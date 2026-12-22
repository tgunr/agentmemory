---
type: file_edit
title: Update listing_urls test assertions in test_reddit.py
description: Tool: patch, status ok, lint ok
resource: agentmemory://observation/obs_mxw26w4n_945ac9f91e73
tags: ["unit test", "patch", "Reddit API URL construction", "test assertion", "file_edit"]
timestamp: 2026-12-20T16:27:05.639089+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 5
confidence: 1
---
# Summary

A patch edit modified test assertions for listing_urls in test_reddit.py, replacing expected Reddit API URLs that included limit=100&raw_json=1 parameters with simpler .json URL forms, and added a new test case for the /new endpoint with limit=5. The edit succeeded with clean lint output.

## Facts
- Modified /home/davec/.hermes/kanban/workspaces/t_c9a13b5c/tests/test_reddit.py via patch tool
- Old assertion expected [\"https://reddit.com/r/x/new.json?limit=100&raw_json=1\", \"https://reddit.com/r/x/comments.json?limit=100&raw_json=1\"]
- New assertion expects [\"https://reddit.com/r/x.json\"] for base URL https://reddit.com/r/x
- Added new assertion: https://reddit.com/r/x/new?limit=5 expects [\"https://reddit.com/r/x/new.json?limit=5\"]
- Patch applied successfully in 144ms, lint status ok

## Concepts
- unit test
- patch
- Reddit API URL construction
- test assertion

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/tests/test_reddit.py`

_Importance: 5 · Confidence: 1_
