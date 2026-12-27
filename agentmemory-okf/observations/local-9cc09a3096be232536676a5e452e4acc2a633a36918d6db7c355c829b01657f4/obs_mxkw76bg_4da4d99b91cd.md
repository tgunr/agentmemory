---
type: CommandRun
title: Read Carlton Crafted index.php host-gated HTML
description: Command read /Volumes/alpha/sites/cc/index.php from /tmp/atomm
resource: agentmemory://observation/obs_mxkw76bg_4da4d99b91cd
tags: ["PHP", "host header validation", "static HTML/CSS", "responsive web design", "Carlton Crafted", "commandrun"]
timestamp: 2026-12-12T20:53:53.212835+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

The agent inspected the site root index.php to understand how the Carlton Crafted page is served. The file conditionally emits a full HTML/CSS landing page only when the request host matches Carlton Crafted domains, but the captured file output was truncated.

## Facts
- Terminal command executed: cd /tmp/atomm && cat /Volumes/alpha/sites/cc/index.php
- Tool completed with status ok and no error; output was truncated after part of the embedded CSS
- index.php is PHP that reads HTTP_HOST, lowercases it, strips a trailing port with preg_replace, and checks for carltoncrafted.com or www.carltoncrafted.com
- If the host matches, it outputs a static HTML page titled Carlton Crafted | We make things with a meta description about wall art and signs
- The page includes CSS custom properties for ink, muted, paper, accent, line, and dark colors; responsive hero and product grids; and a mobile breakpoint at max-width 700px

## Concepts
- PHP
- host header validation
- static HTML/CSS
- responsive web design
- Carlton Crafted

## Files
- `/Volumes/alpha/sites/cc/index.php`

_Importance: 5 · Confidence: 1_
