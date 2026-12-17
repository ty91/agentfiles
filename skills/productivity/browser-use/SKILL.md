---
name: browser-use
description: Choose which browser tool to use for browser tasks. Use when a task involves opening pages, automating websites, or testing/debugging in a browser.
---

# Browser Use

Pick the browser tool based on the type of task:

## Development testing and debugging

For local dev servers, UI verification, bug reproduction, or debugging during development:

1. Use the current harness's built-in browser first (e.g., T3 Code's `preview_*` browser when enabled).
2. If unavailable, fall back to a secondary browser integration such as `claude-in-chrome` (or headless Playwright when appropriate).

## Everyday and non-development web tasks

For all other browser work—logged-in sites, portals, account lookups, general web workflows, or handing off a login page to the user:

1. Prioritize `aside-browser` MCP first.
2. If `aside-browser` fails with `Chrome extension not connected` or `not connected to the daemon` (or all profiles show `connected: false`, which happens on macOS when Aside is running with all windows closed), run `open -a Aside` to open a window and reconnect profiles, then retry. Do not run `aside status` or other bare `aside` CLI commands to check status—they launch a new Aside agent session.
3. Fall back to another browser only if `aside-browser` is still unavailable or the user asks for a different browser.
