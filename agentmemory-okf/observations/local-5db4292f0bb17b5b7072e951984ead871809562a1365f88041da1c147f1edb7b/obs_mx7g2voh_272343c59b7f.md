---
type: CommandRun
title: Email triage analysis: deadline subjects and top senders
description: Cron task 4146a8cc1cca scanned /tmp/hermes-verify-triage-candidates.json to classify mail
resource: agentmemory://observation/obs_mx7g2voh_272343c59b7f
tags: ["email triage", "sender frequency analysis", "spam/noise filtering", "JSON parsing with Python", "cron job", "commandrun"]
timestamp: 2026-12-03T11:01:38.657913+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

A cron-triggered email triage step inspected candidate messages to spot deadline-related mail and rank senders before classification. Two open-enrollment deadline notices from hostmaster@public1.nc.jx.cn stood out, while 1170 blank-sender messages indicate bulk or missing-header data that needs filtering during triage.

## Facts
- Script loaded /tmp/hermes-verify-triage-candidates.json and printed items with 'deadline' in subject plus top 40 non-noise senders.
- Two deadline emails found, both from hostmaster@public1.nc.jx.cn with subject "David, Open Enrollment deadline is approaching": 2026-12-02T17:41:38+00:00 and 2026-12-01T17:53:17+00:00, mailbox 3.
- Largest sender bucket was 1170 entries with an empty/blank sender address.
- Next top senders: neesee@mac.com (112), kcolby@indy.rr.com (60), list-unsubscribe-unsubscribe@sd-30838.dedibox.fr (15), realestatebyirma@gmail.com (14), maropost abuse addresses (12 each), contact@blacktailstudio.com (12), kevin@opendarwin.org (11), parts@utvpartsandaccessories.com (11), vetidcard@va.gov (10), dirt61dog@yahoo.com (10).
- Noise regex applied: noreply|no-reply|donotreply|mailer-daemon|notification|newsletter|unsubscribe|alerts?@|support@|info@|billing@|receipts?@|orders?@ (case-insensitive).
- Other notable senders: help@paddle.com (9), TDV-785.156438.20.U and TDV-767.156438.20.U @news.webfluencr.com (6 each), 578e7ad32715347da82ad9b4d99421bb@sale.craigslist.org (6), cam@blacktailstudio.com (5), zip-67j8-rzd8fszp-1s45uw@customer.ziprealty.com (4), Apple ID private relay address (4), hostmaster@public1.nc.jx.cn (3), tregg-brown@charter.net (3), sales@micromac.com (3).

## Concepts
- email triage
- sender frequency analysis
- spam/noise filtering
- JSON parsing with Python
- cron job

## Files
- `/tmp/hermes-verify-triage-candidates.json`

_Importance: 4 · Confidence: 1_
