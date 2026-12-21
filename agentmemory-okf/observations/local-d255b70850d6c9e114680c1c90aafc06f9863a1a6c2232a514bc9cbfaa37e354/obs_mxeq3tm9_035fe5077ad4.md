---
type: Search
title: voip.ms SMS forwarding and DID configuration search results
description: Web search for enabling SMS forwarding on voip.ms DID numbers via portal
resource: agentmemory://observation/obs_mxeq3tm9_035fe5077ad4
tags: ["voip.ms SMS/MMS", "DID number configuration", "SMS forwarding", "voip.ms wiki", "search"]
timestamp: 2026-12-08T13:16:42.033676+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

A web search was performed to find documentation on enabling SMS forwarding for voip.ms DID numbers. The results returned the voip.ms community forum and official SMS-MMS wiki article, which detail that SMS/MMS must be activated in the DID settings portal, is limited to US/Canadian numbers with the SMS/MMS icon, and has specific API rate limits and forwarding options.

## Facts
- Search query: "voip.ms SMS forwarding enable DID portal \"SMS Forwarding\" wiki"
- Result 1: community.voip.ms/t/call-and-sms-forwarding-to-voip-ms/382 titled "Call and SMS forwarding to voip.ms"
- Result 2: wiki.voip.ms/article/SMS-MMS, published version approved 30 July 2026
- SMS/MMS service only available for US and Canadian DID and Toll-Free Numbers marked with SMS/MMS icon
- API sending limit is 100 SMS/MMS per day; portal sending is unlimited
- MMS receiving only possible through message center or SMS/MMS Forward option; SIP SMS uses SIP MESSAGE method (RFC 3428)
- Configuration path: DID Numbers >> Manage DID >> Edit Selection >> SMS/MMS configuration section; enable by checking "Message Service (SMS/MMS)" box

## Concepts
- voip.ms SMS/MMS
- DID number configuration
- SMS forwarding
- voip.ms wiki

## Files
- `https://wiki.voip.ms/article/SMS-MMS`
- `https://community.voip.ms/t/call-and-sms-forwarding-to-voip-ms/382`

_Importance: 4 · Confidence: 1_
