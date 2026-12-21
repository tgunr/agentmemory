---
type: FileRead
title: Read CHANGELOG.md for imgtagplus project
description: Viewing project changelog at /Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md
resource: agentmemory://observation/obs_muoogoi3_1c531f386cd2
tags: ["changelog", "TUI", "pytest", "CI/CD", "Textual", "fileread"]
timestamp: 2026-09-30T22:29:17.446999+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

Read the CHANGELOG.md file for the imgtagplus project, which documents recent changes including TUI navigation improvements, toast notifications, exit confirmation modal, disabled command palette, new pytest test suite, integration tests, CI workflow with Ruff and pytest, /health endpoint, dependency split, and project documentation additions.

## Facts
- TUI: arrow key (↑/↓) navigation across dashboard action buttons; first button auto-focused on load
- TUI: "Server detected" toast notification at startup when web UI server is already running, showing URL and access mode
- TUI: ExitConfirmScreen modal when quitting with server running — offers stop-and-exit, keep-running-and-exit, or cancel
- TUI: `q` binding delegates to `ImgTagPlusApp.action_quit()` so both `q` and Ctrl+C funnel through same exit-confirmation path
- TUI: command palette disabled (`ENABLE_COMMAND_PALETTE = False`) — Ctrl+P no longer opens Textual command launcher
- Pytest-based test suite for scanner, metadata, profiler, and server validation
- Integration tests for `app.run()` pipeline (happy path, continue-on-error, progress callback, overwrite, zero-images)
- CI workflow with Ruff and pytest checks; Python 3.10/3.11/3.12 matrix; CSS build step
- `/health` endpoint added for local readiness checks
- Development dependency and install split for CLIP-only vs full environments
- Project docs added: SPEC.md, CONTRIBUTING.md, docs/API.md, docs/ARCHITECTURE.md, docs/OPERATIONS.md
- File is truncated; 53 total lines, showing 1-25 of 53

## Concepts
- changelog
- TUI
- pytest
- CI/CD
- Textual

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md`

_Importance: 3 · Confidence: 1_
