---
type: CommandRun
title: Read GitHub permission request email via himalaya CLI
description: Terminal command read Gmail message 114883 about Devin.ai Integration permissions
resource: agentmemory://observation/obs_mxykc89i_5772dcaa8d42
tags: ["himalaya CLI", "email client", "GitHub App permissions", "terminal command", "commandrun"]
timestamp: 2026-12-22T10:30:40.086351+00:00
source: agentmemory
session_id: local-b7aa973d1ad280a653e188f12a0715ebc1b9f2d7e063215b2ec507c6a3c381b7
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to read message 114883 from a Gmail account. The email notified Dave Carlton that the Devin.ai Integration GitHub App is requesting updated permissions, providing a URL to review and accept or ignore them. The command completed successfully with exit code 0 in 1207 ms.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya message read 114883 --account gmail 2&>1 | sed -e 's/<[^>]*>//g' | tr -s '\n' | head -40
- Exit code: 0, duration: 1207 ms, status: ok
- Email from GitHub to Dave Carlton, subject: [GitHub] Devin.ai Integration is requesting updated permissions
- Message date: Mon, 21 Dec 2026 22:29:44 -0800
- Devin.ai Integration (GitHub App installation 88568299) requests updated permissions; review link: https://github.com/settings/installations/88568299/permissions/update

## Concepts
- himalaya CLI
- email client
- GitHub App permissions
- terminal command

_Importance: 3 · Confidence: 1_
