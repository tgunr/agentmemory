---
type: FileRead
title: Read statusbar-visibility.test.tsx
description: First 40 of 165 lines of status bar visibility test file
resource: agentmemory://observation/obs_muo7s6ye_07fd78dd990d
tags: ["React component testing", "Zustand store testing", "statusbar-visibility", "ステータスバー可視性テスト", "fileread"]
timestamp: 2026-09-30T14:42:21.108967+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Read the first 40 lines of a React test file for status bar visibility controls. The file imports StatusbarControls and Zustand store preferences, sets up jsdom stubs, and defines helpers for rendering the status bar component. This is relevant to understanding how status bar item visibility is tested in the desktop shell.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-visibility.test.tsx
- Total lines: 165, file size: 6015 bytes, truncated at line 40
- Uses @testing-library/react, react-router, vitest for testing
- Tests StatusbarControls component and statusbar-prefs store ($statusbarHiddenIds, $statusbarVisible, toggleStatusbarVisible)
- Setup stubs jsdom DOM APIs and ResizeObserver in beforeAll
- Test helper 'bar' renders StatusbarControls inside MemoryRouter

## Concepts
- React component testing
- Zustand store testing
- statusbar-visibility
- ステータスバー可視性テスト

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-visibility.test.tsx`

_Importance: 3 · Confidence: 1_
