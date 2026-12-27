---
type: CommandRun
title: Read Aquamacs 4.0 beta email via himalaya
description: Terminal read of Gmail message 115024 about Aquamacs 4.0 beta
resource: agentmemory://observation/obs_my2rfn5r_c1f96991bd67
tags: ["himalaya email client", "Aquamacs 4.0 beta", "macOS compatibility", "mailing list email", "commandrun"]
timestamp: 2026-12-25T09:00:21.375715+00:00
source: agentmemory
session_id: local-6c2a68a1932f451df2149287d12403c5b9d60cc2ca8a288195fbc1c2e2fdde8b
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to read a Gmail message (ID 115024) from the aquamacs-devel mailing list. The email is a reply confirming Aquamacs 4.0 beta works on macOS 12 and notes the Emacs manual is missing. The command completed successfully with exit code 0 in 867 ms as part of a cron task.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail 115024 2>&1 | head -80
- Tool: terminal, exit_code 0, duration 867 ms, status ok
- Email from Jean-Christophe Helary <jean.christophe.helary@traductaire-libre.org> to aquamacs-devel@googlegroups.com
- Subject: Re: [aquamacs-devel] Aquamacs 4.0 beta is available, dated Thu, 24 Dec 2026 14:12:20 +0900
- Body reports Aquamacs 4.0 beta works on macOS 12; emacs manual not yet included
- Task is a cron job (task_id cron:4146a8cc1cca:c8475a2fd8eb48ada2e36f6856aaf6c4)

## Concepts
- himalaya email client
- Aquamacs 4.0 beta
- macOS compatibility
- mailing list email

_Importance: 3 · Confidence: 1_
