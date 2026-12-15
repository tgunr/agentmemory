---
type: FileRead
title: Read provider configuration template
description: Viewing references/provider-config-template.md
resource: agentmemory://observation/obs_mxnsjj0f_b09e346954a1
tags: ["provider configuration", "environment variables", "YAML configuration", "multi-profile configuration", "fileread"]
timestamp: 2026-12-14T21:34:49.599358+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 3
confidence: 1
---
# Summary

The user retrieved the provider configuration template to understand the required structure for adding new providers. This template outlines the necessary fields and the requirement to sync configurations across root and profile-specific files.

## Facts
- The template defines fields: provider ID, endpoint URL, secret reference, default model, and name.
- Configuration must be added identically to both root and active-profile config files.
- Secrets must be referenced as environment variable placeholders, not raw tokens.
- Profiles are standalone and not layered.

## Concepts
- provider configuration
- environment variables
- YAML configuration
- multi-profile configuration

## Files
- `references/provider-config-template.md`

_Importance: 3 · Confidence: 1_
