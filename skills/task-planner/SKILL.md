---
name: task-planner
description: Decompose a high-level browser automation goal into an ordered sequence of concrete steps, each mapped to a specific skill. Use at the start of complex multi-step browser tasks (5+ actions). Outputs a structured plan with skill assignments, validates feasibility, and supports mid-task replanning when unexpected states occur.
metadata:
  {
    "openclaw": { "emoji": "🗺️", "requires": { "bins": ["openclaw"] } }
  }
---

# task-planner — Goal Decomposition & Execution Planning

## When to Plan

Use task-planner for goals that require:
- 5 or more browser actions
- Conditional logic ("if logged in → skip login")
- Multiple pages or tabs
- Data collection + processing

For simple tasks (go to URL, click button, read text), just do it directly.

## Planning Process

Before executing, create a structured plan:

### Step 1: Analyze the Goal

Break down the goal into phases:
1. **Setup**: Navigate to starting point, authenticate if needed
2. **Main task**: Core interactions to achieve the goal
3. **Extraction**: Collect any data/results needed
4. **Verification**: Confirm goal was achieved

### Step 2: Create the Plan

Write out each step:

```json
[
  {
    "step": 1,
    "skill": "browser-ui-actions",
    "action": "navigate",
    "params": { "url": "https://amazon.com" },
    "description": "Open Amazon homepage"
  },
  {
    "step": 2,
    "skill": "dom-parser",
    "action": "snapshot",
    "params": { "efficient": true },
    "description": "Read page to find search input ref"
  },
  {
    "step": 3,
    "skill": "browser-ui-actions",
    "action": "type",
    "params": { "text": "mechanical keyboard", "submit": true },
    "description": "Search for mechanical keyboard"
  },
  {
    "step": 4,
    "skill": "data-scraper",
    "action": "scrapeList",
    "params": { "selector": ".s-result-item", "limit": 5 },
    "description": "Extract top 5 search results"
  }
]
```

### Step 3: Validate Feasibility

Before starting, check:
- [ ] Starting URL is accessible (`openclaw browser open <url>` + check for 404)
- [ ] Login is not required (or credentials are available)
- [ ] No CAPTCHA expected for this site/action
- [ ] Required data format is achievable with available skills

## Skill Selection Guide

| Task Type | Skill |
|-----------|-------|
| Click, type, navigate, scroll | `browser-ui-actions` |
| Fill entire forms | `form-handler` |
| Multiple tabs/windows | `tab-manager` |
| Read DOM structure, extract text | `dom-parser` |
| Image/canvas text extraction | `ocr-reader` |
| Tables, lists, pagination | `data-scraper` |
| File upload/download | `file-transfer` |
| Error handling, retries | `error-recovery` |
| Track progress, save state | `state-tracker` |

## Replanning Mid-Task

When an unexpected state occurs:

```bash
# 1. Assess current state
openclaw browser evaluate --fn '() => ({url: location.href, title: document.title})'
openclaw browser snapshot --efficient

# 2. Identify deviation from plan
# E.g.: "Expected search results, but got login wall"

# 3. Insert recovery steps before continuing
# E.g.: Add login steps → continue from interrupted step

# 4. Update state tracker with replanning note
```

## Example: Full Plan for Amazon Search

**Goal**: "Go to amazon.com, search for 'mechanical keyboard', filter by 4+ stars, return top 5 results as JSON"

**Plan**:
1. `browser-ui-actions`: navigate to https://amazon.com + wait load
2. `dom-parser`: snapshot to find search bar ref
3. `browser-ui-actions`: type "mechanical keyboard" + submit
4. `dom-parser`: snapshot — wait for results, find "4 Stars & Up" filter ref
5. `browser-ui-actions`: click 4-star filter
6. `dom-parser`: wait --load, snapshot
7. `data-scraper`: extract top 5 product cards (title, price, rating, URL)
8. `state-tracker`: save results to task memory
9. Verify: check that 5 items collected, all have 4+ star ratings

**Failure contingencies**:
- Step 1 fails → `error-recovery`: retry 3x
- Login wall appears → `form-handler`: handle login (if credentials available)
- Filter not found → `dom-parser`: look for alternative filter UI, scroll to find it

## Edge Cases

1. **Goal is ambiguous**: Before planning, clarify: what counts as "success"? What format is needed for output? Where to save results?
2. **Plan becomes invalid mid-way**: When replanning, don't restart from step 1. Resume from the last successful step. Check state-tracker for completed steps.
3. **Circular plan (goal can't be achieved)**: After 2 replanning attempts with same failure, report to user with: current URL, screenshot, description of obstacle.
