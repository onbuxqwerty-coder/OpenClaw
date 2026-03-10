---
name: dom-parser
description: Extract and parse structured data from page DOM and accessibility tree. Use when you need to read page content, find specific elements, extract text, detect page state, or get a structured overview of interactive elements. Always use snapshot (not screenshot) for DOM interaction.
metadata:
  {
    "openclaw": { "emoji": "🔍", "requires": { "bins": ["openclaw"] } }
  }
---

# dom-parser — DOM Extraction & Analysis

## Get Page Overview

```bash
# Full snapshot (all interactive elements + text)
openclaw browser snapshot

# Efficient snapshot (shorter, for large pages)
openclaw browser snapshot --efficient

# Accessibility tree (ARIA roles and labels)
openclaw browser snapshot --format aria

# Limit output for very long pages
openclaw browser snapshot --limit 100
```

## Extract Specific Content

### Get element text by ref
```bash
openclaw browser evaluate --fn '(el) => el.textContent' --ref <ref>
```

### Get all text content
```bash
openclaw browser evaluate --fn '() => document.body.innerText'
```

### Get element attribute
```bash
openclaw browser evaluate --fn '(el) => el.getAttribute("href")' --ref <ref>
openclaw browser evaluate --fn '(el) => el.getAttribute("src")' --ref <ref>
```

### Count elements matching selector
```bash
openclaw browser evaluate --fn '() => document.querySelectorAll("table tr").length'
```

### Extract all links
```bash
openclaw browser evaluate --fn '() => Array.from(document.querySelectorAll("a")).map(a => ({text: a.textContent.trim(), href: a.href})).filter(l => l.href)'
```

### Extract all headings
```bash
openclaw browser evaluate --fn '() => Array.from(document.querySelectorAll("h1,h2,h3,h4")).map(h => ({level: h.tagName, text: h.textContent.trim()}))'
```

### Extract table data
```bash
openclaw browser evaluate --fn '() => {
  const rows = Array.from(document.querySelectorAll("table tr"));
  return rows.map(row => Array.from(row.querySelectorAll("td,th")).map(cell => cell.textContent.trim()));
}'
```

## Detect Page State

### Check if page is loading
```bash
openclaw browser evaluate --fn '() => document.readyState'
# Returns: "loading" | "interactive" | "complete"
```

### Detect spinner/loading indicator
```bash
openclaw browser snapshot --efficient
# Look for: "Loading...", spinner elements, skeleton screens in output
```

### Check for error state
```bash
openclaw browser errors
openclaw browser evaluate --fn '() => document.title'
# 404 pages often have "Not Found" in title
```

### Detect login wall
```bash
openclaw browser snapshot --efficient
# Look for: "Sign in", "Log in", "Create account" buttons near top
```

## Find Elements by Content

```bash
# Snapshot gives refs — search snapshot output for the text/label you want
openclaw browser snapshot
# Example: if you see "ref=15 button 'Add to Cart'" → click ref 15
openclaw browser click 15
```

## Page Structure Summary

```bash
# Get URL and title
openclaw browser evaluate --fn '() => ({url: location.href, title: document.title})'

# Get meta description
openclaw browser evaluate --fn '() => document.querySelector("meta[name=description]")?.content'

# Count interactive elements
openclaw browser evaluate --fn '() => ({
  buttons: document.querySelectorAll("button").length,
  inputs: document.querySelectorAll("input").length,
  links: document.querySelectorAll("a[href]").length,
  forms: document.querySelectorAll("form").length
})'
```

## Edge Cases

1. **Content inside iframes**: Use `evaluate` to access iframe content: `openclaw browser evaluate --fn '() => document.querySelector("iframe").contentDocument?.body?.innerText'`
2. **Shadow DOM**: Elements inside shadow roots won't appear in normal snapshot. Use evaluate with `el.shadowRoot.querySelector(...)`.
3. **Dynamic content not yet rendered**: Wait for specific text or URL before parsing: `openclaw browser wait --text "Results loaded"` then snapshot.
