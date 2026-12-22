# local-browser-devtools-mcp

[English](README.md) · [한국어](README.ko.md)

**Zero external npm dependencies.** A single-file DevTools MCP server tested with Google Chrome and Microsoft Edge.

This standalone project connects to the Chrome DevTools Protocol (CDP) using Node.js built-in APIs.

**Works in offline environments.** With Node.js and Chrome or Edge installed, you can run the MCP server without internet access or `npm install`. Connect to a browser on the same computer to debug local pages and internal web apps.

To use an agent offline, the MCP client and model also need to run in that environment.

## Requirements

- Node.js must provide the built-in `WebSocket` API, which became stable in Node.js 22.4.0. [Node.js WebSocket documentation](https://nodejs.org/download/release/v22.4.0/docs/api/globals.html#class-websocket)
- Chrome or Edge must be installed locally and have remote debugging enabled for the browser profile.
- The MCP client must be able to launch a local process over `stdio`.

Tested on Windows with Node.js 24.19.0 and dedicated regular profiles in Chrome 157.0.8103.51 and Edge 158.0.4370.33.

## Use an existing Chrome or Edge profile

Register the MCP server once, then pass `browser: "chrome"` or `browser: "edge"` to `connect_browser` or `new_page`. If no path is configured, the server uses the browser's default user data directory.

The default directories for stable releases on Windows are below.

- Chrome `%LOCALAPPDATA%\Google\Chrome\User Data`
- Edge `%LOCALAPPDATA%\Microsoft\Edge\User Data`

For example, calling `new_page` with `{"browser":"edge","url":"about:blank"}` opens a new Edge tab. The browser most recently connected or used to open a tab becomes the default for subsequent calls. Other tools also accept `browser` to select a target explicitly.

### Enable remote debugging for an existing profile

- **Chrome 144 or later** Open `chrome://inspect/#remote-debugging` and enable remote debugging. [Chrome connection approval guide](https://developer.chrome.com/docs/devtools/agents/get-started/configuration/#automatic-connection-chrome-144)
- **Microsoft Edge** Open `edge://inspect/#remote-debugging` and enable remote debugging. [Edge connection guide](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/devtools-mcp-server#option-b-use-edgeinspect-to-enable-remote-debugging)

If the MCP server cannot connect, it opens the browser's debugging settings using the existing profile. Enable remote debugging and try the call again. Select **Allow** if the browser prompts you to approve the connection.

### Use a custom user data directory

If your browser uses a custom user data directory, set `BROWSER_CHROME_USER_DATA_DIR` or `BROWSER_EDGE_USER_DATA_DIR` in a `.env.local` file next to `local-browser-devtools-mcp.js` or in the MCP server's environment. Environment variables take precedence over the file. Remove any previously configured test profile path to return to the default directory.

If the server cannot find the browser executable in the standard Windows installation paths, set `BROWSER_CHROME_EXECUTABLE` or `BROWSER_EDGE_EXECUTABLE` to its absolute path. The existing `BROWSER_USER_DATA_DIR` setting can be used to connect to one running browser.

## Register the MCP server

The example below is for clients that use the JSON `mcpServers` format. Replace the script path with its actual location. The default profiles require no additional path settings. One server entry supports both Chrome and Edge. If you already registered this server, update its script path to end in `local-browser-devtools-mcp.js`.

```json
{
  "mcpServers": {
    "local-browser-devtools-mcp": {
      "command": "node",
      "args": ["C:/path/to/local-browser-devtools-mcp/local-browser-devtools-mcp.js"]
    }
  }
}
```

## Tools

| Tool | Description |
| --- | --- |
| `connect_browser` | Select Chrome or Edge with `browser` and connect to an existing tab. Launch the browser with its existing profile if needed. The default `mode` is `normal`. |
| `list_pages` | List tabs and URLs in the selected context. Use `scope=all` to list every tab the browser exposes through CDP. |
| `navigate_page` | Navigate the selected tab to an `http:`, `https:`, or `about:blank` URL. |
| `evaluate_script` | Run JavaScript in the selected tab and return the result. |
| `new_page` | Open a new tab in the regular profile of the specified `browser`. The default URL is `about:blank`. Pass the returned `pageId` to other tools. |
| `take_screenshot` | Capture the selected tab. Use `output: "file"` to save a PNG and return its absolute path. |
| `start_console_capture` | Start collecting console messages and JavaScript errors in the selected tab. |
| `list_console_messages` | Read recent console messages. Use `stop: true` to return the final batch and stop collection. |
| `list_network_requests` | Start collecting network summaries on the first call. Subsequent calls return HTTP methods, URL paths, response statuses, and durations. |
| `mock_api_response` | Select a local test API by request ID or URL and replace the next matching GET response with JSON. |

For `navigate_page` and `evaluate_script`, use the tab ID from `list_pages` as `pageId`. The `incognito` mode depends on whether the browser exposes the context of existing private tabs through CDP. Integration testing covered regular Chrome and Edge tabs.

### Reproduce an issue in a tab

1. Get the `pageId` returned by `new_page`.
2. Start collecting console and network data for that tab with `start_console_capture` and `list_network_requests`.
3. Open the test page with `navigate_page` and reproduce the issue.
4. Inspect the results with `list_console_messages`, `list_network_requests`, and `take_screenshot`.

Console and network capture each retain up to 100 recent entries per tab in memory. Listing returns 20 entries by default and up to 50. Pass `stop: true` to either list tool to get the final entries and stop collecting. Network summaries omit URL query strings, headers, cookies, and request and response bodies.

### Choose a screenshot area and save to disk

By default, `take_screenshot` captures the current viewport. Each example below saves a PNG and returns its absolute path as text.

| Capture | Example tool arguments |
| --- | --- |
| Full page, including scrollable content | `{"pageId":"…","scope":"fullPage","output":"file"}` |
| Element matching a CSS selector | `{"pageId":"…","scope":"element","selector":"#product-detail","output":"file"}` |
| Viewport scrolled to the element, with a red outline | `{"pageId":"…","scope":"viewport","selector":"#product-detail","highlight":true,"output":"file"}` |

A CSS selector applies to the first matching element in the current document. The browser scrolls to that element when you specify a selector and removes the red outline after capture. A full-page screenshot covers the currently loaded document. Scroll first to load any content that appears only as you scroll.

Files are saved to `screenshots/` next to the script by default. Set `BROWSER_SCREENSHOT_DIR` to change the destination. If you omit `output`, the PNG is returned in the MCP response. For large captures, use `output: "file"`. The file size limit is 32 MiB.

### Mock an API response from the network list

1. Call `list_network_requests` in a local test tab, then trigger the API request.
2. Call it again for the same tab and find the `requestId` of a request marked `mockable: true`.
3. Call `mock_api_response` with the same `pageId`, the selected `requestId`, and the JSON `body` you want to return. The default `status` is `200`.
4. Trigger the same API request again. The mock applies to the first matching request within 30 seconds.

The request ID is valid while capture remains active for that tab. If you know the address, you can specify the exact `url` instead of `requestId`. Mocking applies to same-origin GET requests using `127.0.0.1` or `[::1]`. The server delivers the configured JSON response to the tab that made the intercepted request.

## Connection permissions

An MCP client with an approved connection can read or modify the connected tabs. The client receives tab URLs, script results, logs, and screenshots. Depending on the client configuration, it may forward this data to an external model. The server reads debugging connection information from the selected user data directory. Connecting an existing browser profile can give the agent access to tabs where you are signed in. Approve connections from MCP clients you trust. [Chrome remote debugging guide](https://developer.chrome.com/docs/devtools/agents/get-started/configuration/)

## Verification

```sh
node --check local-browser-devtools-mcp.js
node --test test/smoke.test.cjs
```

The `stdio` tests cover MCP initialization, tool listing, error responses, and prevention of unconfigured connections. The basic tools, new tabs, PNG output, console and network capture, and one-time API mocking were verified with dedicated Chrome and Edge profiles and a local test page.

## License

Licensed under the MIT License. [Full license text](LICENSE)
