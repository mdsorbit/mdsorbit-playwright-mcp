# MDS Orbit — Playwright MCP

Free browser-automation MCP server scaffold.

## Important Android note
This project can be downloaded and its Node.js files inspected in Termux. The standard Playwright-managed Chromium browser is not officially supported as a native Android/Termux browser install. Do not run `npx playwright install chromium` on Android expecting it to work.

To automate Android Chrome, a separate Chrome remote-debugging/CDP setup is required. This repository does not claim that setup is already configured or connected to ChatGPT.

## Requirements
- Node.js 20+
- An MCP host that supports local stdio servers
- A supported desktop OS/browser for the standard Playwright-managed Chromium workflow

## Standard supported-host setup
```bash
npm install
npm start
```

The server launches `@playwright/mcp` over stdio. Keep the process running while the MCP host is connected.

## Example MCP config
See `mcp-config.example.json`.

## Limits
- This does not connect the server to the ChatGPT Android app automatically.
- No TinyFish credits or paid API key are required for the local server itself.
- Only automate accounts and websites you are authorized to access.
