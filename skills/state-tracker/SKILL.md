---
name: state-tracker
description: Track and persist task progress across multi-step browser workflows. Records completed actions, saves state to disk, detects stuck loops (same action repeated 3+ times), and answers "what have I done / what's left?" queries. Use for long-running browser tasks with 5+ steps.
metadata:
  {
    "openclaw": { "emoji": "📊", "requires": { "bins": ["openclaw"] } }
  }
---

# state-tracker — Task State Management

## Initialize Task State

At the start of a multi-step task, create a state file:

```bash
bash command:"mkdir -p ~/.openclaw/task-state && cat > ~/.openclaw/task-state/current-task.json << 'EOF'
{
  \"taskId\": \"task-$(date +%s)\",
  \"goal\": \"<TASK GOAL HERE>\",
  \"startedAt\": \"$(date -Iseconds)\",
  \"steps\": [],
  \"currentStep\": 0,
  \"memory\": {},
  \"status\": \"in-progress\"
}
EOF"
```

## Record a Completed Step

After each successful action, append to the steps array:

```bash
bash command:"python3 -c \"
import json, sys
from datetime import datetime
with open(os.path.expanduser('~/.openclaw/task-state/current-task.json')) as f:
    state = json.load(f)
state['steps'].append({
    'step': state['currentStep'] + 1,
    'skill': 'browser-ui-actions',
    'action': 'navigate',
    'params': {'url': 'https://example.com'},
    'result': 'success',
    'timestamp': datetime.now().isoformat()
})
state['currentStep'] += 1
state['updatedAt'] = datetime.now().isoformat()
with open(os.path.expanduser('~/.openclaw/task-state/current-task.json'), 'w') as f:
    json.dump(state, f, indent=2)
print('Step recorded')
\""
```

## Query Current State

```bash
# What have I done so far?
bash command:"cat ~/.openclaw/task-state/current-task.json | python3 -c \"
import json, sys
state = json.load(sys.stdin)
print(f'Goal: {state[\\\"goal\\\"]}')
print(f'Steps completed: {state[\\\"currentStep\\\"]}')
for s in state['steps']:
    print(f'  Step {s[\\\"step\\\"]}: {s[\\\"skill\\\"]} - {s[\\\"action\\\"]} [{s[\\\"result\\\"]}]')
\""
```

## Save Key Findings to Memory

Store extracted data or important observations:

```bash
bash command:"python3 -c \"
import json, os
path = os.path.expanduser('~/.openclaw/task-state/current-task.json')
with open(path) as f:
    state = json.load(f)
state['memory']['search_results'] = [{'title': 'Item 1', 'price': '\$29.99'}]
with open(path, 'w') as f:
    json.dump(state, f, indent=2)
\""
```

## Detect Loop (Same Action 3+ Times)

```bash
bash command:"python3 -c \"
import json, os
path = os.path.expanduser('~/.openclaw/task-state/current-task.json')
with open(path) as f:
    state = json.load(f)
recent = state['steps'][-6:] if len(state['steps']) >= 6 else state['steps']
actions = [(s['skill'], s['action']) for s in recent]
for action in set(actions):
    if actions.count(action) >= 3:
        print(f'LOOP DETECTED: {action} repeated {actions.count(action)} times')
        break
else:
    print('No loop detected')
\""
```

## Mark Task Complete

```bash
bash command:"python3 -c \"
import json, os
from datetime import datetime
path = os.path.expanduser('~/.openclaw/task-state/current-task.json')
with open(path) as f:
    state = json.load(f)
state['status'] = 'completed'
state['completedAt'] = datetime.now().isoformat()
with open(path, 'w') as f:
    json.dump(state, f, indent=2)
print('Task marked complete')
\""
```

## Edge Cases

1. **State file corrupted**: If JSON parse fails, back up and start fresh: `bash command:"mv ~/.openclaw/task-state/current-task.json ~/.openclaw/task-state/corrupt-$(date +%s).json && echo Backed up"`
2. **Multiple concurrent tasks**: Use unique filenames: `~/.openclaw/task-state/task-<id>.json` and pass the ID explicitly.
3. **Long-running task interrupted**: Load existing state and resume from `currentStep` instead of starting over.
