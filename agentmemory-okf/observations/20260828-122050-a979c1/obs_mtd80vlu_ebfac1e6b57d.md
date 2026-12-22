---
type: CommandRun
title: List projects from hermes YAML config
description: Python script printed project names and paths from projects.yaml
resource: agentmemory://observation/obs_mtd80vlu_ebfac1e6b57d
tags: ["YAML project configuration", "hermes profiles", "workspace path layout", "commandrun"]
timestamp: 2026-08-28T17:23:56.028507+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 2
confidence: 1
---
# Summary

A Python one-liner loaded the hermes projects YAML config and printed each project's name alongside its resolved path. The output reveals a workspace layout with top-level projects and nested sub-projects under epoxy and uv, useful for understanding the project structure and path conventions.

## Facts
- Projects file: ~/.hermes/profiles/cc/projects.yaml
- 9 projects listed: USPIS, Aspire, coins, uv, eufy, epoxy, self-leveling-bed, Texas 3 Color, mold-design
- USPIS path: /Users/davec/.hermes/profiles/cc/workspace/USPIS
- Self-leveling-bed, Texas 3 Color, and mold-design are sub-projects under epoxy
- eufy is a sub-project under uv
- Most projects live under /Volumes/projects/
- Command exit code: 0, no errors

## Concepts
- YAML project configuration
- hermes profiles
- workspace path layout

## Files
- `~/.hermes/profiles/cc/projects.yaml`

_Importance: 2 · Confidence: 1_
