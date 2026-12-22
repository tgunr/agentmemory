---
type: Search
title: Searched Apple Mail for eufyMake/ankermake emails
description: grep through ~/Library/Mail/V10 .emlx files for order-related messages
resource: agentmemory://observation/obs_mtk9pcbt_7d89d4a96dec
tags: ["Apple Mail .emlx search", "grep email archive", "eufyMake ankermake customer correspondence", "search"]
timestamp: 2026-09-02T15:45:20.290822+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

A terminal command searched Apple Mail's V10 store for eufyMake/ankermake-related emails using grep across .emlx files. The search returned messages from multiple mailboxes spanning 2023-2026, including support tickets, app feedback threads, and an order shipping notification, though some file access errors occurred for deleted/missing messages.

## Facts
- Searched directory ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
- Search patterns: ankermake, eufyMake, eufy.com, eufylife (case-insensitive)
- Excluded Junk folder and .partial files
- Found emails in Drafts.mbox, Archive.mbox, Eufy.mbox, and INBOX.mbox
- Email dates range from May 2023 to August 2026
- Ticket references include ANKER-TNC8802349786, ANKER-TNA4157554305, ANKER-TNJ1980671855, ANKER-TNZ4053397261, ANKER-TNL9015904793
- Order R01060172419S shipping notification found in INBOX.mbox dated 27 Jun 2026
- Some subjects are encoded (UTF-8 base64/quoted-printable)
- grep reported missing file errors for ./Deleted and several .emlx paths

## Concepts
- Apple Mail .emlx search
- grep email archive
- eufyMake ankermake customer correspondence

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F`

_Importance: 4 · Confidence: 1_
