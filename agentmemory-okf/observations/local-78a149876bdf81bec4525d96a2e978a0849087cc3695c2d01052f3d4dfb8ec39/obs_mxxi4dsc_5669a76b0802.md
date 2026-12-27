---
type: CommandRun
title: Inspected TIMESTAMP variable usage in freefall bundle.sh
description: Terminal grep and sed on app/scripts/bundle.sh in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxi4dsc_5669a76b0802
tags: ["macOS code signing", "TIMESTAMP", "bundle.sh", "ad-hoc signature", "notarization", "commandrun"]
timestamp: 2026-12-21T16:40:48.588670+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A terminal command searched for TIMESTAMP references and printed lines 20-44 of app/scripts/bundle.sh in the freefall project. The output shows the script controls macOS code signing with a --timestamp flag that defaults to secure timestamping but is set to --timestamp=none for local builds to avoid network requirements. The variable is consumed by sign commands at lines 124 and 138.

## Facts
- Command: grep -n "TIMESTAMP" app/scripts/bundle.sh; sed -n '20,44p' app/scripts/bundle.sh
- Exit code 0, no error, duration 115 ms
- Line 33: TIMESTAMP="--timestamp" (secure timestamp for release builds)
- Line 75: TIMESTAMP="--timestamp=none" # a local build needs no secure timestamp (and no network)
- Line 124: sign --force --options runtime "$TIMESTAMP" --entitlements "$ents" --sign "$SIGN_ID" "$app"
- Line 138: sign --force --options runtime "$TIMESTAMP" --sign "$SIGN_ID" "$OUT/freefall-client"
- Lines 20-44 define CONFIG, SIGN_ID, OUT variables and keychains()/set_keychains() functions
- Notarization is a separate manual step via xcrun notarytool; script never uploads anything

## Concepts
- macOS code signing
- TIMESTAMP
- bundle.sh
- ad-hoc signature
- notarization

## Files
- `app/scripts/bundle.sh`

_Importance: 5 · Confidence: 1_
