---
type: file_edit
title: Skill project-new patched to add Samba share mount resolution guidance
description: post_tool_call hook from skill_manage patch operation
resource: agentmemory://observation/obs_mxj62duc_d4f63d6d21e6
tags: ["Samba share mounting", "path resolution", "skill patching", "file verification", "file_edit"]
timestamp: 2026-12-11T15:54:33.492965+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

The skill_manage tool applied a patch to the "project-new" skill, enhancing its source material import guidance. The patch instructs users to verify reachable source paths by checking mounted volumes and resolving Samba share path tails under whatever volume name is actually mounted (such as projects, projects-1, or projects-2), rather than trusting exact volume names from user messages. This improves cross-machine path resolution reliability when importing existing source material.

## Facts
- Tool: skill_manage, action: patch, name: project-new
- Patch expands source path verification to resolve Samba share path tails under actually mounted volumes (e.g., projects, projects-1, projects-2)
- Guidance now includes checking whether a remote machine has the path if it's on another machine
- Operation succeeded: success=true, operations_applied=1, duration_ms=368

## Concepts
- Samba share mounting
- path resolution
- skill patching
- file verification

## Files
- `project-new`

_Importance: 5 · Confidence: 1_
