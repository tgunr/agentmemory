---
type: file_edit
title: Changed memory provider from agentmemory to builtin in ranch config
description: /Users/davec/.hermes/profiles/ranch/config.yaml
resource: agentmemory://observation/obs_mtbkqot5_324b53d523f1
tags: ["configuration management", "memory provider", "file_edit"]
timestamp: 2026-08-27T13:44:23.318936+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A patch operation updated the Hermes profile configuration file, switching the memory provider from "agentmemory" to "builtin". The edit was validated with no lint errors. This changes how memory persistence is handled for the ranch profile.

## Facts
- Replaced "provider: agentmemory" with "provider: builtin" using patch tool mode replace_all
- Change applied at line 455 of config.yaml
- Lint status: ok, patch success: true

## Concepts
- configuration management
- memory provider

## Files
- `/Users/davec/.hermes/profiles/ranch/config.yaml`

_Importance: 5 · Confidence: 1_
