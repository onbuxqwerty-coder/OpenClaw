---
name: browser-ui-actions
description: "Precise browser UI interaction patterns: click, type, scroll, navigate with human-like timing and stability checks. Use when you need reliable element interaction that avoids race conditions — always snapshot first to get refs, then act."
metadata:
  {
    "openclaw": { "emoji": "🖱️", "requires": { "bins": ["openclaw"] } }
  }
---

# browser-ui-actions — Reliable UI Interaction Patterns

## Core Principle

**Always snapshot before acting.** Refs change on every navigation. Never reuse refs from a previous snapshot.

## Standard Interaction Cycle

```bash
# 1. Take snapshot to get current refs
openclaw browser snapshot --efficient

# 2. Act on refs
openclaw browser click 12

# 3. Wait for result
openclaw browser wait --load
```

## Click Patterns

```bash
# Standard click
openclaw browser snapshot --efficient
openclaw browser click <ref>

# Click a button by visible text — use snapshot to find ref
# Example: find "Submit" button
openclaw browser snapshot
# Look for ref of element with text "Submit", e.g. ref=7
openclaw browser click 7

# Double-click (e.g. to open a file or rename)
openclaw browser click <ref> --double

# Right-click (context menu)
openclaw browser evaluate --fn '(el) => el.dispatchEvent(new MouseEvent("contextmenu", {bubbles:true}))' --ref <ref>
```

## Typing Patterns

```bash
# Type into a field
openclaw browser snapshot
openclaw browser click <input-ref>   # focus the input first
openclaw browser type <input-ref> "text to type"

# Type and submit (press Enter)
openclaw browser type <input-ref> "search query" --submit

# Clear and retype
openclaw browser evaluate --fn '(el) => { el.value = ""; el.dispatchEvent(new Event("input")); }' --ref <ref>
openclaw browser type <ref> "new value"
```

## Navigation

```bash
# Open new page
openclaw browser open https://example.com
openclaw browser wait --load

# Navigate in current tab
openclaw browser navigate https://example.com
openclaw browser wait --load

# Go back
openclaw browser evaluate --fn '() => window.history.back()'
openclaw browser wait --load

# Go forward
openclaw browser evaluate --fn '() => window.history.forward()'
openclaw browser wait --load
```

## Scroll Patterns

```bash
# Scroll to an element
openclaw browser scrollintoview <ref>

# Scroll down by pixels
openclaw browser evaluate --fn '() => window.scrollBy(0, 500)'

# Scroll to bottom
openclaw browser evaluate --fn '() => window.scrollTo(0, document.body.scrollHeight)'

# Scroll to top
openclaw browser evaluate --fn '() => window.scrollTo(0, 0)'
```

## Hover

```bash
openclaw browser hover <ref>
# Wait briefly for tooltip/dropdown to appear
openclaw browser wait --time 500
openclaw browser snapshot
```

## Key Presses

```bash
openclaw browser press Enter
openclaw browser press Tab
openclaw browser press Escape
openclaw browser press ArrowDown
openclaw browser press ArrowUp
openclaw browser press Space
openclaw browser press Backspace
```

## Stability Checks

Before interacting, verify the element is present:
```bash
openclaw browser snapshot --efficient
# If expected element not in snapshot → wait and retry
openclaw browser wait --time 1000
openclaw browser snapshot --efficient
```

## Edge Cases

1. **Element not visible**: Use `scrollintoview` before clicking, then re-snapshot.
2. **Stale refs after dynamic update**: After any AJAX action (e.g. submitting a form field), re-snapshot before next interaction.
3. **Overlapping overlay/modal**: Check snapshot for dialog/modal refs first; dismiss or interact with modal before proceeding.
4. **Disabled buttons**: Check via evaluate: `openclaw browser evaluate --fn '(el) => el.disabled' --ref <ref>` — if true, wait for condition that enables it.
