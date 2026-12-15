---
type: discovery
title: Explore Biome directory structure
description: Inspecting ~/Library/Biome for data storage patterns
resource: agentmemory://observation/obs_mxogpanw_fbfa869c68d1
tags: ["data storage architecture", "telemetry indexing", "event streaming", "on-device intelligence", "discovery"]
timestamp: 2026-12-15T08:51:09.500764+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 4
confidence: 1
---
# Summary

The user inspected the contents and structure of the Biome library directory. This reveals a sophisticated data orchestration system with specific categories for intelligence platform entities, telemetry indexes, and restricted data streams related to Siri, Safari, and device telemetry.

## Facts
- The directory ~/Library/Biome consumes approximately 1.0G of disk space.
- Subdirectories include databases, streams, compute, sets, sync, and FlexibleStorage.
- Database examples: IntelligencePlatform.Entity, IntelligenceFlow.Telemetry.Indexes, Siri.PostSiriEngagement.Indexes.
- Stream examples: ProactiveHarvesting.Siri.Query, Device.Wireless.Bluetooth, Safari.WebPagePerformance, and Siri.PrivateLearning.SELFEvent.

## Concepts
- data storage architecture
- telemetry indexing
- event streaming
- on-device intelligence

## Files
- `~/Library/Biome`
- `~/Library/Biome/databases`
- `~/Library/Biome/streams`

_Importance: 4 · Confidence: 1_
