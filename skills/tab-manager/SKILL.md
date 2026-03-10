---
name: tab-manager
description: Manage multiple browser tabs and windows. Open URLs in new tabs, switch between tabs, close tabs, handle popups that open automatically, and interact with alert/confirm/prompt dialogs. Use for multi-tab research, comparing pages, or handling sites that open new windows.
metadata:
  {
    "openclaw": { "emoji": "🗂️", "requires": { "bins": ["openclaw"] } }
  }
---

# tab-manager — Multi-Tab Workflow

## List and Switch Tabs

```bash
# See all open tabs
openclaw browser tabs
# Returns: [{ id, url, title }, ...]

# Switch to a tab by ID
openclaw browser focus <tabId>

# Then interact normally
openclaw browser snapshot
```

## Open URL in New Tab

```bash
openclaw browser open https://example.com
# This opens in a new tab and switches to it automatically
openclaw browser wait --load
```

## Close a Tab

```bash
openclaw browser tabs
# Find the tabId to close
openclaw browser close <tabId>
# Focus returns to previous tab
```

## Handle Automatic Popups

When clicking a link that opens a new window/tab:
```bash
# Before clicking the link that might open popup
openclaw browser tabs
# Note current tab IDs

# Click the link
openclaw browser click <link-ref>
openclaw browser wait --time 1000

# Check for new tabs
openclaw browser tabs
# Find the new tabId and switch to it
openclaw browser focus <new-tabId>
openclaw browser wait --load
openclaw browser snapshot
```

## Handle Dialogs (alert/confirm/prompt)

```bash
# Before triggering an action that causes a dialog:

# Accept (OK) any upcoming alert/confirm
openclaw browser dialog --accept

# Dismiss (Cancel) any upcoming confirm
openclaw browser dialog --dismiss

# Answer a prompt dialog
openclaw browser dialog --accept --text "my answer"

# Then trigger the action
openclaw browser click <button-that-triggers-dialog>
```

## Multi-Tab Research Pattern

```bash
# Open multiple URLs for comparison
openclaw browser open https://site1.com
openclaw browser wait --load
openclaw browser open https://site2.com
openclaw browser wait --load

# List tabs
openclaw browser tabs

# Switch between them
openclaw browser focus <tab1-id>
openclaw browser snapshot --efficient

openclaw browser focus <tab2-id>
openclaw browser snapshot --efficient
```

## Edge Cases

1. **Popup blocked**: Some sites block `window.open()`. If clicking a link doesn't open a new tab, try right-clicking and using context menu, or directly navigate to the URL.
2. **Tab closes itself**: Some OAuth/payment tabs close after completion. After such a tab closes, use `openclaw browser tabs` to find which tab is now active and focus it.
3. **Dialog blocks interaction**: If a dialog appears unexpectedly and no prior `dialog --accept` was set, use `openclaw browser dialog --dismiss` to clear it, then re-snapshot.
