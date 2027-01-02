---
type: Fact
title: Plex Library Sharing Setup — Abacus ChatLLM session, 2026-06-07
source: abacus |
description: Plex Library Sharing Setup — Abacus ChatLLM session, 2026-06-07
source: abacus | session: abacus:f40c19e37 | date: 2026-06-07 | messages: 30
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project
resource: agentmemory://memory/mem_myd5kui6_02755ee3bb3a
tags: ["abacus", "conversation", "chatllm", "abacus-session:f40c19e37", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:33:56.041Z
source: agentmemory
strength: 7
---
# Content

Plex Library Sharing Setup — Abacus ChatLLM session, 2026-06-07
source: abacus | session: abacus:f40c19e37 | date: 2026-06-07 | messages: 30
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_5_INSTANT, OPENAI_GPT5_4_THINKING, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/f40c19e37.json | transcript: /home/davec/data/abacus-export/normalized/markdown/f40c19e37.md
record-sha256: fd037b63 514dde45 d7b96655 074dda8d 52545a90 e861b9e6 adeda8c6 f59fbac7 | content-sha256: 36c529d7 8900dd38 6dbb972e 4adbb7c1 534b4888 8ad75bd1 35664789 51b5dd8b
USER [2026-06-07 17:00:27]: I have a Plex Media server running on my Debian server and I'm trying to give my cousin access we can see the account but he never gets to see my library, only the Plex services. I need step-by-step instructions for how to sign someone up so that they can see my library

ASSISTANT [2026-06-07 17:00:35]: If your cousin can log into Plex but only sees Plex's free content (Movies & Shows, Live TV, Discover, etc.) and not your library, the issue is usually one of three things:

1. The invitation was not accepted correctly.
2. The library was not shared with the user.
3. The user is signed into a different Plex account than the one you invited.

### Step 1: Verify Your Cousin's Plex Account

Ask your cousin to:

1. Go to [Plex](https://app.plex.tv).
2. Click their profile icon in the upper-right.
3. Confirm the email address shown there.

Make sure this is the exact email address you shared your library with.

### Step 2: Share Your Library Correctly

On your Plex server account:

1. Open [Plex Web App](https://app.plex.tv).
2. Click the wrench/settings icon.
3. In the left sidebar, click "Manage Library Access" (or "Users & Sharing" depending on version).
4. Click "Grant Library Access."
5. Enter your cousin's Plex account email.
6. Click Continue.
7. Select the libraries you want to share:
   - Movies
   - TV Shows
   - Music
   - Any other libraries
8. Click Grant Access.

### Step 3: Verify the Share Exists

After sending:

1. Go back to "Manage Library Access."
2. Your cousin should appear under the list of shared users.
3. Click their name.
4. Verify the desired libraries are checked.

### Step 4: Have Your Cousin Accept the Invitation

Your cousin should:

1. Log into [Plex](https://app.plex.tv).
2. Click the notifications bell.
3. Accept the library sharing invitation.

Alternatively:

1. Check email for a Plex invitation.
2. Open the invitation link.
3. Accept while logged into the correct Plex account.

### Step 5: Refresh Plex on Their Device

After accepting:

1. Log out of Plex on their device.
2. Log back in.
3. Look in the left sidebar under:
   - More >
   - Your server name

They should now see your shared libraries.

### Step 6: Verify Remote Access

If the library appears but content won't play:

1. On your Plex server:
   - Settings → Remote Access
2. Confirm it says:
   - "Fully accessible outside your network"

If it says unavailable:

1. Click "Enable Remote Access."
2. Make sure TCP port 32400 is forwarded from your router to your Debian server.
3. Verify any firewall allows TCP 32400.

### Step 7: Check Library Sharing Restrictions

On your Plex server:

1. Settings → Manage Library Access.
2. Select your cousin.
3. Ensure:
   - Libraries are checked.
   - Restrictions are not hiding all content.
   - Labels aren't restricting access.

### Step 8: Confirm the Server Is Signed In

On the Debian server:

1. Open Plex Settings.
2. General.
3. Verify the server is claimed by your Plex account.

You should see your Plex username associated with the server.

### Most Common Fix

The most common cause is that the invitation was sent but the user never accepted it, or accepted it on a different Plex account. Remove the share completely, re-send it to the correct email address, have them accept it immediately, then sign out and back into Plex.

If you tell me:
- Your Plex Media Server version
- Whether the user appears under "Manage Library Access"
- Whether they accepted the invitation
- Whether Remote Access shows "Fully accessible"

I can help narrow down exactly where the process is failing.

USER [2026-06-07 17:03:04]: In Step 3: Verify the Share Exists, on the Manage Library Access, he does not appear in the list of shared users. Only in the section that says Library Request Sent. He is not in the Accounts with Library Access

ASSISTANT [2026-06-07 17:03:08]: That narrows it down significantly.

If your cousin appears under "Library Requests Sent" but not under "Accounts with Library Access," Plex is still waiting for the invitation to be accepted. Until the invitation is accepted, Plex will not grant access to your libraries.

Have your cousin do the following:

1. Sign into the Plex account you invited at [Plex Web App](https://app.plex.tv).
2. Look for a notification bell in the upper-right corner.
3. Check for a library sharing invitation and accept it.

If there is no notification:

1. Check the email inbox associated with the Plex account.
2. Search for emails from Plex with subjects related to:
   - "Library Access Invitation"
   - "You've been invited"
   - "Plex Sharing Invitation"
3. Open the link from the email while logged into the correct Plex account.

If the invitation cannot be found:

1. Delete/cancel the pending invitation from your Plex server.
2. Send a new invitation.
3. Have your cousin stay logged into Plex and watch for the notification immediately after you send it.

Another common issue is that the email address you invited does not actually correspond to the Plex account your cousin uses. To verify:

1. Ask your cousin to log into Plex.
2. Click their profile icon.
3. Tell you the exact email address shown under Account settings.
4. Compare it character-for-character with the email address listed in your pending invitation.

If the emails don't match exactly, cancel the invitation and resend it to the correct Plex account email.

One other thing to check: does the pending invitation show as being sent to an email address, or to a Plex username? Let me know which one you're using, and whether your cousin can find any invitation notification in Plex itself. That will tell us the next step.

USER [2026-06-07 17:15:43]: When I go to app.flex.tv on my Macintosh using his user name and password, I do see all of the servers' libraries. When I use his iPhone and go to the exact same address, app.flex.tv, with the same user name, Bucks784, my libraries do not show up

ASSISTANT [2026-06-07 17:16:12]: That’s actually a **good sign**: if your libraries show up on the Macintosh when logged in as `Bucks784`, then the share itself is working. The problem is **not the invitation anymore** — it’s almost certainly an **iPhone client/session/display issue**.

### What this means

- **Mac shows your libraries** = your cousin’s Plex account already has access.
- **iPhone does not show your libraries** = the iPhone is either:
  - not really signed into the same Plex account/session,
  - only showing Plex’s online services,
  - hiding your server in the sidebar,
  - or using stale app/browser data.

### Do this on the iPhone, in order

#### 1. Confirm it is really the same Plex account
On the iPhone, after logging in:

1. Tap the profile/account icon.
2. Go to **Account**.
3. Verify the username is exactly `Bucks784`.
4. Also verify the email address matches the same Plex account that works on the Mac.

Sometimes the browser auto-fills into one account but the app/browser session is still tied to another one.

#### 2. Open the left menu and look under “More”
On iPhone, Plex often hides servers/libraries in the sidebar.

1. Open Plex on the iPhone.
2. Tap the menu icon in the upper-left if needed.
3. Scroll down and tap **More**.
4. Look for **your server name** there.
5. Tap your server name.

If your libraries appear there, the issue is just that they are **not pinned** to the main sidebar.

#### 3. Pin the shared libraries
If he can see your server under **More**:

1. Open **More**.
2. Find your server.
3. Find your shared libraries under it.
4. Pin the ones he wants visible.

After that, they should show on the main screen instead of only Plex services.

#### 4. Completely sign out on the iPhone
If the libraries still do not show:

1. Sign out of Plex on the iPhone.
2. Close the browser/app completely.
3. Reopen it.
4. Sign back in again as `Bucks784`.

If using Safari, also make sure it didn’t keep an old session cached.

#### 5. If using the iPhone browser, try “Request Desktop Website”
The mobile browser version can behave differently from the Mac browser version.

On the iPhone browser:

1. Open the site.
2. Use Safari’s **Request Desktop Website** option.
3. Then check the sidebar again and look under **More**.

If the desktop view shows the libraries, then the issue is just the mobile web layout.

#### 6. If using the Plex iPhone app, reset it
If this is in the actual Plex app, not Safari:

1. Sign out of the Plex app.
2. Force close the app.
3. Reopen and sign back in.
4. If still broken, delete and reinstall the Plex app.

This often fixes bad cached source lists.

#### 7. Check whether your server appears but won’t load
If your server name appears but the libraries are empty or unavailable, then check your server:

1. On your Plex server, go to **Settings**.
2. Open **Remote Access**.
3. Make sure it says your server is accessible outside your network.

If remote access is broken, sometimes another device on your local network may still work differently than an extern

… [34620 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/f40c19e37.md] …

**"Always."**
5. Tap **"Save Changes"** at the bottom.
6. **Refresh** the Safari page.

#### 2. The "Local Network" Reset
Sometimes the iPhone browser thinks a local server is a security threat.
1. Tap the **home** icon (the house) in the top left of the Plex interface.
2. Tap the **"Your Media"** plus (+) sign again.
3. If it still shows "Add your media to Plex," look at the very top left for **three horizontal lines (the Menu)**.
4. Tap that and look for **"More >"** at the bottom of that menu.

### The "Permanent" Solution (Highly Recommended)
Using Safari on an iPhone for Plex is very buggy, especially for shared users on a local network.

**Do this instead:**

1. Go to the **App Store** on the iPhone and download the official **Plex App**.
2. Sign in as `bucks784`.
3. **CRITICAL:** A pop-up will appear saying **"Plex would like to find and connect to devices on your local network."**
4. You **MUST** tap **"Allow"** or **"OK."**
5. Your server `tgunr` will appear instantly in the sidebar.

**Why the app is better:**
The app handles the security certificates and local "handshakes" much better than the Safari browser. Since `Plex 5.png` confirms he has access to 9 libraries, the app will find them immediately as long as you give it "Local Network" permission.

**If you stick with Safari:** Tap the **Wrench** -> **Debug** (or **General**) -> **Allow Insecure Connections** -> **Always**. That is usually the only thing stopping a local iPhone from seeing a local Debian server.
