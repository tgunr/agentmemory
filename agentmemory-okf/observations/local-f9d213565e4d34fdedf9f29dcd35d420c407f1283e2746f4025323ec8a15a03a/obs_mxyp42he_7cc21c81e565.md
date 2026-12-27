---
type: FileRead
title: Read browser_vault_preview.py vault page module
description: Hermes Desktop in-app browser vault operations
resource: agentmemory://observation/obs_mxyp42he_7cc21c81e565
tags: ["in-app browser vault operations", "Hermes Desktop", "preview callback IPC", "ContextVar page binding", "BrowserPageBackend seam", "fileread"]
timestamp: 2026-12-22T12:44:17.426919+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

Read the browser vault preview module that implements the in-app browser page backend for Hermes Desktop vault operations. The module manages a pinned preview page via ContextVar and communicates with the renderer through a PreviewCallback IPC mechanism. It serves two callers and integrates with the core vault's BrowserPageBackend seam without fallback to other browsers on failure.

## Facts
- File read: /home/davec/.hermes/hermes-agent/tools/browser_vault_preview.py
- Module defines _PreviewPage class bound to one pinned preview tab per vault operation
- Uses PreviewCallback callable to send vault operations (evaluate) via IPC to renderer
- Page state held in ContextVar _page named "vault_preview_page"
- Two callers: agent browser_vault tool (target='preview') and user key button vault.preview.fill
- Plugs into vault BrowserPageBackend seam; preview failures never fall back to another browser
- _unavailable() returns standardized preview_unavailable error dict

## Concepts
- in-app browser vault operations
- Hermes Desktop
- preview callback IPC
- ContextVar page binding
- BrowserPageBackend seam

## Files
- `/home/davec/.hermes/hermes-agent/tools/browser_vault_preview.py`

_Importance: 3 · Confidence: 1_
