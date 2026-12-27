---
type: discovery
title: List iCloud and gmail mailboxes via himalaya CLI
description: Ran himalaya mailbox list for default and gmail accounts
resource: agentmemory://observation/obs_my35da1g_4d2dddbb7ffd
tags: ["himalaya CLI", "email mailbox listing", "IMAP folder discovery", "discovery"]
timestamp: 2026-12-25T15:30:25.684856+00:00
source: agentmemory
session_id: local-563be04292928b717cba6eac540852f7ca0523fbb849321a7b0f2e696dcd11be
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to enumerate mailboxes for two email accounts (iCloud default and gmail). Both queries succeeded, exposing the folder hierarchies for each account, including shared custom folders like HOA and account-specific folders like gmail's [Airmail] subfolders and Developer categories.

## Facts
- Command: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail
- Both accounts returned exit code 0 with no errors
- iCloud mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, House, Texas, Recipes, CNC, Swift, Save, Amazon
- gmail mailboxes include: Inbox, Drafts, Sent Messages, Junk, Notes, Receipts, Developer, Developer/Factor, Developer/Xcode, [Airmail], [Airmail]/Done, [Airmail]/Memo, [Airmail]/Send Later, Guardio folders, HAM, Unroll.me

## Concepts
- himalaya CLI
- email mailbox listing
- IMAP folder discovery

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
