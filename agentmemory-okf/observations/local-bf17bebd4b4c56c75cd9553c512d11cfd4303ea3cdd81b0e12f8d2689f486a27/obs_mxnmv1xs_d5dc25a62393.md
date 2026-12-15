---
type: file_edit
title: Update Himalaya documentation
description: Adding details about account configuration and default behavior
resource: agentmemory://observation/obs_mxnmv1xs_d5dc25a62393
tags: ["CLI configuration", "account management", "default configuration behavior", "himalaya", "file_edit"]
timestamp: 2026-12-14T18:55:49.648617+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 4
confidence: 1
---
# Summary

The documentation for the Himalaya tool was updated to include critical information regarding account switching. This prevents breaking external scripts that rely on the default account configuration.

## Facts
- Himalaya config supports multiple [accounts.<name>] blocks
- The 'default = true' flag determines the account used when --account is omitted
- External scripts scraping config follow the default account
- Warning added to check for consumers using 'grep -rn himalaya ~/.hermes/scripts' before changing defaults

## Concepts
- CLI configuration
- account management
- default configuration behavior
- himalaya

## Files
- `references/himalaya.md`

_Importance: 4 · Confidence: 1_
