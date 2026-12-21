---
type: CommandRun
title: Inspected Hermes default model and cloud fallback logic
description: Searched ~/.hermes/hermes-agent/hermes_cli/models.py for fallback_providers, cloud_provider, kilo, hy3, and default model references
resource: agentmemory://observation/obs_mta71mi7_a8a7176f0d14
tags: ["Hermes agent model selection", "fallback_providers", "cloud fallback", "Tencent Hy3 models", "Kilo Code gateway", "provider registry", "commandrun"]
timestamp: 2026-08-26T14:33:12.748982+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The agent investigated how Hermes selects a model when no model block is configured and whether a cloud fallback exists. The grep revealed many Hy3 model variants and Kilo Code provider entries, but did not conclusively show the default-selection or fallback mechanism.

## Facts
- Command changed to ~/.hermes/hermes-agent and grepped hermes_cli/models.py for fallback_providers, cloud_provider, kilo, hy3, and default model patterns.
- Model references include tencent/hy3 at lines 124 and 302, hy3-preview at lines 478 and 608, and hy3-free at lines 559 and 574.
- A kilocode model list begins around line 614, ProviderEntry defines tencent-tokenhub at line 1227 and kilocode at line 1246, and alias kilo maps to kilocode at line 1433.
- A comment near line 1179 describes a safe default chosen to maximize model quality, but the matched output did not show explicit fallback-provider logic.

## Concepts
- Hermes agent model selection
- fallback_providers
- cloud fallback
- Tencent Hy3 models
- Kilo Code gateway
- provider registry

## Files
- `~/.hermes/hermes-agent/hermes_cli/models.py`

_Importance: 4 · Confidence: 1_
