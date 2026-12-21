---
type: CommandRun
title: Inspected Hermes config and plugins directory
description: Ran hermes config queries and listed ~/.hermes/plugins
resource: agentmemory://observation/obs_mtlozs7b_5362b7ab9000
tags: ["Hermes config CLI", "inference configuration", "Hermes plugins", "commandrun"]
timestamp: 2026-09-03T15:41:07.843290+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 2
confidence: 1
---
# Summary

The terminal command checked whether an inference configuration key existed and inspected available plugins. The inference key is unset, and the plugin directory contains an observer plugin file plus an image_gen entry.

## Facts
- hermes config get inference returned "Config key not set: inference".
- hermes config get showed usage requiring a key, with examples hermes config get model and hermes config get terminal.backend.
- The command exited with code 0 in cwd /Users/davec.
- ls ~/.hermes/plugins listed agentmemory_observer, agentmemory_observer.py, and image_gen.

## Concepts
- Hermes config CLI
- inference configuration
- Hermes plugins

## Files
- `~/.hermes/plugins`

_Importance: 2 · Confidence: 1_
