---
type: file_edit
title: Patch product-research skill documentation
description: Updating instructions for AI/LLM plan bundles
resource: agentmemory://observation/obs_mvjlbsir_7439da989512
tags: ["AI/LLM plan bundles", "subscription models", "product research", "dangling reference", "file_edit"]
timestamp: 2026-10-22T13:42:21.948585+00:00
source: agentmemory
session_id: 20261022_083459_a05ab0
importance: 4
confidence: 1
---
# Summary

The product-research skill was updated to provide guidance on handling AI/LLM plan bundles. This helps distinguish between API-only subscriptions and bundled service offerings, though a dangling reference warning was issued for a missing documentation file.

## Facts
- Added specific instruction regarding AI/LLM plan bundles (IDE, cloud agent, or chat app subscriptions).
- Identified `references/ai-plan-bundles.md` within `provider-catalogs` as the location for endpoint tests and bundle maps.
- Maintained exclusion for price monitoring, directing users to `product-price-monitor`.
- Lint warning: `references/ai-plan-bundles.md` is referenced but does not exist in the skill directory.

## Concepts
- AI/LLM plan bundles
- subscription models
- product research
- dangling reference

## Files
- `product-research`

_Importance: 4 · Confidence: 1_
