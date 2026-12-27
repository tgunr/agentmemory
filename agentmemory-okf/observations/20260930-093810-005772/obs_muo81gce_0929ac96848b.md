---
type: Search
title: Found data-placeholder usage across 5 files
description: Searched pattern data-placeholder in desktop src directory
resource: agentmemory://observation/obs_muo81gce_0929ac96848b
tags: ["data-placeholder", "CSS attr() function", "React component props", "search"]
timestamp: 2026-09-30T14:49:33.179627+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

A file search for the data-placeholder pattern returned 5 matches across 5 files in the desktop application source. The attribute is used both as a CSS pseudo-class selector in Tailwind classes and as a React prop passed to components, with styles.css reading it via the attr() function for generated content.

## Facts
- select.tsx line 30 uses data-placeholder:text-muted-foreground in a Tailwind className string
- user-edit-composer.tsx line 883 passes data-placeholder={copy.editMessage}
- styles.css line 1016 uses content: attr(data-placeholder); in CSS
- app/chat/composer/index.tsx line 1186 passes data-placeholder={placeholder}
- app/shell/session-context-rail.tsx line 398 sets data-placeholder={field.placeholder || undefined}

## Concepts
- data-placeholder
- CSS attr() function
- React component props

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/select.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/assistant-ui/thread/user-edit-composer.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/styles.css`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/index.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 4 · Confidence: 1_
