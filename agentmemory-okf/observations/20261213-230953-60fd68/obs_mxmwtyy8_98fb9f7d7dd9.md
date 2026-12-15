---
type: CommandRun
title: Search for PluginContext definition
description: Grep search for interface usage and definition in the codebase
resource: agentmemory://observation/obs_mxmwtyy8_98fb9f7d7dd9
tags: ["plugin architecture", "TypeScript interfaces", "plugin registration pattern", "commandrun"]
timestamp: 2026-12-14T06:47:09.104057+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent executed a grep command to locate the definition and usage of the `PluginContext` interface. This revealed the specific properties and methods available to plugins, such as contribution registration and settings page management.

## Facts
- The interface `PluginContext` is defined in `apps/desktop/src/contrib/plugin.ts`
- `PluginContext` includes `source` (string), `register` (function), `registerMany` (function), and `registerSettingsPage` (optional/function)
- One usage was found in `apps/desktop/src/lib/keybinds/contributed-actions.test.ts`

## Concepts
- plugin architecture
- TypeScript interfaces
- plugin registration pattern

## Files
- `apps/desktop/src/contrib/plugin.ts`
- `apps/desktop/src/lib/keybinds/contributed-actions.test.ts`

_Importance: 5 · Confidence: 1_
