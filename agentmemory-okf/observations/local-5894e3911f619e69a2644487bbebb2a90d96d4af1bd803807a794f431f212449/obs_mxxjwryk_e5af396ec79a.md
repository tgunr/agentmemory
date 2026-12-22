---
type: CommandRun
title: List email mailboxes using himalaya CLI
description: Ran himalaya mailbox list for gmail and default accounts
resource: agentmemory://observation/obs_mxxjwryk_e5af396ec79a
tags: ["himalaya email CLI", "mailbox listing", "email account configuration", "commandrun"]
timestamp: 2026-12-21T17:30:52.940813+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list all mailboxes for two accounts (gmail and default). Both commands succeeded, returning folder listings displayed as bordered tables. The output was truncated but reveals a large number of folders across both accounts, including standard system folders and custom organizational folders.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya mailbox list for accounts gmail and default
- Command completed successfully in 1137ms with no error
- gmail account shows 40+ mailboxes including Inbox, Drafts, Sent Messages, Junk, [Gmail]/All Mail, [Gmail]/Spam, [Gmail]/Trash, Developer, Developer/Factor, Developer/Xcode
- default account shows 40+ mailboxes including Inbox, Sent Items, Archive, Junk, Lowes, Eufy, HOA, Coupons, DIY/Tools, Returnz, Eviction, Apple Mail To Do, House, Real Estate, Texas, Recipes, CNC, Swift, Amazon, HomeDepot, Projects, Woodworking
- Task ID: cron:4146a8cc1cca:8e4e92841afc4085a15f9d0b48f884bd
- Tool call ID: call_f1166a04b5e3cb6709aa6da5

## Concepts
- himalaya email CLI
- mailbox listing
- email account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
