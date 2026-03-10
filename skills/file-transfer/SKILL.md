---
name: file-transfer
description: Upload files to websites and download files from the browser. Handles file input dialogs, drag-and-drop upload zones, monitoring download completion, and returns local paths of downloaded files. Supports PDF, CSV, XLSX, images, and any file format.
metadata:
  {
    "openclaw": { "emoji": "📁", "requires": { "bins": ["openclaw"] } }
  }
---

# file-transfer — Upload & Download

## Upload via File Input

```bash
# 1. Arm the file chooser with the file to upload
openclaw browser upload /home/maxwood678/documents/report.pdf

# 2. Click the upload button/input (triggers the file dialog)
openclaw browser snapshot
openclaw browser click <upload-button-ref>

# 3. Verify upload
openclaw browser wait --time 2000
openclaw browser snapshot --efficient
# Look for filename, progress bar complete, or success message
```

## Upload via Drag and Drop

```bash
# Use evaluate to simulate drag-and-drop with DataTransfer
openclaw browser evaluate --fn '(dropZone) => {
  const dt = new DataTransfer();
  // Note: cannot attach real files via JS for security reasons
  // Instead, try clicking a hidden file input if one exists
  const input = document.querySelector("input[type=file]");
  if (input) { input.click(); }
  else { dropZone.dispatchEvent(new DragEvent("dragover", {bubbles:true, dataTransfer: dt})); }
}' --ref <dropzone-ref>
# Then use: openclaw browser upload /path/to/file
```

## Download a File

```bash
# 1. Find the download link/button ref
openclaw browser snapshot
# e.g. ref=8 is "Download CSV" button

# 2. Trigger download
openclaw browser download 8

# 3. Wait for completion
openclaw browser waitfordownload
# Returns the local path of the downloaded file
```

## Download from Direct URL

```bash
# If you have the download URL (from network requests or href)
openclaw browser evaluate --fn '(el) => el.href' --ref <link-ref>
# Get the URL, then download via bash:
bash command:"curl -L -o /home/maxwood678/.openclaw/downloads/file.pdf 'https://example.com/file.pdf'"
```

## Monitor Network for Download URL

```bash
# Before clicking download button
openclaw browser requests

# Click download
openclaw browser click <download-ref>
openclaw browser wait --time 2000

# Check what URL was requested
openclaw browser requests
# Find the download URL in recent requests
```

## Verify Downloaded File

```bash
# Check file was saved
bash command:"ls -la ~/Downloads/ | tail -5"
# or
bash command:"ls -la /home/maxwood678/.openclaw/downloads/"
```

## Edge Cases

1. **Download dialog (Save As)**: The browser may show a dialog. Use `openclaw browser dialog --accept` before clicking download.
2. **Multiple file upload**: Call `openclaw browser upload` once with the first file, then check if the UI allows adding more files before submitting.
3. **Upload size limit**: If upload fails silently, check for error message in snapshot after waiting 3 seconds. Compress or split the file if needed.
4. **File type restriction**: Some inputs only accept specific types. Check the input's `accept` attribute: `openclaw browser evaluate --fn '(el) => el.accept' --ref <input-ref>`
5. **Upload progress**: Wait for progress bar to complete: `openclaw browser wait --text "Upload complete"` or watch for progress element to disappear from snapshot.
