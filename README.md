# OpenClaw Browser Agent Skills

A collection of 10 modular skills for the [OpenClaw](https://openclaw.ai) AI agent, focused on browser automation workflows powered by `openclaw browser`.

## Skills

| Skill | Emoji | Description |
|-------|-------|-------------|
| [`browser-ui-actions`](./skills/browser-ui-actions/SKILL.md) | 🖱️ | Reliable UI interaction: click, type, scroll, navigate with stability checks |
| [`form-handler`](./skills/form-handler/SKILL.md) | 📝 | Fill and submit web forms (inputs, dropdowns, checkboxes, file upload) |
| [`tab-manager`](./skills/tab-manager/SKILL.md) | 🗂️ | Multi-tab workflows, popups, dialogs (alert/confirm/prompt) |
| [`dom-parser`](./skills/dom-parser/SKILL.md) | 🔍 | Extract structured data from page DOM and accessibility tree |
| [`ocr-reader`](./skills/ocr-reader/SKILL.md) | 👁️ | Extract text from images, canvas, PDF via tesseract |
| [`data-scraper`](./skills/data-scraper/SKILL.md) | 🗃️ | Scrape tables, card lists, paginated and infinite-scroll pages |
| [`file-transfer`](./skills/file-transfer/SKILL.md) | 📁 | Upload files to websites and download files from the browser |
| [`error-recovery`](./skills/error-recovery/SKILL.md) | 🛟 | Detect failures (404, CAPTCHA, login wall, timeout) and self-correct |
| [`state-tracker`](./skills/state-tracker/SKILL.md) | 📊 | Persist task progress to disk, detect stuck loops |
| [`task-planner`](./skills/task-planner/SKILL.md) | 🗺️ | Decompose complex goals into ordered steps with skill assignments |

## Installation

Copy the desired skill directories into your OpenClaw skills folder:

```bash
# Copy all skills
cp -r skills/* ~/.nvm/versions/node/*/lib/node_modules/openclaw/skills/

# Verify
openclaw skills list
```

## Requirements

- [OpenClaw](https://openclaw.ai) with the `browser` skill enabled
- Playwright Chromium configured in `~/.openclaw/openclaw.json`
- `tesseract` (optional, for `ocr-reader` only)

## Architecture

All skills use `openclaw browser` CLI commands — no TypeScript or Playwright code required. Each skill is a self-contained `SKILL.md` with:
- YAML frontmatter (name, description, metadata)
- Step-by-step agent instructions
- Example workflows
- Edge case handling
