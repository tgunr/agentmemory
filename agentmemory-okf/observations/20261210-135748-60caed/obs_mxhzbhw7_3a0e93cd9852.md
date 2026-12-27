---
type: CommandRun
title: Queried Hermes projects database and verified /Volumes/projects
description: Terminal command listing projects and checking directory writability
resource: agentmemory://observation/obs_mxhzbhw7_3a0e93cd9852
tags: ["SQLite database query", "project hierarchy", "filesystem writability check", "プロジェクト管理", "commandrun"]
timestamp: 2026-12-10T19:57:55.159879+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Hermes projects SQLite database to list all projects and their metadata, then verified that /Volumes/projects exists and is writable. The output reveals the project hierarchy including parent-child relationships and archived status, establishing the filesystem layout for the Hermes system.

## Facts
- Command ran via terminal tool with exit_code 0, status ok, duration 835ms
- SQLite database at ~/.hermes/projects.db contains 22 projects with columns id, slug, name, primary_path, parent_id, archived
- Projects include CRS Swag (archived), CTC, DXF, Designs, Develop, Equipment, Eviction (archived), Factor, Hermes, HermesAgent (child of Hermes), Home Directory, Ideas, Laser (child of Designs), Multiboard, Onefinity (child of Equipment), OpenWarp, P3 (child of Equipment), Products, Software, Systems, WebSite, Xtool Studio (child of Software), imgtagplus
- /Volumes/projects directory exists and is writable (WRITABLE confirmed via .probe test)

## Concepts
- SQLite database query
- project hierarchy
- filesystem writability check
- プロジェクト管理

## Files
- `~/.hermes/projects.db`
- `/Volumes/projects`

_Importance: 5 · Confidence: 1_
