---
name: mobile-design-reference
description: Look at how real iOS apps design a screen or flow before building it. Use when designing, building or reviewing mobile UI such as onboarding, login, paywalls, settings, search, checkout or empty states, or when the user asks how other apps handle a screen.
---

# Mobile design reference

The `mobileappdesign` MCP server gives you 170,000+ real iOS app screens. Look at real examples before you design or build a mobile screen.

## Tools

- `list_flow_families`: every UI pattern family (onboarding, authentication, subscription-paywall, ...) with counts.
- `search_apps`: find apps by name or category.
- `get_app`: one app's details and flows.
- `search_screens`: screens for a pattern family, optionally filtered.
- `show_screens`: show a set of screens to the user.
- `get_screen_image`: fetch one screenshot so you can look at it.

## How to use them

1. Map the request to a pattern family. Call `list_flow_families` if unsure.
2. Call `search_screens` for that family. Pick 3 to 5 strong, varied examples.
3. Call `get_screen_image` on those and look at layout, hierarchy, copy and controls.
4. Name the apps you drew from, and say what you took from each.
5. Build the screen in the project's own design system. Take structure, not branding.

## If the server is not connected

The server needs a Pro API key in `MOBILEAPPDESIGN_API_KEY`. Tell the user to create one at https://www.mobileappdesign.io/mcp and restart Claude Code.
