---
type: Error
title: cat -A flag unsupported on macOS BSD cat
description: Attempted to inspect test file lines with incompatible cat option
resource: agentmemory://observation/obs_mwgxuh5f_4a9d82f6a45f
tags: ["BSD vs GNU coreutils compatibility", "macOS terminal command flags", "cat command options", "error"]
timestamp: 2026-11-14T21:49:12.912846+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 2
confidence: 1
---
# Summary

The agent attempted to view specific lines of a React test file and pipe them through cat -A to reveal special characters, but macOS's BSD implementation of cat does not support the -A flag (a GNU coreutils extension). The command failed with an illegal option error, preventing inspection of the file contents.

## Facts
- Command targeted lines 205-211 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx
- Used cat -A to display special characters, which is a GNU coreutils option
- macOS BSD cat does not support -A; supported flags are -belnstuv
- Error output: "cat: illegal option -- A" with usage: cat [-belnstuv] [file ...]
- Command exit code was 0 despite the error message

## Concepts
- BSD vs GNU coreutils compatibility
- macOS terminal command flags
- cat command options

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`

_Importance: 2 · Confidence: 1_
