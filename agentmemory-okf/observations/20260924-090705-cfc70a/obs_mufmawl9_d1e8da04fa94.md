---
type: discovery
title: Explore Chat Composer Directory Structure
description: Searching for files and patterns related to message submission and input handling
resource: agentmemory://observation/obs_mufmawl9_d1e8da04fa94
tags: ["React hooks", "Chat composer architecture", "Command execution patterns", "Slash commands", "discovery"]
timestamp: 2026-09-24T14:18:53.177415+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

The agent performed a deep inspection of the chat composer directory to map out the file structure and identify logic related to user input and message submission. This provides a blueprint of the composer's architecture, including hooks for draft management, submission, and voice interactions.

## Facts
- Located in ~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer
- Files identified include various hooks (use-composer-submit, use-composer-draft), components (rich-editor, context-menu), and status stack management
- Search patterns targeted keywords: send, submit, onSend, onSubmit, value, textarea, input, slash commands, and shell execution

## Concepts
- React hooks
- Chat composer architecture
- Command execution patterns
- Slash commands

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/hooks/use-composer-submit.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/rich-editor.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/status-stack/session-control.tsx`

_Importance: 4 · Confidence: 1_
