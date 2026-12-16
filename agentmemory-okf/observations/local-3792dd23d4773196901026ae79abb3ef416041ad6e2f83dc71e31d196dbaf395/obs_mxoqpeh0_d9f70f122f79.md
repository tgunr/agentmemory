---
type: CommandRun
title: Explore app channels and bundling script
description: Investigating resource directory structure and distribution scripts
resource: agentmemory://observation/obs_mxoqpeh0_d9f70f122f79
tags: ["resource bundling", "release channels", "bash scripting", "distribution scripts", "commandrun"]
timestamp: 2026-12-15T13:31:10.596582+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 3
confidence: 1
---
# Summary

The user explored the directory structure of app channels and inspected the head of the resource bundling script. This provides context on how resources are categorized by release channel and how they are prepared for distribution.

## Facts
- Directory app/channels/ contains: dev, local, oss, preview, stable, no-padding
- The script script/prepare_bundled_resources is a Bash script used for resource distribution in macOS and Linux builds
- prepare_bundled_resources accepts destination_directory and an optional channel argument
- The script supports channel-gated skills via the channel argument

## Concepts
- resource bundling
- release channels
- bash scripting
- distribution scripts

## Files
- `app/channels/`
- `app/channels/oss/icon`
- `script/prepare_bundled_resources`

_Importance: 3 · Confidence: 1_
