---
type: Error
title: File search failed
description: Attempted to locate markdown files in skill profiles directory
resource: agentmemory://observation/obs_msaj4n0z_ab9ab0308830
tags: ["file system traversal", "path error", "error"]
timestamp: 2026-08-01T15:31:46.426847+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 2
confidence: 1
---
# Summary

The attempt to search for markdown files within the skill profiles directory failed because the specified path does not exist. This indicates the directory structure for 'cc' skills is either different or not present in the current environment.

## Facts
- Search pattern used: **/*.md
- Target path: /root/.hermes/profiles/cc/skills
- Error: Path not found

## Concepts
- file system traversal
- path error

_Importance: 2 · Confidence: 1_
