---
type: Fact
title: # Hermes desktop 503 owner_unavailable gateway conflict

source: hermes
session_
description: # Hermes desktop 503 owner_unavailable gateway conflict

source: hermes
session_id: 20261213_083339_3e7163
resource: hermes://session/20261213_083339_3e7163

# Conversation

- **Session ID:** `2026121
resource: agentmemory://memory/mem_mxn2i0m1_d26dca429517
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Desktop"]
timestamp: 2026-12-14T09:39:45.242Z
source: agentmemory
strength: 7
---
# Content

# Hermes desktop 503 owner_unavailable gateway conflict

source: hermes
session_id: 20261213_083339_3e7163
resource: hermes://session/20261213_083339_3e7163

# Conversation

- **Session ID:** `20261213_083339_3e7163`
- **Source:** desktop
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-13T14:33:39Z
- **Ended:** 2026-12-13T20:44:18Z
- **Messages:** 43
- **CWD:** `/Users/davec/Desktop`
- **Tokens:** 162889 in / 18799 out
- **Est. cost:** $-77523.0000

---

### 👤 User — 2026-12-13T14:33:39Z

Using 'hermes desktop' i get:
✓ Desktop packaged app is up to date (content stamp matches)
  ⚠ /Applications/Hermes.app not refreshed: publisher-signed app (Team ID BG856GB4D8) would be replaced by a locally signed or unreadable build; kept the existing app. To update it, sign the rebuild with the publisher identity (CSC_LINK / APPLE_SIGNING_IDENTITY) and update again.
→ Launching packaged Hermes Desktop: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
[hermes] install stamp: 750c82d8c6ea from local
Error occurred in handler for 'hermes:api': Error: 503: {"detail":"owner_unavailable: starting: Exclusive maintenance refused: Gateway runtime already owns profile /Users/davec/.hermes. Drain and stop the gateway, then retry."}
    at httpStatusError (file:///Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-chunk-BL6FU3AW.mjs:5:1798)
    at IncomingMessage.<anonymous> (file:///Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-main-THG4FHZ6.mjs:335:998)
    at IncomingMessage.emit (node:events:526:24)
    at endReadableNT (node:internal/streams/readable:1783:12)
    at process.processTicksAndRejections (node:internal/process/task_queues:90:21) {
  statusCode: 503
}
Error occurred in handler for 'hermes:api': Error: 503: {"detail":"owner_unavailable: starting: Exclusive maintenance refused: Gateway runtime already owns profile /Users/davec/.hermes. Drain and stop the gateway, then retry."}
    at httpStatusError (file:///Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-chunk-BL6FU3AW.mjs:5:1798)
    at IncomingMessage.<anonymous> (file:///Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-main-THG4FHZ6.mjs:335:998)
    at IncomingMessage.emit (node:events:526:24)
    at endReadableNT (node:internal/streams/readable:1783:12)
    at process.processTicksAndRejections (node:internal/process/task_queues:90:21) {
  statusCode: 503
}
Error occurred in handler for 'hermes:api': Error: 503: {"detail":"owner_unavailable: starting: Exclusive maintenance refused: Gateway runtime already owns profile /Users/davec/.hermes. Drain and stop the gateway, then retry."}
    at httpStatusError (file:///Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-chunk-BL6FU3AW.mjs:5:1798)
    at IncomingMessage.<anonymous> (file:///Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-main-THG4FHZ6.mjs:335:998)
    at IncomingMessage.emit (node:events:526:24)
    at endReadableNT (node:internal/streams/readable:1783:12)
    at process.processTicksAndRejections (node:internal/process/task_queues:90:21) {
  statusCode: 503
}

Anything to be fixed here?

### 🤖 Assistant — 2026-12-13T14:34:47Z

<details><summary>Reasoning</summary>

User asks about errors. Need load hermes-agent skill? It's about Hermes Desktop launch issues; skill hermes-agent likely relevant. Load it.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-12-13T14:34:56Z

<details><summary>Reasoning</summary>

The user is asking about an error when running `hermes desktop`. The error: "owner_unavailable: starting: Exclusive maintenance refused: Gateway runtime already owns profile /Users/davec/.hermes. Drain and stop the gateway, then ret
