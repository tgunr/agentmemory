---
type: CommandRun
title: Email envelope extraction from h_a and h_g JSON files
description: jq TSV extraction of email metadata from /tmp email archives
resource: agentmemory://observation/obs_mxws1nlp_6cab221d6e07
tags: ["jq", "email envelope parsing", "JSON mailbox", "cron", "TSV extraction", "commandrun"]
timestamp: 2026-12-21T04:30:51.325384+00:00
source: agentmemory
session_id: local-19aeea2a780e5b9b4d4950e858a2c9d0e14bec6b44ec4cc1ce3e3312747d8de1
importance: 3
confidence: 1
---
# Summary

A terminal command extracted email envelope metadata from two JSON mailbox files using jq, producing TSV output of message IDs, flags, dates, senders, and truncated subjects. The results show a mix of commercial newsletters, shipping notifications, and system cron alerts, relevant to understanding the email corpus being processed by this cron task.

## Facts
- Terminal command ran in /tmp against h_a.json and h_g.json using jq
- jq extracted id, iana flags, date, sender email, and subject truncated to 75 chars as TSV
- Output filtered out emails matching "Re: Hermes Agent" via grep -vi
- Task ID: cron:4146a8cc1cca:218a9ed98260403092a46d69fd7c271e; duration 122ms; status ok
- Emails shown are marked "seen" from senders including Shopify, Craigslist, VA.gov, GoDaddy, FedEx, USAA, IMDb
- Cron alert emails from davec@carltontc.com regarding syncoid-runner on pve (dpool, rpool/ROO)

## Concepts
- jq
- email envelope parsing
- JSON mailbox
- cron
- TSV extraction

## Files
- `/tmp/h_a.json`
- `/tmp/h_g.json`

_Importance: 3 · Confidence: 1_
