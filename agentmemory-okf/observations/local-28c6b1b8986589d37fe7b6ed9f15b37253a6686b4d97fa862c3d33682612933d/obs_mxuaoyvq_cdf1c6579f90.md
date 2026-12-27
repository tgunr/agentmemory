---
type: Search
title: Search for hermes:// URL scheme usage and requestComposerInsert references
description: Explored deep-link scheme documentation across Hermes Desktop and docs
resource: agentmemory://observation/obs_mxuaoyvq_cdf1c6579f90
tags: ["deep link URL scheme", "hermes:// protocol", "desktop plugin SDK", "search"]
timestamp: 2026-12-19T10:49:33.590049+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

A repository-wide search enumerated the hermes:// deep-link scheme surface across documentation: skills, plugins, MCP servers, launch, and desktop-plugin SDK actions. The second part of the command searched for requestComposerInsert in the desktop source but produced no visible results in the truncated output.

## Facts
- hermes:// scheme is registered by Hermes Desktop and documented in apps/docs/content/en/user-guide/features/plugins.md
- Supported deep links include hermes://skill/install?identifier=..., hermes://plugin/install?catalog|repo=..., hermes://mcp/install?name=...&config=..., hermes://launch, and index-network intent links
- Legacy hermes://plugin-agent/... and hermes://plugin-desktop/... URLs route into the same install dialog
- hermes://launch is an open-only link that never pre-fills, navigates, or opens a dialog
- Marketplace "Install in Hermes" buttons use source-qualified hermes://skill/install?identifier=... links
- The grep for requestComposerInsert in apps/desktop/src returned no visible matches in the truncated output

## Concepts
- deep link URL scheme
- hermes:// protocol
- desktop plugin SDK

## Files
- `apps/docs/content/en/user-guide/features/skills.md`
- `apps/docs/content/en/user-guide/features/plugins.md`
- `apps/docs/content/en/user-guide/desktop.md`
- `apps/docs/content/en/developer-guide/desktop-plugin-sdk.md`
- `apps/docs/content/en/reference/mcp-config-reference.md`

_Importance: 3 · Confidence: 1_
