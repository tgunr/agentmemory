---
type: CommandRun
title: Read email via himalaya CLI
description: Terminal command to read message 370196 from default account
resource: agentmemory://observation/obs_my2gpomw_0828b7b399a0
tags: ["himalaya email CLI", "terminal command execution", "command line email reading", "commandrun"]
timestamp: 2026-12-25T04:00:14.072280+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 3
confidence: 1
---
# Summary

A terminal command read email message 370196 using the himalaya CLI email client on the default account. The message from Ruben at foreverspin.com announced a Boxing Day limited-production collector's top gifted to the community, limited to one per customer. The command completed successfully in 1404ms with no errors.

## Facts
- Executed command: /opt/homebrew/bin/himalaya message read --account default 370196 2&>1 | head -80
- Tool: terminal, duration: 1404ms, exit_code: 0, status: ok
- Email from Ruben <info@foreverspin.com> to davec@mac.com, Subject: RE: Tomorrow
- Email date: Thu, 24 Dec 2026 22:08:56 +0000
- Message announces Boxing Day limited-production gift top, one per customer limit
- task_id: cron:4146a8cc1cca:3f0603fd1bcf4a16a70b473de1f35e35

## Concepts
- himalaya email CLI
- terminal command execution
- command line email reading

_Importance: 3 · Confidence: 1_
