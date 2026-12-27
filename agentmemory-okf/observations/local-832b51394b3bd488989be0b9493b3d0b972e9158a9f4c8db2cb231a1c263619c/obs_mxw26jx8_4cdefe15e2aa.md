---
type: file_write
title: Created versioned prompt loader prompts.py
description: New Python module in opportunity_scanner loads and renders versioned prompt templates.
resource: agentmemory://observation/obs_mxw26jx8_4cdefe15e2aa
tags: ["Python", "prompt templating", "str.format", "dataclass", "versioned prompts", "file I/O", "error handling", "file_write"]
timestamp: 2026-12-20T16:26:49.820192+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

The agent created a dedicated loader for versioned prompt templates in the opportunity_scanner project. It separates prompt text from code and enforces the required classify_system.txt and classify_user.txt files, making prompt updates and versioning cleaner.

## Facts
- Wrote /home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/prompts.py (2709 bytes) and lint status was ok.
- Prompt text is stored in prompts/<version>/ as plain files, never inline in code; v1 is the default/current version and bumping the directory name creates an independent prompt set.
- The module defines PROMPTS_ROOT as the prompts directory next to the module, DEFAULT_VERSION = "v1", and _REQUIRED = ("classify_system.txt", "classify_user.txt").
- PromptSet is a frozen dataclass with version, classify_system, and classify_user; render_user formats classify_user with keyword-only source, title, url, created, and text, raising PromptError on KeyError.
- available_versions returns sorted directory names containing classify_system.txt, and load_prompts validates the version directory and required files before reading UTF-8 template files; missing or incomplete versions raise PromptError.

## Concepts
- Python
- prompt templating
- str.format
- dataclass
- versioned prompts
- file I/O
- error handling

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/prompts.py`

_Importance: 5 · Confidence: 1_
