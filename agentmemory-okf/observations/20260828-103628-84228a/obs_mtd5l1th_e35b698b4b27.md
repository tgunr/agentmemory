---
type: file_edit
title: Failed to remove gateway-switcher statusbar item due to indentation mismatch
description: use-statusbar-items.tsx patch could not match old_string
resource: agentmemory://observation/obs_mtd5l1th_e35b698b4b27
tags: ["statusbar items", "patch edit", "whitespace mismatch", "React statusbar component", "file_edit"]
timestamp: 2026-08-28T16:15:38.354990+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A patch edit attempted to remove the gateway-switcher statusbar item block from use-statusbar-items.tsx but failed because the old_string's whitespace did not match the file's actual content. The system warned that the file was previously read only partially, so a full re-read is needed before any overwrite. The error message incidentally exposed the surrounding code structure around lines 395-414.

## Facts
- Patch attempted to remove the gateway-switcher statusbar item object from coreLeftStatusbarItems by replacing its block plus trailing comma with just a comma
- Edit failed: "Could not find a match for old_string in the file" due to whitespace/indentation mismatch between old_string and actual file content
- Warning: file was previously read with offset/limit pagination; full re-read required before overwriting
- Error output revealed actual file structure around lines 395-414, including the command-center item at line 404 and gateway-switcher block at lines 409-414

## Concepts
- statusbar items
- patch edit
- whitespace mismatch
- React statusbar component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
