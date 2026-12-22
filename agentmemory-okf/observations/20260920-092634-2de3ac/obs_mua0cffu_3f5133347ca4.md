---
type: Error
title: Failed patch on project.yml - QLSupportedContentTypes mismatch
description: post_tool_call hook, patch tool failure #4
resource: agentmemory://observation/obs_mua0cffu_3f5133347ca4
tags: ["YAML patching", "Quick Look extension", "QLSupportedContentTypes", "project.yml", "error"]
timestamp: 2026-09-20T16:05:21.831816+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

A patch operation on project.yml failed because the old_string did not match the file's actual content. This is the fourth failed attempt to patch this file. The patch intended to add com.autodesk.mac.dxf to QLSupportedContentTypes in both Quick Look extensions and set QLThumbnailMinimumDimension to 0.

## Facts
- Tool: patch, path: project.yml
- Attempted to add com.autodesk.mac.dxf to QLSupportedContentTypes in both thumbnail and preview Quick Look extensions
- Attempted to add QLThumbnailMinimumDimension: 0
- Error: Could not find a match for old_string in the file
- This is failure #4 patching project.yml
- System hint: re-read file fresh, use longer/more unique old_string, or write_file to replace entire file

## Concepts
- YAML patching
- Quick Look extension
- QLSupportedContentTypes
- project.yml

## Files
- `project.yml`

_Importance: 5 · Confidence: 1_
