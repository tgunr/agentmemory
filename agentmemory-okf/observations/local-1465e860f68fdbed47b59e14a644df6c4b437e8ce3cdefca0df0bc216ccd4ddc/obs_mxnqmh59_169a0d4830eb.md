---
type: file_edit
title: Implement defensive filtering for excluded designs
description: Patching index.php to filter out 'gray' or 'exclude' tagged files
resource: agentmemory://observation/obs_mxnqmh59_169a0d4830eb
tags: ["regex filtering", "defensive programming", "PHP array manipulation", "data sanitization", "file_edit"]
timestamp: 2026-12-14T20:41:07.917798+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 6
confidence: 1
---
# Summary

The user patched index.php to include a defensive filtering layer. This ensures that even if the manifest is stale, designs tagged with 'gray' or 'exclude' are stripped from the UI components.

## Facts
- Added a loop to iterate through $categories to filter out designs containing 'gray' or 'exclude' in their filename via regex.
- The filter prevents stale manifest files from showing excluded designs in the grid, thumbnails, or category counts.
- Recalculates category counts and updates category thumbnails if the original thumbnail is no longer valid after filtering.
- Filters out empty categories where count is 0 using array_filter.

## Concepts
- regex filtering
- defensive programming
- PHP array manipulation
- data sanitization

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 6 · Confidence: 1_
