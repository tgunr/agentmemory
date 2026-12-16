---
type: FileRead
title: Read Hermes configuration file
description: Exploring /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mufmjz3r_a522ae087c09
tags: ["AI agent configuration", "Model provider orchestration", "YAML configuration", "fileread"]
timestamp: 2026-09-24T14:25:56.338358+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 4
confidence: 1
---
# Summary

The user inspected the Hermes configuration file to understand service providers and model settings. The file contains detailed settings for vision, compression, and various auxiliary AI modules.

## Facts
- Discovery is enabled with a 3600s refresh interval.
- Vision provider is set to 'kilocode' using 'stepfun/step-3.7-flash:free'.
- Compression uses 'apple-fm' provider at http://localhost:8001/v1.
- Various auxiliary services (skills_hub, approval, mcp, title_generation, etc.) are configured with 'auto' provider and empty model/URL fields.

## Concepts
- AI agent configuration
- Model provider orchestration
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
