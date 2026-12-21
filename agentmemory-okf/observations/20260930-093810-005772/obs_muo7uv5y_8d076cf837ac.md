---
type: FileRead
title: Read button.tsx UI component with CVA variants
description: Desktop app shared button component defining many visual variants and sizes
resource: agentmemory://observation/obs_muo7uv5y_8d076cf837ac
tags: ["class-variance-authority", "Radix Slot", "Tailwind CSS", "button variants", "design tokens", "fileread"]
timestamp: 2026-09-30T14:44:25.794326+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

The file read returned the desktop app's shared button component, which uses class-variance-authority to define a comprehensive variant/size system. This establishes the design-token and styling conventions used across the UI, so understanding it matters for consistent button implementation.

## Facts
- File imports cva and VariantProps from 'class-variance-authority', Slot from 'radix-ui', React, Loader2 from '@/lib/icons', and cn from '@/lib/utils'.
- Base styles use inline-flex, rounded-[2.5px], text-xs leading-4, font-medium, whitespace-nowrap, shadow-none, 100ms transition, and focus-visible ring styling.
- Variants include default, destructive, outline, secondary, chip, ghost, grip, floating, link, text, and textStrong.
- Secondary is soft-fill with bg-(--ui-bg-quaternary) and hover:bg-(--chrome-action-hover); outline uses a 1.5px inset ring via shadow to avoid layout shift; chip adds a hairline inset ring on hover.
- Text variants are boxless inline actions; textStrong is bold with always-underlined styling for actionable affordances.
- Sizes include default (px-3 py-1.5 has-[>svg]:px-2.5), xs (gap-1 px-2 py-0.5 text-[0.6875rem]), and sm (px-2.5 py-1 has-[>svg]...).

## Concepts
- class-variance-authority
- Radix Slot
- Tailwind CSS
- button variants
- design tokens

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/button.tsx`

_Importance: 3 · Confidence: 1_
