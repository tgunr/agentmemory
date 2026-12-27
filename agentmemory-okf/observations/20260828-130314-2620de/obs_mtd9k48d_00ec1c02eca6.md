---
type: discovery
title: Checked HERMES_PROFILE and projects.yaml registry state
description: Terminal probe of env var and both cc/default project registries
resource: agentmemory://observation/obs_mtd9k48d_00ec1c02eca6
tags: ["project registry", "HERMES_PROFILE", "YAML configuration", "discovery"]
timestamp: 2026-08-28T18:06:53.290250+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

A terminal probe confirmed HERMES_PROFILE is empty and the cc profile maintains a populated projects.yaml registry with active projects spanning CNC/UV printing, software, resin, and more. The output was truncated before confirming whether a default projects.yaml exists, so that remains unverified.

## Facts
- HERMES_PROFILE environment variable is unset/empty
- ~/.hermes/profiles/cc/projects.yaml exists and defines multiple projects
- cc projects include USPIS, Aspire, coins, uv, eufy, epoxy (output truncated, more may follow)
- Project paths resolve under /Users/davec/.hermes/profiles/cc/workspace and /Volumes/projects
- Default ~/.hermes/projects.yaml section was truncated/not visible in output

## Concepts
- project registry
- HERMES_PROFILE
- YAML configuration

## Files
- `~/.hermes/profiles/cc/projects.yaml`
- `~/.hermes/projects.yaml`

_Importance: 3 · Confidence: 1_
