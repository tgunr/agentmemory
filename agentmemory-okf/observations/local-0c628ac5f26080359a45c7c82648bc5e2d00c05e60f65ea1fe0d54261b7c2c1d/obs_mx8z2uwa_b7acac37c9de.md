---
type: file_edit
title: Disable email and telegram adapters in worker config
description: Updating /Users/davec/.hermes/profiles/worker/config.yaml
resource: agentmemory://observation/obs_mx8z2uwa_b7acac37c9de
tags: ["YAML configuration", "adapter pattern", "worker profile", "file_edit"]
timestamp: 2026-12-04T12:41:16.522716+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

The tool successfully patched the worker configuration to explicitly disable email and telegram platforms. This ensures that only the default profile handles these communication adapters.

## Facts
- Disabled both email and telegram platforms in the worker profile configuration.
- Updated the configuration comment to reflect that both adapters are disabled.
- The configuration file is located in the Hermes worker profile directory.

## Concepts
- YAML configuration
- adapter pattern
- worker profile

## Files
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
