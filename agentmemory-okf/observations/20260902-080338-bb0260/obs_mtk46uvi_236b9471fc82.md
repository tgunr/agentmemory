---
type: CommandRun
title: Discovered Hermes config files under ~/.hermes
description: Python os.walk search for config*.{yaml,yml,json} in ~/.hermes
resource: agentmemory://observation/obs_mtk46uvi_236b9471fc82
tags: ["config file discovery", "Hermes configuration", "directory traversal", "commandrun"]
timestamp: 2026-09-02T13:10:59.784964+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 4
confidence: 1
---
# Summary

A Python script walked ~/.hermes and printed all files whose names start with "config" and end in .yaml, .yml, or .json. The primary application config is /Users/davec/.hermes/config.yaml, with per-profile configs under ~/.hermes/profiles/. Several node_modules matches were also returned but are likely unrelated to Hermes configuration.

## Facts
- Command exited with code 0 and no errors
- Main Hermes config located at /Users/davec/.hermes/config.yaml
- Profile configs exist under /Users/davec/.hermes/profiles/{personal,develop,ranch,shop,default,ai,cc,ollama,systems}/config.yaml
- State-snapshot configs found for profiles ollama and a pre-update snapshot at 20260616-162211
- Additional config.yml/json files exist in node_modules and hermes-agent directories (likely third-party noise)
- Target user home directory is /Users/davec

## Concepts
- config file discovery
- Hermes configuration
- directory traversal

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
