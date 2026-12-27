---
type: FileRead
title: SDK named exports check results
description: Read /tmp/kilo_sdk_check.txt
resource: agentmemory://observation/obs_mu9mn6sj_758d2adf1511
tags: ["ES module named exports", "re-export aliasing", "fileread"]
timestamp: 2026-09-20T09:41:49.216387+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Read a validation file confirming SDK named exports. The check verifies that useValue is re-exported as an alias for useStore from Nanostores React, and Tip is exported from the tooltip components module. Other checked exports (cn, host) appear once each in the codebase.

## Facts
- File /tmp/kilo_sdk_check.txt contains 10 lines, 322 bytes
- Named exports checked: useValue, Tip, cn, host each appear once
- Line 1911 exports useStore as useValue from '@nanostores/react'
- Line 1728 exports Tip, Tooltip, TooltipContent, TooltipProvider, TooltipTrigger from '@/components/ui/tooltip'

## Concepts
- ES module named exports
- re-export aliasing

## Files
- `/tmp/kilo_sdk_check.txt`

_Importance: 3 · Confidence: 1_
