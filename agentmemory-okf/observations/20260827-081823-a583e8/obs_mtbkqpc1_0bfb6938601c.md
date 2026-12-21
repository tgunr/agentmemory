---
type: file_edit
title: Change memory provider to builtin in Hermes config
description: /Users/davec/.hermes/profiles/personal/config.yaml
resource: agentmemory://observation/obs_mtbkqpc1_0bfb6938601c
tags: ["configuration file", "memory provider", "YAML config", "file_edit"]
timestamp: 2026-08-27T13:44:23.999287+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A patch operation modified the Hermes personal profile configuration by changing the memory provider setting from agentmemory to builtin. The replacement occurred at line 456 of config.yaml and passed lint validation successfully.

## Facts
- Replaced provider value from "agentmemory" to "builtin" in config.yaml
- Edit applied at line 456 using patch mode replace with replace_all=true
- Lint check passed with status ok
- File modified: /Users/davec/.hermes/profiles/personal/config.yaml

## Concepts
- configuration file
- memory provider
- YAML config

## Files
- `/Users/davec/.hermes/profiles/personal/config.yaml`

_Importance: 5 · Confidence: 1_
