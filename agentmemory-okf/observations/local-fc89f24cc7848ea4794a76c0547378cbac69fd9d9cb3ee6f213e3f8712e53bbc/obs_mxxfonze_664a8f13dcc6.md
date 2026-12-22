---
type: CommandRun
title: Extracted domains from email message 369740
description: Terminal command using himalaya and python regex to list domains in an email body
resource: agentmemory://observation/obs_mxxfonze_664a8f13dcc6
tags: ["himalaya CLI email reading", "email header/body domain extraction", "quoted-printable decoding", "DMARC/SPF domain analysis", "phishing/tracker link inspection", "commandrun"]
timestamp: 2026-12-21T15:32:36.074089+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 3
confidence: 1
---
# Summary

An email message (ID 369740) was read via the himalaya CLI and its body was processed to extract all referenced domains, likely for sender/link reputation or authentication inspection. The result reveals a mix of iCloud mail infrastructure, Secureserver/dmarc services, and a few third-party tracker/feed domains.

## Facts
- Command used himalaya message read --account default 369740 --raw, piped through python3 to strip HTML tags, decode quoted-printable, and extract domains matching com/net/org/io/dev/us
- Output domain list: arc.icloud.com, bimi.icloud.com, cloud2.em.secureserver.net, datafeeds.phishlabs.com, dkim-verifier.icloud.com, dmarc.em.secureserver.net, dmarc.icloud.com, dmarc.inboxmonster.com, email.cloud2.secureclick.net, imagesak.secureserver.net, img1.wsimg.com, img6.wsimg.com, m106.cloud2.em.secureserver.net, mac.com, spf.icloud.com, vmc.digicert.com
- Excluded domains godaddy.com, godaddy.net, w3.org, schema.org, example.com from results
- Command completed with exit code 0 in ~1302ms; no errors

## Concepts
- himalaya CLI email reading
- email header/body domain extraction
- quoted-printable decoding
- DMARC/SPF domain analysis
- phishing/tracker link inspection

## Files
- `/tmp`

_Importance: 3 · Confidence: 1_
