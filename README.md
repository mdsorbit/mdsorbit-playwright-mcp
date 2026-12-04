# MDS Orbit — Playwright MCP Agent

A local browser-automation server powered by Microsoft's Playwright MCP. It lets a compatible MCP client inspect pages and perform browser actions such as navigation, clicking, typing, scrolling, and screenshots.

## What this repository provides

- Local Playwright MCP server
- Standard stdio mode for MCP clients running on the same computer
- Local HTTP MCP mode at `http://127.0.0.1:8931/mcp`
- Browser automation through Playwright's accessibility-based tools

## Requirements

- Node.js 20 or newer
- Windows, macOS, or Linux desktop for the normal Chromium workflow
- An MCP client that supports local MCP servers or remote HTTP MCP connectors

## Install

```bash
npm install
npx playwright install chromium
```

## Run locally (stdio)

Use this when the MCP client runs on the same computer:

```bash
npm start
```

Example client configuration:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "node",
      "args": ["/absolute/path/to/mdsorbit-playwright-mcp/node_modules/@playwright/mcp/cli.js"]
    }
  }
}
```

## Run local HTTP MCP endpoint

```bash
npm run start:http
```

The endpoint is:

```
http://127.0.0.1:8931/mcp
```

This binds to loopback only. It is not exposed to the public internet.

## Connecting to ChatGPT

A local `127.0.0.1` address is not reachable by ChatGPT's cloud service. To connect ChatGPT, you need a publicly reachable HTTPS MCP URL and an authentication layer in front of it (for example, a protected tunnel or reverse proxy). Do **not** expose the Playwright MCP port directly to the internet: the browser can access logged-in sessions and websites on your behalf.

If your ChatGPT account supports custom MCP connectors/developer mode, add the protected HTTPS MCP URL there. Availability and setup vary by ChatGPT plan and workspace settings. This repository does not claim that a connector has already been created.

## Android / Termux note

The standard Playwright-managed Chromium workflow is intended for desktop operating systems. Android/Termux does not provide the same officially supported browser installation path. For a reliable first version, run the browser agent on your laptop/desktop. A separate Android Chrome remote-debugging setup would be needed to automate the phone's browser.

## Safety

- Only automate websites and accounts you are authorized to use.
- Keep the HTTP server on loopback unless it is protected by strong authentication.
- Never publish browser cookies, passwords, session files, or API tokens.
- Human confirmation should be required before payments, purchases, account deletion, or final irreversible submissions.

## Project status

This repository is the local Playwright MCP foundation. A protected remote HTTPS bridge and ChatGPT connector setup are separate deployment steps and are not yet configured.
