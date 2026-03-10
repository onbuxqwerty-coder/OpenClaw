---
name: form-handler
description: Fill and submit web forms reliably. Handles text inputs, dropdowns (native and custom JS), checkboxes, radio buttons, file uploads, and form validation. Use for login forms, search forms, multi-step wizards, and any form submission task.
metadata:
  {
    "openclaw": { "emoji": "📝", "requires": { "bins": ["openclaw"] } }
  }
---

# form-handler — Web Form Interaction

## Core Workflow

```bash
# 1. Navigate to form
openclaw browser open https://example.com/form
openclaw browser wait --load

# 2. Snapshot to discover all form fields
openclaw browser snapshot

# 3. Fill fields by their refs
openclaw browser fill --fields '[{"ref":"3","value":"John"},{"ref":"4","value":"john@email.com"},{"ref":"5","value":"password123"}]'

# 4. Submit
openclaw browser click <submit-button-ref>
# OR press Enter in last field:
openclaw browser type <last-field-ref> "" --submit
```

## Field Types

### Text / Email / Password Inputs
```bash
openclaw browser snapshot
# Find ref for the field (e.g. ref=3 for "Email" input)
openclaw browser type 3 "user@example.com"
```

### Native `<select>` Dropdowns
```bash
# Find select ref in snapshot
openclaw browser evaluate --fn '(el) => { el.value = "option-value"; el.dispatchEvent(new Event("change", {bubbles:true})); }' --ref <select-ref>
```

### Custom JavaScript Dropdowns
```bash
# 1. Click to open dropdown
openclaw browser click <dropdown-trigger-ref>
openclaw browser wait --time 500

# 2. Re-snapshot to see options
openclaw browser snapshot

# 3. Click the desired option
openclaw browser click <option-ref>
```

### Checkboxes
```bash
# Check (if unchecked)
openclaw browser evaluate --fn '(el) => el.checked' --ref <checkbox-ref>
# If false → click to check:
openclaw browser click <checkbox-ref>
```

### Radio Buttons
```bash
openclaw browser snapshot
# Find ref of the desired radio option
openclaw browser click <radio-ref>
```

### Textarea
```bash
openclaw browser click <textarea-ref>
openclaw browser type <textarea-ref> "Multi-line text content here"
```

### File Upload
```bash
# Arm file chooser, then click upload button
openclaw browser upload /path/to/file.pdf
openclaw browser click <upload-button-ref>
```

## Multi-field Fill (Efficient)
```bash
openclaw browser fill --fields '[
  {"ref":"1","value":"First Name"},
  {"ref":"2","value":"Last Name"},
  {"ref":"3","value":"email@example.com"},
  {"ref":"4","value":"password123"}
]'
```

## Validate Submission

After submitting, check for success or error:
```bash
openclaw browser wait --time 1000
openclaw browser snapshot --efficient
# Look for: success message, redirect URL change, or error messages
openclaw browser wait --url "https://example.com/success"
# OR check for error text in snapshot
```

## Edge Cases

1. **Form validation blocks submission**: After clicking submit, re-snapshot and look for inline error messages (often `aria-invalid` or red text near fields). Fix the flagged fields.
2. **CAPTCHA on form**: Take screenshot, note presence, and report to user — cannot auto-solve.
3. **Multi-step wizard**: After each step's "Next" button, re-snapshot entirely; field refs change per step.
4. **Auto-complete suggestions**: After typing in a field, wait 500ms and snapshot — if suggestion list appears, click the desired suggestion ref.
5. **Required fields not obvious**: Submit first, then check for validation errors in snapshot to discover which fields are required.
