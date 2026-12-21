---
type: FileRead
title: Codicon React icon component wrapper
description: Read codicon.tsx to understand the codicon-based icon component and its Tabler-compatible adapter
resource: agentmemory://observation/obs_muo7v68s_01f1db689cc5
tags: ["React component", "Codicon icons", "Tabler icons", "CSS class naming", "TypeScript", "fileread"]
timestamp: 2026-09-30T14:44:40.154416+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

The file defines a thin React wrapper for VS Code-style codicon CSS classes and provides an adapter to present them as Tabler Icon components for nav rows that expect an IconComponent. It is a small UI utility used to unify icon rendering across the desktop app.

## Facts
- CodiconProps extends React.HTMLAttributes<HTMLElement> and adds name: string, size?: number | string, and spinning?: boolean.
- Codicon renders an i element with aria-hidden="true" and classes: codicon, codicon-${name}, optional codicon-modifier-spin when spinning is true, plus the provided className, merged with cn.
- When size is non-null and non-empty, it is applied as fontSize in the style object, with any explicit style overriding it.
- codiconIcon(name) returns a Tabler Icon-compatible component that wraps Codicon at size 1em with leading-none class and sets displayName to Codicon(${name}).
- The file imports Icon type from @tabler/icons-react, React, and cn from @/lib/utils.

## Concepts
- React component
- Codicon icons
- Tabler icons
- CSS class naming
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/codicon.tsx`

_Importance: 2 · Confidence: 1_
