---
type: Fact
title: # Checking MCP Router Status

source: hermes
session_id: 20260626_092425_d8ebfd

description: # Checking MCP Router Status

source: hermes
session_id: 20260626_092425_d8ebfd
resource: hermes://session/20260626_092425_d8ebfd

# Conversation

- **Session ID:** `20260626_092425_d8ebfd`
- **Source
resource: agentmemory://memory/mem_mxn2al7b_4241f2c5fe69
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:40.667Z
source: agentmemory
strength: 7
---
# Content

# Checking MCP Router Status

source: hermes
session_id: 20260626_092425_d8ebfd
resource: hermes://session/20260626_092425_d8ebfd

# Conversation

- **Session ID:** `20260626_092425_d8ebfd`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-26T14:24:27Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 10
- **CWD:** `/Volumes/davec`
- **Tokens:** 30 in / 1785 out
- **Est. cost:** $0.0260

---

### 👤 User — 2026-06-26T14:24:27Z

is the mcp router running?

### 🤖 Assistant — 2026-06-26T14:24:39Z

<details><summary>Reasoning</summary>

The user wants to know if the MCP Router app is running. I can check this with a quick terminal command.

</details>

**Tool call: terminal**

```json
{
  "command": "pgrep -f \"MCP Router\" && echo \"Running\" || echo \"Not running\""
}
```

### 🤖 Assistant — 2026-06-26T14:24:39Z

<details><summary>Reasoning</summary>

The MCP Router is running — pgrep found multiple processes matching it. I'll give a concise answer.

</details>

Yep, MCP Router is up and running — got several processes active for it.

### 👤 User — 2026-06-26T14:25:30Z

BTT keeps crashing when I launch it:
-------------------------------------
Translated Report (Full Report Below)
-------------------------------------
Process:             BetterTouchTool [8103]
Path:                /Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool
Identifier:          com.hegenberg.bettertouchtool-setapp
Version:             6.506 (2026050810)
Code Type:           ARM-64 (Native)
Role:                Foreground
Parent Process:      launchd [1]
Coalition:           com.hegenberg.bettertouchtool-setapp [32792]
User ID:             501

Date/Time:           2026-06-26 09:25:09.3168 -0500
Launch Time:         2026-06-26 09:18:15.8100 -0500
Hardware Model:      Mac16,10
OS Version:          macOS 26.3.1 (25D2128)
Release Type:        User

Crash Reporter Key:  ED11D16B-AE84-7DE2-734C-62CC24142FEB
Incident Identifier: 5D615535-F8F3-4F98-B560-F869B7D6284F

Time Awake Since Boot: 170000 seconds

System Integrity Protection: enabled

Triggered by Thread: 0, Dispatch Queue: com.apple.main-thread

Exception Type:    EXC_CRASH (SIGABRT)
Exception Codes:   0x0000000000000000, 0x0000000000000000

Termination Reason:  Namespace SIGNAL, Code 6, Abort trap: 6
Terminating Process: BetterTouchTool [8103]


Application Specific Information:
abort() called


Last Exception Backtrace:
0   CoreFoundation                	       0x181d2b8f0 __exceptionPreprocess + 164
1   libobjc.A.dylib               	       0x181802418 objc_exception_throw + 88
2   CoreFoundation                	       0x181df9564 -[NSException initWithCoder:] + 0
3   AppKit                        	       0x186a6a95c -[NSNib _initWithNibNamed:bundle:options:] + 528
4   BetterTouchTool               	       0x1049798d4 0x1047f4000 + 1595604
5   BetterTouchTool               	       0x104979f30 0x1047f4000 + 1597232
6   BetterTouchTool               	       0x10497b444 0x1047f4000 + 1602628
7   BetterTouchTool               	       0x10497d034 0x1047f4000 + 1609780
8   libdispatch.dylib             	       0x181a82b5c _dispatch_call_block_and_release + 32
9   libdispatch.dylib             	       0x181a9cad4 _dispatch_client_callout + 16
10  libdispatch.dylib             	       0x181aba0d0 _dispatch_main_queue_drain.cold.5 + 812
11  libdispatch.dylib             	       0x181a91f48 _dispatch_main_queue_drain + 180
12  libdispatch.dylib             	       0x181a91e84 _dispatch_main_queue_callback_4CF + 44
13  CoreFoundation                	       0x181d089a0 __CFRUNLOOP_IS_SERVICING_THE_MAIN_DISPATCH_QUEUE__ + 16
14  CoreFoundation                	       0x181cdd7fc __CFRunLoopRun + 1944
15  CoreFoundation                	       0x181d97f3c _CFRunLoopRunSpecificWithOptions + 532
16  HIToolbox                     	       0x18e848790 RunCurrentEventLoopInMode + 316
17  HIToolbox                     	       0x18e84bab8 ReceiveNextEventCommon + 488
18  HIToolbox                     	       0x18e9d5b64 _BlockUntilNextEventMatchingListInMode + 48
19  AppKit                        	       0x1865f
