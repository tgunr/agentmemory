---
type: discovery
title: Hermes config path resolution for default and develop profiles
description: Terminal command inspecting hermes -p config path output
resource: agentmemory://observation/obs_mupvy2lc_148cb051d693
tags: ["config path resolution", "hermes CLI", "profile configuration", "discovery"]
timestamp: 2026-10-01T18:46:32.350323+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A terminal loop resolved configuration file paths for two hermes profiles (default and develop), showing that the default profile uses a top-level config.yaml while the develop profile uses a nested profiles/develop/config.yaml structure. This clarifies how hermes locates profile-specific configuration files.

## Facts
- hermes -p default config path resolves to /Users/davec/.hermes/config.yaml
- hermes -p develop config path resolves to /Users/davec/.hermes/profiles/develop/config.yaml
- Command ran from /Users/davec with exit code 0 and no errors

## Concepts
- config path resolution
- hermes CLI
- profile configuration

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 3 · Confidence: 1_
