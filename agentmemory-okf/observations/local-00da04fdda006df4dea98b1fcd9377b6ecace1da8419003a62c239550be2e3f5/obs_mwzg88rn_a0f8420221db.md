---
type: Error
title: Blocked patch to Hermes config.yaml
description: Attempt to remove a model entry from ~/.hermes/config.yaml was refused by a security guard.
resource: agentmemory://observation/obs_mwzg88rn_a0f8420221db
tags: ["Hermes configuration management", "security-sensitive configuration", "patch tool", "model configuration", "error"]
timestamp: 2026-11-27T20:43:39.491926+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 4
confidence: 1
---
# Summary

An agent attempted to patch a model entry out of ~/.hermes/config.yaml by replacing the line with an empty string. The patch was blocked because Hermes config files are protected from automated modification. The user must edit the config directly or use the supported hermes config command.

## Facts
- The patch tool was called on ~/.hermes/config.yaml with old_string containing DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest and new_string empty.
- The operation failed with status error and message refusing to write to Hermes config file because it is security-sensitive configuration.
- The error advises editing ~/.hermes/config.yaml directly or using the hermes config command instead.

## Concepts
- Hermes configuration management
- security-sensitive configuration
- patch tool
- model configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
