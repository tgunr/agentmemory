---
type: FileRead
title: Read desktop-controller.tsx source file
description: Hermes desktop app main controller component
resource: agentmemory://observation/obs_mrxfl67n_809b1d86c06e
tags: ["React Router routing", "nanostores state management", "React Query", "desktop controller component", "fileread"]
timestamp: 2026-07-23T11:31:39.054879+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 4
confidence: 1
---
# Summary

Read the desktop-controller.tsx file which serves as the main controller component for the Hermes desktop application. It sets up routing, overlays, chat UI, and integrates numerous nanostores for session, layout, pet, profile, and project state management.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx
- Imports React Router DOM (Routes, Route, Navigate, useLocation, useNavigate, useParams) for routing
- Uses @tanstack/react-query QueryClient and @nanostores/react useStore
- Imports overlays: BootFailureOverlay, DesktopInstallOverlay, GatewayConnectingOverlay, DesktopOnboardingOverlay
- Imports chat components: ChatView, ChatSidebar, ChatPreviewRail, CommandPalette, composer focus hooks
- Imports stores: layout, panes, pet, session, preview, profile, projects, review, todos, updates, windows
- Imports hermes module functions: getSessionMessages, triggerCronJob
- File content was truncated after line 91 in the tool output

## Concepts
- React Router routing
- nanostores state management
- React Query
- desktop controller component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 4 · Confidence: 1_
