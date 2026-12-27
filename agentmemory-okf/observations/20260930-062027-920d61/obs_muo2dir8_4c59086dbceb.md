---
type: Error
title: Failed to update Hermes model config
description: Attempted global replacement of model name in ~/.hermes/config.yaml was blocked
resource: agentmemory://observation/obs_muo2dir8_4c59086dbceb
tags: ["Hermes config", "model configuration", "security-sensitive configuration", "error"]
timestamp: 2026-09-30T12:10:58.481794+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 2
confidence: 1
---
# Summary

A patch was attempted to update the LongCat model identifier globally in the Hermes configuration. The write was blocked by a safety check, so the configuration change was not applied and must be made manually or via the Hermes config command.

## Facts
- The patch tried to replace all occurrences of meituan/longcat-2.0:free with meituan/longcat-2.5-preview:free in /Users/davec/.hermes/config.yaml.
- The tool refused the write because /Users/davec/.hermes/config.yaml is a security-sensitive configuration file.
- The agent was instructed to edit ~/.hermes/config.yaml directly or use the 'hermes config' command instead.

## Concepts
- Hermes config
- model configuration
- security-sensitive configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
