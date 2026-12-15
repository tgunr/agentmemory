---
type: discovery
title: Inspect memory plugin directory
description: Listing available plugins and their descriptions in the memory plugin folder
resource: agentmemory://observation/obs_mxmt2pod_f03ab246dfa6
tags: ["memory plugins", "knowledge tree", "hybrid search", "ByteRover", "RetainDB", "discovery"]
timestamp: 2026-12-14T05:01:58.525645+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 5
confidence: 1
---
# Summary

The agent executed a shell command to list and describe the contents of the memory plugins directory. This identifies the active memory capabilities available to the system, specifically ByteRover and RetainDB.

## Facts
- Located in ~/.hermes/hermes-agent/plugins/memory/
- Plugin 'byterover' is a persistent knowledge tree using the brv CLI
- Plugin 'retaindb' is a cloud memory API with hybrid search and 7 memory types
- Other files present: __init__.py, config_schema.py, query_rewrite.py

## Concepts
- memory plugins
- knowledge tree
- hybrid search
- ByteRover
- RetainDB

## Files
- `~/.hermes/hermes-agent/plugins/memory/byterover`
- `~/.hermes/hermes-agent/plugins/memory/retaindb`

_Importance: 5 · Confidence: 1_
