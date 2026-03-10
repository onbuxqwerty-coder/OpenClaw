---
name: error-recovery
description: "Detect browser task failures and self-correct. Identifies: 404/500 errors, CAPTCHAs, login walls, unexpected redirects, element not found, and page timeouts. Implements retry logic, takes error screenshots, and suggests alternative approaches. Use proactively when browser actions fail."
metadata:
  {
    "openclaw": { "emoji": "🛟", "requires": { "bins": ["openclaw"] } }
  }
---

# error-recovery — Detect Failures & Self-Correct

## Detect Failure State

After any browser action, check for failure:

```bash
# Check for page errors
openclaw browser errors

# Check HTTP status / page title for 404/500
openclaw browser evaluate --fn '() => ({url: location.href, title: document.title, status: window.performance?.getEntriesByType("navigation")[0]?.responseStatus})'

# Get a quick page overview
openclaw browser snapshot --efficient
```

### Failure Detection Checklist

| Condition | Detection |
|-----------|-----------|
| 404 Not Found | Title contains "404" / "Not Found" or URL still loading |
| 500 Server Error | Title contains "500" / "Error" / "Server Error" |
| CAPTCHA | Snapshot contains "captcha", "robot", "human verification" |
| Login wall | Snapshot shows "Sign in" / "Log in" form prominently |
| Redirect loop | URL changes repeatedly without settling |
| Element not found | Snapshot does not contain expected ref or text |
| Timeout | `openclaw browser wait --load` hangs or errors |

## Take Error Screenshot

```bash
# Always screenshot on failure for debugging
openclaw browser screenshot --full-page
# Note the path returned (MEDIA:...)
```

## Retry with Backoff

For transient failures (network issues, slow loading):

```bash
# Attempt 1 — wait 1 second then retry
openclaw browser wait --time 1000
openclaw browser navigate <same-url>
openclaw browser wait --load

# Attempt 2 — wait 2 seconds
openclaw browser wait --time 2000
openclaw browser navigate <same-url>
openclaw browser wait --load

# Attempt 3 — wait 4 seconds
openclaw browser wait --time 4000
openclaw browser navigate <same-url>
openclaw browser wait --load

# After 3 failures — report to user
```

## Recovery Strategies by Failure Type

### Element Not Found
```bash
# Re-snapshot (refs may have changed)
openclaw browser snapshot
# Search for element by text/label instead of assumed ref
# Scroll to look for off-screen element:
openclaw browser evaluate --fn '() => window.scrollTo(0, 0)'
openclaw browser snapshot
```

### CAPTCHA
```bash
# Screenshot and report — cannot auto-solve
openclaw browser screenshot --full-page
# Report: "CAPTCHA detected at <URL>. Manual intervention required."
```

### Login Wall
```bash
# Use form-handler skill to log in first
# Then retry the original task
openclaw browser snapshot
# Find login form fields and fill them
```

### 404/Wrong URL
```bash
# Try the homepage and navigate from there
openclaw browser evaluate --fn '() => location.origin'
# Get the base URL, then navigate to it and search for the content
```

### Page Stuck / Infinite Load
```bash
# Force stop loading
openclaw browser evaluate --fn '() => window.stop()'
openclaw browser snapshot --efficient
# Work with partial content, or navigate back and retry
```

### Unexpected Redirect
```bash
# Check where we ended up
openclaw browser evaluate --fn '() => location.href'
# If redirected to login → use form-handler to authenticate
# If redirected to error page → retry original URL
```

## Log Recovery Attempt

After each recovery attempt, note in your working memory:
- What failed: `<skill>:<action> at <url>`
- Error type: `404 | captcha | timeout | element-not-found | redirect`
- Recovery applied: `retry | navigate-home | login | report-to-user`
- Outcome: `resolved | failed-after-3-retries`

## Edge Cases

1. **Silent failure (action succeeds but result is wrong)**: Compare actual page state vs expected state after each major step. If mismatch, treat as failure.
2. **Intermittent flakiness**: On 2nd failure of same action, screenshot the page, change approach (e.g., try clicking by text search instead of ref).
3. **Rate limiting (429)**: Back off with longer wait: `openclaw browser wait --time 30000` (30 seconds). Check `Retry-After` header via network requests if available.
