---
type: Search
title: Homebox NFC and asset label research
description: Web search on HomeBox inventory NFC tags and printable asset labels
resource: agentmemory://observation/obs_muq30njj_540c03d39b95
tags: ["Homebox inventory", "NFC tags", "QR code generation", "asset ID labels", "barcode-to-NFC workflow", "self-hosted inventory", "search"]
timestamp: 2026-10-01T22:04:30.118911+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 5
confidence: 1
---
# Summary

The search gathered practical information for improving HomeBox inventory labeling: NFC tag writing is manual and cumbersome, while QR codes and asset ID-based printable labels are built in. This matters because the user is evaluating NFC and QR labeling workflows and possible HomeBox feature improvements.

## Facts
- Homebox GitHub issue #441 proposes NFC support improvements: add a button to copy the item URL next to the QR code button and create a standalone tool for generating tags from barcodes.
- Current NFC workflow is described as cumbersome: on desktop the user copies the item URL to the clipboard and then writes the tag, and on Android via the PWA the process is essentially the same.
- When not scanning barcodes, finding an item in a large inventory may require entering the item ID prefixed with a hashtag.
- The proposed standalone tool would take one item ID in a text field without the hashtag requirement, map it to the correct inventory item, dynamically display the item title and URL, and provide a copy-to-clipboard button; a future write-to-NFC button could copy the URL and open the default NFC tag-writing app or write the tag directly.
- Homebox tips state that auto-set asset IDs are default behavior and can be used for tracking assets with printable tags or labels; they can be disabled via a command line flag or ENV variable.
- Homebox has a built-in one-off QR code generator accessible via the QR code icon in the top right of the item details page and on the Labels and Locations pages.
- Version 0.8.0 added custom label generation; the Tools page includes a label-generator page for generating labels based on Asset ID, described as early development with feedback requested.

## Concepts
- Homebox inventory
- NFC tags
- QR code generation
- asset ID labels
- barcode-to-NFC workflow
- self-hosted inventory

_Importance: 5 · Confidence: 1_
