---
type: CommandRun
title: List apps directory and search for "Edit Project" string
description: Inspection of ~/.hermes/hermes-agent/apps
resource: agentmemory://observation/obs_mxyhh6n5_6fc232b5126c
tags: ["grep search", "hermes-agent apps", "commandrun"]
timestamp: 2026-12-22T09:10:32.417898+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 0.9
---
# Summary

Searched the hermes-agent apps directory for the string "Edit Project" to locate related UI code. The search returned no matches; only the top-level app subdirectories were listed.

## Facts
- apps directory contains: bootstrap-installer, desktop, docs, shared
- grep for "Edit Project" across *.tsx, *.ts, *.md returned no matching files

## Concepts
- grep search
- hermes-agent apps

## Files
- `~/.hermes/hermes-agent/apps`

_Importance: 2 · Confidence: 0.9_
