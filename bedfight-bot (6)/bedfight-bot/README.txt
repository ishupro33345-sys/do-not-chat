========================================
  Bedfight Tournament Discord Bot
========================================

REQUIREMENTS
------------
  Node.js v18 or newer — https://nodejs.org

SETUP (do this once)
---------------------
1. Rename .env.example to .env
2. Open .env and paste your bot token:
     DISCORD_BOT_TOKEN=your_token_here
3. Install packages:
     npm install

RUN THE BOT
-----------
     npm start

IMPORTANT — Enable intents in Developer Portal
------------------------------------------------
https://discord.com/developers/applications -> Your App -> Bot

  [x] Server Members Intent      (REQUIRED)
  [x] Message Content Intent     (REQUIRED)

IMPORTANT — Bot permissions needed
------------------------------------
Scopes: bot + applications.commands
Permissions: Send Messages, View Channels, Read Message History,
             Add Reactions, Moderate Members (for timeouts)

COMMANDS (Admin only)
------------------------------
/setstatus  /resetstatus  /message  /dm  /starboard

AUTO-MUTE CHANNEL
-----------------
Channel 1516470489126670416 is watched automatically.
Anyone (non-admin) who sends a message there is:
  - Message deleted
  - Timed out for 1 day
  - DMed an explanation
  - Reported to all admin DMs

========================================
