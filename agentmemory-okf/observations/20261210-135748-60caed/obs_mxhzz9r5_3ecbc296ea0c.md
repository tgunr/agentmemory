---
type: file_edit
title: Multiple patches applied to project-new documentation
description: Added source verification, Samba/git guidance, SMB find warning, domain add-ons, and product-line-organization.md content
resource: agentmemory://observation/obs_mxhzz9r5_3ecbc296ea0c
tags: ["documentation patch", "Samba shares", "git config core.sharedRepository", "rsync vs mv", "product-line organization", "CNC domain add-ons", "file_edit"]
timestamp: 2026-12-10T20:16:24.353882+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

Multiple documentation patches were applied to project-new covering safe import practices on shared volumes, Samba/Git configuration gotchas, bounded find usage, and domain add-on extensibility. A new references/product-line-organization.md file was written defining category-to-SKU directory layout for multi-product projects. All operations completed successfully with no errors.

## Facts
- Four patch operations modified the "project-new" document plus one write_file creating product-line-organization.md content
- Patch 1 added guidance to verify source path reachability before importing, check volume mount with ls /Volumes or mount, and use rsync -av never mv
- Patch 2 documented that git init on Samba share may write core.sharedRepository=2 from global config all, advising comparison with sibling repos before correcting to false
- Patch 3 warned against unbounded find across SMB shares (5-minute timeout) and noted Git + Samba core.fsmonitor considerations
- Patch 4 added Domain Add-ons section referencing references/product-line-organization.md for category-to-SKU layout, catalog templates, settings-log, and promotion rule
- The write_file created product-line-organization.md defining <Project>/assets/work/deliverables structure with Category/product-slug directories
- Task ID: 6735ccbd-2f00-4be5-a086-1966f3131df9, tool call ID: call_684151b767dc84ab151347a1, duration 585ms, status ok, no error

## Concepts
- documentation patch
- Samba shares
- git config core.sharedRepository
- rsync vs mv
- product-line organization
- CNC domain add-ons

## Files
- `project-new`
- `references/product-line-organization.md`

_Importance: 5 · Confidence: 1_
