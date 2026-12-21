---
type: file_edit
title: Patched hermes-desktop docs for projects popup filtering
description: skill_manage tool applied a patch operation to hermes-desktop
resource: agentmemory://observation/obs_mxaepo61_f433674c3f75
tags: ["documentation patch", "status-bar projects popup", "projectTree filtering by profile", "buildProjectHierarchyMenuItems", "all-profiles mode", "file_edit"]
timestamp: 2026-12-05T12:46:41.305284+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook captured the result of a skill_manage patch operation on hermes-desktop. The patch appends documentation describing a UI issue where the status-bar projects popup becomes unwieldy in all-profiles mode because it shows projects from every profile, along with a recommended filtering approach. The operation completed successfully with no errors.

## Facts
- Tool used: skill_manage with action "patch" on target "hermes-desktop"
- Operation succeeded: operations_applied=1, success=true
- Patch adds documentation explaining that in all-profiles mode the status-bar projects popup renders projects from every profile and should be narrowed to the current profile
- Recommended fix: filter projectTree rows where profile is unset or equals $activeGatewayProfile, gate hidden on the filtered list, pass filtered list to buildProjectHierarchyMenuItems
- Task ID: f57eac40-42b3-47e1-9757-dec922978cb7, Tool call ID: call-f6feab2a-8770-4930-a6d8-a471ea771d44

## Concepts
- documentation patch
- status-bar projects popup
- projectTree filtering by profile
- buildProjectHierarchyMenuItems
- all-profiles mode

## Files
- `hermes-desktop`

_Importance: 5 · Confidence: 1_
