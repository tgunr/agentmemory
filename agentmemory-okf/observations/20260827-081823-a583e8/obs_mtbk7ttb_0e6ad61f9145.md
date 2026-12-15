---
type: Search
title: Search config.yaml for memory and provider patterns
description: Investigating provider configurations and memory settings in .hermes/config.yaml
resource: agentmemory://observation/obs_mtbk7ttb_0e6ad61f9145
tags: ["configuration management", "provider architecture", "memory allocation", "config.yaml", "search"]
timestamp: 2026-08-27T13:29:43.339828+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A search was performed on the Hermes configuration file to identify memory allocations and provider settings. This reveals the current architecture of model providers and local/cloud resource configurations.

## Facts
- The file /Users/davec/.hermes/config.yaml contains multiple provider definitions: nous, kilocode, openrouter, and apple-fm.
- The API endpoint for the primary provider is http://localhost:8001/v1.
- container_memory is set to 5120.
- auto_local_for_private_urls is enabled (true).
- cloud_provider is set to browser-use.

## Concepts
- configuration management
- provider architecture
- memory allocation
- config.yaml

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
