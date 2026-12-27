---
type: CommandRun
title: Extracted all anchor links from ClawHub skill page
description: browser_exec JavaScript querySelectorAll('a') on clawhub.ai
resource: agentmemory://observation/obs_mxvqk3a4_94cf847ce39c
tags: ["web scraping", "DOM anchor extraction", "OpenClaw", "ClawHub", "skill installation deep-link", "commandrun"]
timestamp: 2026-12-20T11:01:26.043672+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 3
confidence: 1
---
# Summary

A browser_exec command ran JavaScript to enumerate all <a> tags on a ClawHub page, revealing skill installation deep-links, security audit references, and OpenClaw ecosystem project URLs. This matters because it maps the skill discovery and installation surface for the macos-disk-cleaner skill by @wusuiling-if.

## Facts
- JavaScript extracted 70+ anchor elements with text and href from the page
- Found skill install link: openclaw://skills/install?name=%40wusuiling-if%2Fmacos-disk-cleaner for @wusuiling-if/macos-disk-cleaner
- Found security audit review link: https://clawhub.ai/wusuiling-if/skills/macos-disk-cleaner/security-audit
- Page includes navigation to Skills, Plugins, Templates, Docs, and OpenClaw ecosystem links
- Multiple OpenClaw GitHub repositories referenced: agent-skills, discrawl, gitcrawl, clawpatch, clawbench, acpx, mcporter, Tachikoma, etc.

## Concepts
- web scraping
- DOM anchor extraction
- OpenClaw
- ClawHub
- skill installation deep-link

## Files
- `browser_exec`

_Importance: 3 · Confidence: 1_
