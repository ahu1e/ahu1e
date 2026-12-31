<img src="./assets/night-train.webp" alt="City lights through a rain-streaked train window" width="100%">

## Artem · @ahu1e

My 3D printer takes commands over Telegram. Every new tab in my browser runs code I wrote.

I build backend services and bots in **Python**, experiment with real-time audio processing in **Rust**, and spend a lot of time getting software to talk to hardware.

### Selected work

**[yunagi](https://github.com/ahu1e/yunagi)** &nbsp;·&nbsp; Chrome extension &nbsp;·&nbsp; `JavaScript` `Manifest V3`

A new tab page with a layer editor. You can tuck the clock behind a mountain ridge in your wallpaper and keep the search bar in front. The layers stay aligned as the view moves. The command palette handles navigation, search suggestions, and calculations locally.

[Get the latest release](https://github.com/ahu1e/yunagi/releases/latest) &nbsp;·&nbsp; [Explore the layout engine](https://github.com/ahu1e/yunagi/blob/main/layout-workspace.js)

**[Ramus MCP](https://github.com/ahu1e/ramus-mcp)** &nbsp;·&nbsp; Diagram automation &nbsp;·&nbsp; `Java 21` `MCP`

An MCP server that lets AI agents edit IDEF0 and DFD diagrams without opening Ramus. If you save a change while an agent is working, your edit wins.

The server writes the agent’s changes to a temporary file, then reopens it to verify the result. It then checks the original file’s SHA-256 hash under lock. If the file has changed since the agent read it, the write stops.

[Read the implementation](https://github.com/ahu1e/ramus-mcp/tree/main/src) &nbsp;·&nbsp; [See the end-to-end test](https://github.com/ahu1e/ramus-mcp/blob/main/src/test/stdio_smoke.py)

### On my workbench

I run a **Proxmox** homelab and tie my devices together with **Home Assistant**. When a device needs a custom interface, I reach for an **ESP32** and a soldering iron.
