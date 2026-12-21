---
type: CommandRun
title: Hermes project registry vs disk reconciliation
description: Python script validating YAML-registered project paths against the filesystem
resource: agentmemory://observation/obs_mtd7k1wd_ec714718d14a
tags: ["project registry", "disk reconciliation", "YAML configuration", "commandrun"]
timestamp: 2026-08-28T17:10:51.034840+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 3
confidence: 1
---
# Summary

A diagnostic Python script reconciled the Hermes project YAML registry against the filesystem, confirming 10 existing project directories while identifying "Aspire" as missing due to an empty path. This verified project path integrity without modifying any files.

## Facts
- Script read ~/.hermes/profiles/cc/projects.yaml and checked os.path.isdir() for each project path
- 10 of 11 registered projects exist on disk; "Aspire" is MISSING with an empty path
- Parent groupings: uv (eufy-e1-magenta, coins, eufy), epoxy (self-leveling-bed, Texas 3 Color, mold-design), root-level (USPIS, uv, epoxy)
- Exit code 0; command was flagged for heredoc script execution and auto-approved by smart approval

## Concepts
- project registry
- disk reconciliation
- YAML configuration

## Files
- `~/.hermes/profiles/cc/projects.yaml`

_Importance: 3 · Confidence: 1_
