---
type: FileRead
title: Read desktop statusbar items hook
description: Partial read of use-statusbar-items.tsx in the Hermes desktop app
resource: agentmemory://observation/obs_mu9i128i_3e1eb70acffa
tags: ["React hooks", "NanoStores", "TypeScript", "desktop app statusbar", "session and profile stores", "fileread"]
timestamp: 2026-09-20T07:32:38.413848+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

A read_file observation exposed the imports and start of the statusbar item options contract for the desktop app. It shows how the statusbar aggregates connection, profile, context, gateway, update, session, subagent, and system-state data, but the actual hook body was truncated.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- The file is a React/TypeScript hook that imports @nanostores/react, React hooks such as useMemo, react-router useNavigate, and many UI, store, and helper modules for connection, profile, command center, context usage, gateway, system resources, sessions, subagents, updates, onboarding, free-tier, file actions, and display path utilities.
- It defines EMPTY_USAGE as UsageStats with calls, input, output, and total all set to 0.
- It declares interface StatusbarItemsOptions with agentsOpen, chatOpen, commandCenterOpen, and freshDraftReady booleans; gatewayState string; inferenceStatus RuntimeReadinessResult or null; statusSnapshot StatusResponse or null; readonly StatusbarItem arrays for extraLeftItems and extraRightItems; callbacks openAgents, openCommandCenterSection, and toggleCommandCenter; and a generic requestGateway function taking a method name and optional params and returning a promise.
- The captured output is truncated after the StatusbarItemsOptions declaration, so the hook implementation and remaining definitions are not included.

## Concepts
- React hooks
- NanoStores
- TypeScript
- desktop app statusbar
- session and profile stores

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_
