---
type: WebFetch
title: Scraped Texas SOS name filings & formation FAQs
description: Python urllib scrape of two sos.state.tx.us FAQ pages, filtering around "ssumed"
resource: agentmemory://observation/obs_mwp0kdun_73bbe3822718
tags: ["assumed name certificate", "name availability / distinguishability", "Certificate of Amendment Form 424", "Form 503", "Texas Business Organizations Code 5.053", "SOSPortal online filing", "web scraping with urllib", "HTML text extraction", "webfetch"]
timestamp: 2026-11-20T13:27:30.321168+00:00
source: agentmemory
session_id: local-c927ce85e6173b0781f75eb5f7fd815b1ba2f862766f1e085582602b70aa817a
importance: 3
confidence: 1
---
# Summary

An ad-hoc Python scraper pulled the Texas Secretary of State FAQ pages for name filings (and formation, truncated) to gather rules on assumed name certificates and entity name availability. It confirms statutory citations (BOC 5.053, TAC Title 1 Part 4 Ch. 79 Subch. C), filing forms Form 424 and Form 503, and that name-change amendments can be filed online via SOSPortal. The answers to most assumed-name questions appear to be collapsed/absent in the extracted text, so those specifics were not captured.

## Facts
- Fetched https://www.sos.state.tx.us/corp/namefilingsfaqs.shtml (extracted text length 19931) and https://www.sos.state.tx.us/corp/formationfaqs.shtml (output truncated before its content)
- Script uses urllib with Mozilla User-Agent, timeout 30, strips script/style/nav/header/footer tags, unescapes HTML, prints +/- context windows around matches for 'ssumed' with dedupe by character offset//700
- Per BOC section 5.053, entity names must be distinguishable in SOS records from existing filing entities, foreign entities registered in Texas, existing fictitious names, registered series of Texas LLCs, and existing name reservations/registrations
- Distinguishability rules are in Texas Administrative Code, Title 1, Part 4, Chapter 79, Subchapter C
- Name change requires Certificate of Amendment (Form 424, Word/PDF) after amending formation document; alternatively keep legal name and file assumed name certificate (Form 503)
- Domestic entities can file name change amendments online via SOSPortal 24/7
- Assumed name FAQ topics listed (questions only, answers likely collapsed/JS): rejection for similar name, notarization/original signature, amending, filing frequency, cessation, fees, name restrictions, when/how to use, where to file, remedies for conflicting similar names, penalties for unfiled assumed names, LLLP partnerships, protected/registered series

## Concepts
- assumed name certificate
- name availability / distinguishability
- Certificate of Amendment Form 424
- Form 503
- Texas Business Organizations Code 5.053
- SOSPortal online filing
- web scraping with urllib
- HTML text extraction

## Files
- `https://www.sos.state.tx.us/corp/namefilingsfaqs.shtml`
- `https://www.sos.state.tx.us/corp/formationfaqs.shtml`

_Importance: 3 · Confidence: 1_
