---
type: Observation
title: Created quicklook-extensions skill with Swift diagnostic scripts
description: skill_manage created skill content and wrote scripts/qlthumb.swift and scripts/checkext.swift
resource: agentmemory://observation/obs_mw6s8lbz_f31e7da88d8b
tags: ["Quick Look extensions", "macOS debugging", "QLThumbnailGenerator", "skill authoring conventions", "observation"]
timestamp: 2026-11-07T19:14:32.059657+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

The skill_manage tool applied three operations for the quicklook-extensions skill: skill content creation and two Swift diagnostic scripts. The scripts provide GUI-independent alternatives to qlmanage -p and qlmanage -t, which fail or hang on macOS 26+ for extension-based preview types. Lint output flagged advisory authoring-convention issues (missing author, license, and When-to-Use section) but did not block the write.

## Facts
- Created skill "quicklook-extensions" in category macos describing Quick Look extension debugging on macOS 26+
- Wrote scripts/qlthumb.swift — QLThumbnailGenerator-based thumbnail oracle that avoids qlmanage -t hangs
- Wrote scripts/checkext.swift — verifies installed Quick Look .appex principal class without GUI via dlopen
- Lint warnings: missing frontmatter author, missing frontmatter license, missing "## When to Use" section
- qlmanage -p is useless on macOS 26+ for extension-based types; real oracle is log show predicate on extension process

## Concepts
- Quick Look extensions
- macOS debugging
- QLThumbnailGenerator
- skill authoring conventions

## Files
- `scripts/qlthumb.swift`
- `scripts/checkext.swift`

_Importance: 5 · Confidence: 1_
