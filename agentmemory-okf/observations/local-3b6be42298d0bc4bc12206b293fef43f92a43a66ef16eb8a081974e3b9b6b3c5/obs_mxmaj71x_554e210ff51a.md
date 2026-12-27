---
type: Error
title: Terminal rejected shell-level background wrapper command
description: Attempted scheduled gateway restart and desktop restore was not executed
resource: agentmemory://observation/obs_mxmaj71x_554e210ff51a
tags: ["terminal background process policy", "Hermes gateway restart", "desktop restore", "error"]
timestamp: 2026-12-13T20:22:54.837888+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

The command tried to schedule a delayed Hermes gateway restart followed by a desktop restore, but Hermes blocked it because it used nohup and a shell background wrapper. No maintenance action ran, so the restart and restore still need to be scheduled through the supported background terminal mechanism.

## Facts
- The attempted command used nohup with a backgrounded bash -c wrapper.
- The wrapper scheduled sleep 75, then hermes gateway restart, then restore-hermes-desktop.
- Output was intended for /tmp/hermes-maintenance.log.
- The terminal tool rejected it because shell-level background wrappers are not allowed.
- The required alternative is to resend without the wrapper using background=true and notify_on_complete=true.

## Concepts
- terminal background process policy
- Hermes gateway restart
- desktop restore

## Files
- `/tmp/hermes-maintenance.log`

_Importance: 3 · Confidence: 1_
