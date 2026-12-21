---
type: CommandRun
title: Fetched FreePBX extensions page via curl
description: Requested /admin/config.php?display=extensions from 192.168.88.230 with Host voip.polymicro.net
resource: agentmemory://observation/obs_mvztnfs5_591eade733ee
tags: ["FreePBX", "Asterisk", "curl HTTP request", "JavaScript-disabled warning", "admin config extensions", "HTML grep", "commandrun"]
timestamp: 2026-11-02T22:19:41.087300+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 3
confidence: 1
---
# Summary

A curl request to the FreePBX admin extensions endpoint succeeded with HTTP 200, but the raw HTML did not contain the expected Add Extension string. The page is JavaScript-dependent and shows a browser JavaScript-disabled warning, so the extension list may not be present in the initial response. This means extension discovery likely needs a JavaScript-enabled session or a different parsing approach.

## Facts
- curl returned HTTP 200 for http://192.168.88.230/admin/config.php?display=extensions with Host header voip.polymicro.net.
- The response was saved to /tmp/voipboot/ext.html.
- grep -c "Add Extension" ext.html returned 0 matches.
- The page begins with a FreePB Administration warning that JavaScript is disabled and the interface requires JavaScript to run properly.
- Extracted text starts with FreePB Administration navigation and the JavaScript warning, with no Add Extension marker found.
- The command exited with code 0 and no error.

## Concepts
- FreePBX
- Asterisk
- curl HTTP request
- JavaScript-disabled warning
- admin config extensions
- HTML grep

## Files
- `/tmp/voipboot/ext.html`

_Importance: 3 · Confidence: 1_
