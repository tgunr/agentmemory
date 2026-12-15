---
type: decision
title: Project Migration Cleanup and Git Strategy
description: User instructions for handling empty directories and untracked files during migration
resource: agentmemory://observation/obs_mtby2lmt_71eb5d386858
tags: ["git untracked files", "directory cleanup", "project migration", "decision"]
timestamp: 2026-08-27T19:57:34.081041+00:00
source: agentmemory
session_id: 20260827_145023_812f79
importance: 5
confidence: 0.9
---
# Summary

The user provided explicit instructions on how to handle the aftermath of a project migration. The empty source folder is to be removed from the filesystem, and the new files in the TiltPal repo should remain untracked for now.

## Facts
- The empty directory /Volumes/projects/Epoxy/Leveler should be deleted using rm -rf.
- Untracked files moved into the TiltPal git repository should be left untracked; do not commit them.

## Concepts
- git untracked files
- directory cleanup
- project migration

## Files
- `/Volumes/projects/Epoxy/Leveler`

_Importance: 5 · Confidence: 0.9_
