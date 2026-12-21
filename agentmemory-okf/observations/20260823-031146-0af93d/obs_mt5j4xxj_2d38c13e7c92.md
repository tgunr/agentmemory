---
type: WebFetch
title: Fetched Hermes Agent desktop app documentation
description: curl request to hermes-agent.nousresearch.com docs, HTML-to-text extraction
resource: agentmemory://observation/obs_mt5j4xxj_2d38c13e7c92
tags: ["Hermes Agent desktop app", "CLI/TUI/web dashboard parity", "chat-first UI with sidebar navigation", "queued message editing", "YOLO mode per-session toggle", "context usage meter", "conversation timeline rail", "documentation extraction via HTML stripping", "webfetch"]
timestamp: 2026-08-23T08:12:51.976412+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 3
confidence: 1
---
# Summary

A terminal command fetched and stripped the Hermes Agent "Desktop App" documentation page to text. The content describes how the desktop front end reuses the CLI/gateway configuration, sessions, and skills rather than being a separate product, plus its chat UI, queue/preview controls, and status bar features. This is reference documentation for understanding the desktop interface and its parity with terminal interfaces.

## Facts
- Hermes desktop app is a native app built on the same agent core as CLI/gateway — same config, API keys, sessions, skills, and memory; not a separate product.
- Runs on macOS, Windows, and Linux; launched with `hermes desktop` once Hermes is installed.
- Chat-first window with a left sidebar; supports multiple simultaneous agent conversations, messaging provider config, artifact creation, and multi-project folder browsing.
- Chat features include streaming responses with live tool activity/tool-call summaries, drag-and-drop file attachments, a right-hand preview rail for web pages/files/tool outputs, composer history via up/down arrows, and queue editing before sending.
- Stop or Esc during a queued turn pauses and expands the queue above the composer, allowing resume, edit, or delete of individual entries.
- Conversation timeline rail shows prompt markers on long transcripts with hover/click jump navigation; appears after a handful of turns.
- Find in page uses Cmd/Ctrl+F; Enter/Shift+Enter or Cmd/Ctrl+G / Cmd/Ctrl+Shift+G step matches; Esc closes.
- Bottom status bar exposes live session state: per-session YOLO toggle (bypasses dangerous-command approval prompts, matching TUI) and a context-usage meter showing "% full" with a token breakdown popover by category.
- Desktop shares state with CLI/TUI/web dashboard, so sessions can be started in one surface and resumed in another.

## Concepts
- Hermes Agent desktop app
- CLI/TUI/web dashboard parity
- chat-first UI with sidebar navigation
- queued message editing
- YOLO mode per-session toggle
- context usage meter
- conversation timeline rail
- documentation extraction via HTML stripping

_Importance: 3 · Confidence: 1_
