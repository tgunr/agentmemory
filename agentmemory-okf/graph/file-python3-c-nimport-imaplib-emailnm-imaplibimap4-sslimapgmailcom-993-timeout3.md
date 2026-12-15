---
type: GraphFile
title: python3 -c \\nimport imaplib, email\\nm = imaplib.IMAP4_SSL("imap.gmail.com", 993, timeout=30)\\nm.login("davec@carltontc.com", "ogzvkjjlculzmlcv")\\nm.select("INBOX", readonly=True)\\nst, msgs = m.search(None, '(FROM "plexapp.com")')\\nids = msgs[0].split()\\nfor i in ids[-2:]:
 ...
description: AgentMemory graph node (file)
tags: ["file"]
timestamp: 2026-11-24T00:42:46.716Z
source: agentmemory
graph_id: gn_mwtz0chp_fecf09f25670
---
# Node

- **Type:** file
