---
type: FileRead
title: SidebarFooter.tsx component read
description: /Users/davec/.hermes/hermes-agent/web/src/components/SidebarFooter.tsx
resource: agentmemory://observation/obs_ms7caurn_e0d772856f5a
tags: ["React component", "TypeScript interface", "i18n internationalization", "Tailwind CSS cn utility", "fileread"]
timestamp: 2026-07-30T09:57:20.575979+00:00
source: agentmemory
session_id: 20260730_044312_76bb72
importance: 3
confidence: 1
---
# Summary

Read the SidebarFooter React component, which displays the application version and a link to Nous Research's website. The component accepts a nullable StatusResponse and uses internationalization for the organization name, styled with Tailwind classes via the cn utility.

## Facts
- Component SidebarFooter renders version and organization link in a footer bar
- Props interface SidebarFooterProps takes status: StatusResponse | null
- Displays version as 'v${status.version}' or '—' when status is null
- Links to https://nousresearch.com with text from i18n key t.app.footer.org
- Uses cn utility, @nous-research/ui Typography, and useI18n hook
- File is 41 lines, 1195 bytes, not truncated

## Concepts
- React component
- TypeScript interface
- i18n internationalization
- Tailwind CSS cn utility

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/components/SidebarFooter.tsx`

_Importance: 3 · Confidence: 1_
