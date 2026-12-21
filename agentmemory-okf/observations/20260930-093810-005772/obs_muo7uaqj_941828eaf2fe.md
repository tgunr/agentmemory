---
type: Search
title: Search popover UI imports in desktop app
description: Find files importing @/components/ui/popover across desktop renderer source
resource: agentmemory://observation/obs_muo7uaqj_941828eaf2fe
tags: ["shared UI component imports", "Popover primitive", "import graph reconnaissance", "truncated search results", "search"]
timestamp: 2026-09-30T14:43:59.318897+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Located files importing the shared Popover UI component from @/components/ui/popover in the Hermes desktop app's src directory. Two concrete consumers were identified — the language switcher and the tips bubble — but the result set is truncated at 50+ matches, so the popover is a widely used primitive that may need consistent API changes if modified.

## Facts
- Search pattern: "import.*from '@/components/ui/popover'" in /Users/davec/.hermes/hermes-agent/apps/desktop/src
- Parameters: context=2, limit=8, output_mode=content; results truncated with 50 total matches (lower bound)
- components/language-switcher.tsx:13 imports { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'
- components/tips/tip-bubble.tsx:19 imports { Popover, PopoverAnchor, PopoverContent } from '@/components/ui/popover'
- The search took at least 50 matches, indicating many consumers of the popover component
- Hint provided: use offset=8 to see more results or narrow with a more specific pattern or file_glob

## Concepts
- shared UI component imports
- Popover primitive
- import graph reconnaissance
- truncated search results

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/language-switcher.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/tips/tip-bubble.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/popover`

_Importance: 3 · Confidence: 1_
