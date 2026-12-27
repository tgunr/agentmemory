---
type: FileRead
title: Prusa Slicer Plugin API documentation read
description: Read /tmp/Plugin_API.md describing the Lua plugin system
resource: agentmemory://observation/obs_mupoyrg6_f44ab57a9537
tags: ["Prusa Slicer Plugin API", "Lua plugin development", "manifest.json", "fileread"]
timestamp: 2026-10-01T15:31:07.249562+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Read the Prusa Slicer Plugin API documentation from /tmp/Plugin_API.md. The document explains how to create, structure, and install Lua plugins for Prusa Slicer, including the plugin init CLI command, manifest.json metadata format, and the plugin execution model where each plugin file defines an info variable and execute function.

## Facts
- File read: /tmp/Plugin_API.md - Prusa Slicer Plugin API documentation, first version providing minimal operations to create new objects in Slicer project
- Plugins created via `PrusaSlicer plugin init <id>` CLI subcommand, generating a single Lua hello-world file in a plugin bundle directory
- Plugin anatomy: plugin bundles contain manifest.json metadata and one or more .lua plugin files; each plugin file must define `info` variable and `execute` function
- manifest.json required fields: id, name, license, min_slicer_version, version, author, required_apis; optional fields: description, category, web
- Example manifest: id com.prusa3d.slicer.calibration, license AGPL-3.0-only, min_slicer_version 3.0.0, required_apis {project.plugin: 1.0.0}
- Plugins installed by symlinking/copying bundle to <config_dir>/lua/<bundle-id> and using Plugins -> Rescan in PrusaSlicer

## Concepts
- Prusa Slicer Plugin API
- Lua plugin development
- manifest.json

## Files
- `/tmp/Plugin_API.md`

_Importance: 5 · Confidence: 1_
