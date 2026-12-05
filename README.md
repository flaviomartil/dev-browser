# Dev Browser

Browser automation for Claude Code via MCP. Control Opera GX (or Chrome/Edge) directly from Claude without starting anything manually.

Based on [dev-browser](https://github.com/sawyerhood/dev-browser) by [Sawyer Hood](https://github.com/sawyerhood), with extended features: a dedicated MCP server, side panel, tab management, and a configurable relay URL.

## What It Does

- **Browser extension** - Connects your browser to the relay server via Chrome DevTools Protocol (CDP)
- **MCP Server** - Exposes 10 automation tools for Claude Code to use directly
- **Relay auto-start** - The relay starts automatically on the first tool call, no manual setup needed

## Installation

### 1. Install server dependencies

```bash
cd skills/dev-browser
npm install
```

### 2. Install the browser extension

1. Open `opera://extensions` (or `chrome://extensions`)
2. Enable **Developer mode** (toggle in the top-right corner)
3. Click **Load unpacked**
4. Select the `extension/dist` folder from this repository
5. The "dev-browser" extension will appear in your toolbar

### 3. Configure the MCP Server in Claude Code

Add to your `~/.claude/settings.json` inside `"mcpServers"`:

```json
"dev-browser": {
  "command": "npx",
  "args": ["tsx", "/FULL/PATH/dev-browser/skills/dev-browser/scripts/start-mcp.ts"],
  "cwd": "/FULL/PATH/dev-browser/skills/dev-browser"
}
```

Replace `/FULL/PATH/` with the actual path where you cloned the repository.

### 4. Restart Claude Code

Close and reopen Claude Code so it picks up the new MCP server.

## Daily Usage

### Basic Workflow

1. **Open your browser** normally (Opera GX, Chrome, Edge)
2. **Click the dev-browser extension** in the toolbar - it will connect to the relay
3. **Use Claude** normally - it now has access to the browser tools

Claude can do things like:

```
"Open Google and search for X"
"Take a screenshot of the current page"
"Click the login button"
"Read the page content"
"Fill out the form with my details"
```

### Available Tools

| Tool | What it does |
|------|--------------|
| `browser_list_tabs` | Lists all open tabs in the browser |
| `browser_attach_tab` | Attaches to a specific tab for automation |
| `browser_snapshot` | Lists controlled targets (already connected tabs) |
| `browser_navigate` | Navigates to a URL |
| `browser_read_page` | Reads the text of the page (or of a specific element) |
| `browser_screenshot` | Takes a screenshot and saves it as PNG |
| `browser_click` | Clicks an element (by CSS selector or text) |
| `browser_type` | Types text into an input |
| `browser_evaluate` | Executes JavaScript on the page |
| `browser_get_snapshot` | Returns the ARIA accessibility tree of the page |

### Practical Examples

**Search something:**
> "List the tabs, attach to the Google tab, search for 'playwright mcp', and show me the results"

**Fill out a form:**
> "Attach to the form tab, fill in the email field with 'my@email.com', and click Submit"

**Inspect a page:**
> "Take a screenshot of the current page" or "Read the body content"

**Debug/Dev:**
> "Run `document.querySelectorAll('a').length` on the page" (via `browser_evaluate`)

## Architecture

```
Browser (Opera/Chrome/Edge)
    |
    | Chrome DevTools Protocol
    v
Extension (extension/dist)
    |
    | WebSocket
    v
Relay Server (auto-start on port 9222)
    |
    | HTTP + CDP
    v
MCP Server (stdio)
    |
    | MCP Protocol
    v
Claude Code
```

- **Extension** - Runs in the browser, intercepts CDP, and forwards over WebSocket to the relay
- **Relay** - WebSocket bridge between the extension and Playwright clients
- **MCP Server** - Translates Claude tool calls into Playwright commands
- **Lazy init** - The relay only starts when Claude calls the first tool

## Development

### Extension

```bash
cd extension
npm install
npm run dev        # Dev mode with hot reload
npm run build      # Production build
npm run test:run   # Run tests
```

### Server/MCP

```bash
cd skills/dev-browser
npm install
npm test                          # Run tests
npx tsc --noEmit                  # Type check
npx tsx scripts/start-mcp.ts      # Run MCP server manually
npx tsx scripts/start-relay.ts    # Run relay standalone
```

## Credits

Original project: [sawyerhood/dev-browser](https://github.com/sawyerhood/dev-browser) by [Sawyer Hood](https://github.com/sawyerhood)

## License

MIT
