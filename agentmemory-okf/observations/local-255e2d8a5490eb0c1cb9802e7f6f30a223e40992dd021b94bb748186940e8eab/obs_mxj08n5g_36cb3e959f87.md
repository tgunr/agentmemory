---
type: Observation
title: Loaded product-research skill for sourcing and pricing
description: Skill metadata and procedure for verifying sources, costs, and fitment
resource: agentmemory://observation/obs_mxj08n5g_36cb3e959f87
tags: ["product research", "sourcing and vendor pricing", "consumable fitment", "tool accessory compatibility", "open-source alternatives", "observation"]
timestamp: 2026-12-11T13:11:27.796994+00:00
source: agentmemory
session_id: local-255e2d8a5490eb0c1cb9802e7f6f30a223e40992dd021b94bb748186940e8eab
importance: 3
confidence: 1
---
# Summary

The agent loaded the product-research skill to guide real-world sourcing and cost research. The skill emphasizes resolving categories, specs, and tool-specific consumable families before searching, and validating compatibility at the model level rather than brand level.

## Facts
- Skill name product-research, version 0.3.0, author Hermes Agent, license MIT, platforms linux/macos/windows.
- Description: verify sources and costs; price a product to make. Tags: Shopping, Research, Sourcing, Vendors, Materials. Related skill: product-price-monitor.
- Use for real sources, URLs, costs for purchasable items/components/materials/consumables, choosing apps/tools, and checking open-source alternatives; do not use for price-change monitoring.
- For AI/LLM plan bundles, load the provider-catalogs skill ai-plan-bundles reference instead of rebuilding the analysis.
- Procedure starts by resolving category and spec-sheet terms from behavior/geometry before searching, and confirming use context such as room, surface, user, and frequency.
- For tool accessories/consumables, resolve the exact machine model and consumable family via manufacturer parts/tech sheets; tip/shank families are physically exclusive (example: Weller WTCPT uses TC201 pencil and screw-in PT tips; Magnastat PT, 900M/T18 bayonet, and 1/4-inch slide-on tips never interchange).
- Treat compatible-with-brand claims as brand-level, not model-level; verify mount type and dimensions against the actual tool before recommending.

## Concepts
- product research
- sourcing and vendor pricing
- consumable fitment
- tool accessory compatibility
- open-source alternatives

_Importance: 3 · Confidence: 1_
