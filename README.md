# cursor-setup-task

## What I installed

- Cursor IDE
- Claude Code (via npm in PowerShell)
- Codex (via Cursor Extensions)
- Node.js (needed to install Claude Code)
- Git for Windows (Claude Code needs this to run on Windows)

## Steps I followed

1. Installed Cursor IDE from cursor.com
2. Installed Node.js from nodejs.org
3. Installed Git for Windows
4. Ran `npm install -g @anthropic-ai/claude-code` in PowerShell as admin
5. Logged into Claude Code via browser
6. Installed Codex from the Cursor Extensions marketplace
7. Created this GitHub repo and wrote this README

## Issues I ran into

- PowerShell was blocking scripts — fixed by running `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` as admin
- Node.js installer got interrupted the first time — ran it as administrator and it worked
- Claude Code needed Git for Windows to run, so had to install that separately
- Ctrl+V doesn't paste in PowerShell — right-click does, and the auth code shows as asterisks but it's actually being pasted
