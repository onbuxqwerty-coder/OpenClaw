---
name: data-scraper
description: "Collect structured data from web pages: tables, product listings, search results, article feeds. Handles pagination (Next button and infinite scroll) and dynamic JavaScript-rendered content. Returns clean JSON arrays."
metadata:
  {
    "openclaw": { "emoji": "🗃️", "requires": { "bins": ["openclaw"] } }
  }
---

# data-scraper — Structured Web Data Extraction

## Scrape HTML Tables

```bash
openclaw browser navigate https://example.com/table-page
openclaw browser wait --load

openclaw browser evaluate --fn '() => {
  const table = document.querySelector("table");
  if (!table) return null;
  const headers = Array.from(table.querySelectorAll("th")).map(th => th.textContent.trim());
  const rows = Array.from(table.querySelectorAll("tbody tr")).map(row =>
    Object.fromEntries(
      Array.from(row.querySelectorAll("td")).map((td, i) => [headers[i] || i, td.textContent.trim()])
    )
  );
  return rows;
}'
```

## Scrape Product/Card Lists

```bash
# Identify the repeating card selector from snapshot
openclaw browser snapshot --efficient

# Then extract all cards
openclaw browser evaluate --fn '() => {
  return Array.from(document.querySelectorAll(".product-card")).map(card => ({
    title: card.querySelector("h2,h3,.title")?.textContent.trim(),
    price: card.querySelector(".price,[class*=price]")?.textContent.trim(),
    url: card.querySelector("a")?.href,
    image: card.querySelector("img")?.src
  }));
}'
```

## Wait for Dynamic Content

```bash
# For JavaScript-rendered pages (React, Vue, Angular)
openclaw browser wait --load
openclaw browser wait --time 2000  # wait for JS to execute

# Wait for specific content to appear
openclaw browser wait --text "results found"

# Check content is loaded
openclaw browser evaluate --fn '() => document.querySelectorAll(".result-item").length'
# Repeat wait if count is 0
```

## Handle Pagination (Next Button)

```bash
# Collect all pages in a loop
# Page 1:
openclaw browser snapshot --efficient
# Scrape current page data...
openclaw browser evaluate --fn '...'

# Check for Next button
openclaw browser snapshot --efficient
# Look for "Next", "→", or page number links

# Click Next
openclaw browser click <next-button-ref>
openclaw browser wait --load

# Scrape page 2, etc.
# Stop when no Next button found in snapshot
```

## Infinite Scroll

```bash
# Scroll to bottom to trigger loading
openclaw browser evaluate --fn '() => window.scrollTo(0, document.body.scrollHeight)'
openclaw browser wait --time 2000

# Check if new content loaded
openclaw browser evaluate --fn '() => document.querySelectorAll(".item").length'
# Compare with previous count — if same, no more content

# Repeat until count stops growing
```

## Check for More Content via Network

```bash
# After triggering pagination, check API response
openclaw browser responsebody --url "https://api.example.com/items"
# Returns JSON response body
```

## Deduplicate Results

```bash
# After collecting items across pages, deduplicate by URL or ID
openclaw browser evaluate --fn '() => {
  const seen = new Set();
  return items.filter(item => {
    const key = item.url || item.id || JSON.stringify(item);
    if (seen.has(key)) return false;
    seen.add(key);
    return true;
  });
}'
```

## Edge Cases

1. **Lazy-loaded images**: `src` attribute may be empty; look for `data-src` or `data-lazy-src` attributes instead: use `el.dataset.src || el.src`.
2. **Anti-scraping delays**: Add `openclaw browser wait --time 1500` between page loads to avoid rate limiting.
3. **Content behind login**: Check for login wall (snapshot contains "Sign in" buttons). Use form-handler skill to log in first.
4. **Relative URLs**: Convert to absolute: use `new URL(el.getAttribute("href"), location.origin).href` in evaluate.
5. **Tables with merged cells (colspan/rowspan)**: Handle with: `openclaw browser evaluate --fn '() => Array.from(document.querySelectorAll("table tr")).map(r => r.innerText.split("\t"))'`
