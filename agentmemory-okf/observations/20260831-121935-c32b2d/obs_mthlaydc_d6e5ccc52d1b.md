---
type: CommandRun
title: Checked project directories and mount type for CarltonCrafted
description: Verified CarltonCrafted exists, Leveler missing, and projects is a Samba mount
resource: agentmemory://observation/obs_mthlaydc_d6e5ccc52d1b
tags: ["Samba mount", "SMB/CIFS network file system", "project directory structure", "commandrun"]
timestamp: 2026-08-31T18:46:45.884038+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

A terminal command was run to inspect two project paths and determine whether /Volumes/projects is local or network-backed. CarltonCrafted was found with standard project subdirectories, while Leveler was not present at the expected path. The mount output confirms /Volumes/projects is an SMB share mounted by user davec.

## Facts
- CarltonCrafted exists at /Volumes/projects/CarltonCrafted
- CarltonCrafted subdirectories: archive, assets, deliverables, design, marketing, notes, output, production, toolpaths
- Leveler does not exist at /Volumes/projects/Epoxy/Leveler
- /Volumes/projects is mounted via smbfs (Samba) from //davec@SAMBA/projects

## Concepts
- Samba mount
- SMB/CIFS network file system
- project directory structure

## Files
- `/Volumes/projects/CarltonCrafted`
- `/Volumes/projects/Epoxy/Leveler`

_Importance: 3 · Confidence: 1_
