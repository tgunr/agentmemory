---
type: CommandRun
title: Safari containers and Chrome installation check
description: macOS system reconnaissance for browsers and Safari extensions
resource: agentmemory://observation/obs_mxvum7mc_407d043dca07
tags: ["macOS Safari extensions", "Safari containers", "~/Library/Containers", "browser detection", "Google Chrome installation", "commandrun"]
timestamp: 2026-12-20T12:55:03.442294+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 3
confidence: 1
---
# Summary

The terminal command enumerated Safari-related containers in ~/Library/Containers and checked whether Google Chrome is installed. Several Safari app containers and extensions were found, including two com.agent.super.extension.safari entries indicating an agent-associated Safari extension. Chrome was confirmed installed at /Applications. The head -0 portion failed because BSD head does not accept a zero line count, but the overall command succeeded.

## Facts
- Multiple Safari-related containers exist in ~/Library/Containers, including com.apple.Safari and several Safari extensions
- Containers com.agent.super.extension.safari and com.agent.super.extension.safari.Extension were found, suggesting an agent Safari extension
- Google Chrome.app is installed at /Applications/Google Chrome.app (chrome-installed echoed)
- head -0 is not supported on this BSD system, producing "head: illegal line count -- 0"
- Command exit code was 0 despite the head error

## Concepts
- macOS Safari extensions
- Safari containers
- ~/Library/Containers
- browser detection
- Google Chrome installation

## Files
- `~/Library/Containers`
- `/Applications/Google Chrome.app`

_Importance: 3 · Confidence: 1_
