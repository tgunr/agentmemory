---
type: Fact
title: OpenClaw Usage Examples — Abacus ChatLLM session, 2026-01-31
source: abacus | se
description: OpenClaw Usage Examples — Abacus ChatLLM session, 2026-01-31
source: abacus | session: abacus:1404d9ba1c | date: 2026-01-31 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: c
resource: agentmemory://memory/mem_myd51f7p_200f9bb0be36
tags: ["abacus", "conversation", "chatllm", "abacus-session:1404d9ba1c", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:18:50.018Z
source: agentmemory
strength: 7
---
# Content

OpenClaw Usage Examples — Abacus ChatLLM session, 2026-01-31
source: abacus | session: abacus:1404d9ba1c | date: 2026-01-31 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, CLAUDE_V4_5_SONNET, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/1404d9ba1c.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1404d9ba1c.md
record-sha256: bd7cecfe 4cf442a3 5c4aed94 04150e91 e51a7bfc 5574db78 4b650679 9d41a48f | content-sha256: 1c653fc9 a481c9e3 40a4510f 0ba58937 8170bd3a 5d0b0ac8 751c381e 5461be2a
USER [2026-01-31 11:43:44]: Show me example of how to use openclaw

ASSISTANT [2026-01-31 11:44:09]: I'll help you with examples of how to use OpenClaw. Let me search for the latest information and documentation about it.

Based on the search results, here are some practical examples of how to use **OpenClaw** (formerly Clawdbot/Moltbot):

## Basic Setup & Installation

**Install OpenClaw:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Run the onboarding wizard:**
```bash
openclaw onboard --install-daemon
```

## Practical Usage Examples

### 1. **Email & Calendar Management**
OpenClaw can clear your inbox, send emails, and manage your calendar directly from chat apps like WhatsApp or Telegram.

### 2. **Web Research & File Creation**
You can ask OpenClaw to research a topic and save it to a file:
```
"Research the latest AI developments and save them to a markdown file"
```
OpenClaw will search the web, gather information, and create a documented file with sources.

### 3. **Flight Check-ins**
According to [user testimonials](https://openclaw.ai/), OpenClaw can automatically check you in for flights.

### 4. **Self-Improvement Through Conversation**
One user had OpenClaw [set up a proxy to route their CoPilot subscription](https://openclaw.ai/) as an API endpoint, showing how the bot can build upon itself through natural conversation.

### 5. **Home Automation**
Users have connected OpenClaw to control [air purifiers](https://openclaw.ai/) and other smart home devices based on personal health metrics.

### 6. **Development Tasks**
- Create custom skills and extensions
- Run autonomous coding loops from your phone
- Fix tests and open pull requests via Telegram

## Key Features

According to the [official documentation](https://docs.openclaw.ai/start/getting-started):

- **24/7 availability** with persistent memory
- **Multi-platform support**: WhatsApp, Telegram, Discord, Slack, iMessage
- **Proactive actions**: cron jobs, reminders, background tasks
- **Local control**: runs on your machine, not in a cloud

## Security Note

⚠️ OpenClaw has direct system access, so you should:
- Run it as a non-privileged user
- Keep it in a dedicated directory
- Be explicit with file operations
- Test on a VM first

For detailed tutorials, check out the [Codecademy guide](https://www.codecademy.com/article/open-claw-tutorial-installation-to-first-chat-setup) or the [official documentation](https://docs.openclaw.ai/start/getting-started).

USER [2026-01-31 11:45:43]: How can I use it to read macOS mail?

ASSISTANT [2026-01-31 11:45:53]: To use OpenClaw to read your macOS Mail, you typically leverage its **Skills** system. OpenClaw is designed to interact with your local environment, and because it runs on your machine, it can use AppleScript or direct file access to interface with native macOS applications.

### 1. Enable the Mail Skill
During the initial setup or by using the configuration command, you need to ensure the Mail skill is active. If you have already onboarded, you can try to add it via the CLI:

```bash
openclaw configure --section skills
```

Alternatively, you can simply ask your OpenClaw assistant (via Telegram, WhatsApp, or the TUI) to enable it:
> "Can you enable the skill to read my macOS Mail?"

### 2. Grant Permissions (Crucial)
Because OpenClaw needs to "drive" your Mac to read emails, macOS will prompt you for security permissions.
*   **Full Disk Access:** OpenClaw (or the terminal/app running it) usually needs Full Disk Access to read the Mail database.
*   **Automation:** You will likely see a popup asking if "Terminal" (or OpenClaw) can control "Mail.app". You must click **OK**.
*   **Privacy & Security:** Go to `System Settings > Privacy & Security > Automation` and ensure the toggle for Mail is on for your terminal or the OpenClaw app.

### 3. Example Commands
Once configured and permissions are granted, you can interact with your mail using natural language from your connected chat app:

*   **Summarize Recent Emails:**
    > "Check my inbox and give me a summary of the last 5 emails I received today."
*   **Search for Specific Info:**
    > "Find the email from 'Delta' about my flight and tell me the confirmation number."
*   **Check for Specific Senders:**
    > "Did I get any emails from my boss in the last two hours?"

### 4. Advanced: Custom AppleScript Skill
If the built-in skill doesn't meet your needs, OpenClaw allows you to create custom skills. Since it can execute code, you can ask it to write a script to fetch specific data. 

**Example request to OpenClaw:**
> "Create a skill that uses AppleScript to find all unread emails in my 'Work' folder and lists the subjects."

### Troubleshooting
*   **Mail.app must be open:** For many AppleScript-based interactions, the Mail application needs to be running in the background.
*   **Database Indexing:** If OpenClaw says it can't find anything, ensure your Mail.app has finished indexing its messages.
*   **Sandbox Mode:** If you are running OpenClaw in a highly restricted sandbox, it may not be able to "reach out" to other apps. Check your `agents.json` to ensure the `sandbox` mode is set to `off` or `non-main` for the agent you are using.

For more technical details on how skills are structured, you can refer to the [OpenClaw Skills Documentation](https://docs.openclaw.ai/tools-&-skills/skills).
