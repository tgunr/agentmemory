---
type: Error
title: Terminal command blocked by unattended safety policy
description: rm -rf flagged as dangerous delete in root path
resource: agentmemory://observation/obs_mxyjyglp_72afa841bd2d
tags: ["unattended mode", "dangerous command approval", "PopClip extension", "error"]
timestamp: 2026-12-22T10:19:57.709264+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

A terminal command combining file listing, find, unzip, and rm -rf was blocked before execution because the delete operation is not allowed on an unattended platform. No files were modified; an alternative approach avoiding recursive deletion is needed.

## Facts
- Command contained `rm -rf /tmp/hpc` which triggered the dangerous-delete guard
- Session runs on unattended platform (api_server) with no user present to approve
- Suggested resolution: set approvals.unattended_mode: approve in config.yaml
- Command intended to list PopClip-related files and extract Hermes.popclipext.zip for inspection

## Concepts
- unattended mode
- dangerous command approval
- PopClip extension

## Files
- `/home/davec/.hermes/kanban/attachments/t_025d5325/Hermes.popclipext.zip`

_Importance: 3 · Confidence: 1_
