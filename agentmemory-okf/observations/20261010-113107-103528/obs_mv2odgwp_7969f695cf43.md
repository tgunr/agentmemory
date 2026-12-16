---
type: CommandRun
title: Inspect Hermes configuration and project directory
description: Checking metadata and project structure in Hermes support directory
resource: agentmemory://observation/obs_mv2odgwp_7969f695cf43
tags: ["Hermes configuration", "project directory mapping", "filesystem metadata", "commandrun"]
timestamp: 2026-10-10T17:35:34.102246+00:00
source: agentmemory
session_id: 20261010_113107_103528
importance: 3
confidence: 1
---
# Summary

The user inspected the Hermes application support files to determine the current project directory and profile status. The command confirmed the primary directory is located on /Volumes/davec and provided a directory listing for the 3D projects volume.

## Facts
- project-dir.json points to /Volumes/davec
- active-profile.json was last modified on Aug 29 2026
- backend-ownership.json was last modified on Oct 10 2026
- Listing of /Volumes/projects/3D shows various directories and a .3mf file

## Concepts
- Hermes configuration
- project directory mapping
- filesystem metadata

## Files
- `~/Library/Application Support/Hermes/project-dir.json`
- `~/Library/Application Support/Hermes/active-profile.json`
- `~/Library/Application Support/Hermes/backend-ownership.json`

_Importance: 3 · Confidence: 1_
