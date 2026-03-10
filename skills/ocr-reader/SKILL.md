---
name: ocr-reader
description: Extract text from images, canvas elements, and visual content on web pages using screenshots. Use when text is rendered as images (CAPTCHAs excluded), PDFs in browser, canvas-based UIs, charts, scanned documents, or when snapshot fails to capture visible text.
metadata:
  {
    "openclaw": { "emoji": "👁️", "requires": { "bins": ["openclaw", "tesseract"] } }
  }
---

# ocr-reader — Visual Text Extraction

## When to Use OCR

Use OCR when `openclaw browser snapshot` does NOT return the text you can see visually:
- Images containing text (screenshots, banners, scanned docs)
- Canvas-rendered UIs (some games, drawing apps, PDF viewers)
- Charts/graphs with text labels
- Watermarks or overlaid text on images

## Basic Workflow

```bash
# 1. Take screenshot of the page or region
openclaw browser screenshot --full-page
# Returns path like: MEDIA:/home/maxwood678/.openclaw/media/browser/screenshot-xyz.png

# 2. Run OCR on the screenshot
tesseract /home/maxwood678/.openclaw/media/browser/screenshot-xyz.png stdout
# Returns extracted text
```

## Screenshot of Specific Element

```bash
# Find the element ref containing the image/canvas
openclaw browser snapshot
# e.g. ref=22 is a canvas element

# Screenshot just that element
openclaw browser screenshot --ref 22
# Returns path to cropped image

tesseract /path/to/screenshot.png stdout
```

## Extract Text from `<img>` Element

```bash
# Get image src
openclaw browser evaluate --fn '(el) => el.src' --ref <img-ref>

# Download and OCR the image
# If src is a URL, use curl to download it first:
bash command:"curl -s '<image-url>' -o /tmp/ocr_target.png && tesseract /tmp/ocr_target.png stdout"
```

## Distinguish DOM Text vs Image Text

```bash
# First try DOM approach (preferred)
openclaw browser evaluate --fn '(el) => el.textContent.trim()' --ref <ref>
# If returns empty string or just whitespace → use OCR

# Alternatively check if element is a canvas/img
openclaw browser evaluate --fn '(el) => el.tagName' --ref <ref>
# "CANVAS" or "IMG" → use OCR
# "DIV", "P", "SPAN" etc → DOM text available
```

## PDF in Browser

```bash
# Save page as PDF first (for browser-rendered PDFs)
openclaw browser pdf
# Returns path to PDF file

# Then use pdftotext if available
bash command:"pdftotext /path/to/file.pdf -"
# Or screenshot page by page
```

## Extract Text with Bounding Boxes (tesseract TSV)

```bash
tesseract /path/to/screenshot.png stdout tsv
# Returns tab-separated: level page_num block_num ... text
# Each line includes coordinates (left top width height)
```

## Edge Cases

1. **Low contrast or small text**: Take a full-page screenshot first, then crop to the region of interest using ImageMagick: `bash command:"convert screenshot.png -crop 400x200+100+50 /tmp/cropped.png && tesseract /tmp/cropped.png stdout"`
2. **Non-English text**: Specify language: `tesseract image.png stdout -l ukr` for Ukrainian, `-l deu` for German, etc.
3. **Canvas element not captured by screenshot --ref**: Take full page screenshot and manually identify the region coordinates.
4. **CAPTCHA**: Do NOT attempt to solve CAPTCHAs automatically. Report to user and request manual intervention.
