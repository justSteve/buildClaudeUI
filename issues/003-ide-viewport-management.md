# Issue #003: Create IDE Viewport Management System for Trading Application Development

## Problem Statement
Constant friction from context-switching between multiple information sources: agent conversations, code editors, terminal outputs, RTD data, trading platforms. Need unified viewport management within VS Code that eliminates window juggling and creates predictable, task-appropriate layouts.

## Success Criteria
- [ ] Single VS Code window manages all development viewports
- [ ] Task-based layouts activated with single keystroke
- [ ] Persistent terminal arrangements across sessions
- [ ] Automatic code extraction from agent responses
- [ ] Embedded dashboards for real-time data

## Core Concepts

### Viewport Modes
```
EXPLORATION: Wide view, temporary tabs, disposable terminals
CONSTRUCTION: Focused editor, reference docs, persistent outputs
DIAGNOSIS: Split comparisons, log tails, error overlays
OPERATION: Dashboard prominent, minimal code, alert streams
```

### Mental Model Mapping
- User thinks: "Show butterfly scanner results"
- System provides: Dedicated terminal + dashboard + relevant code
- Not: "Open terminal 2, navigate to folder, run python script"

## Technical Components

### Task Definitions (.vscode/tasks.json)
```json
{
  "label": "🦋 Butterfly Scanner",
  "type": "shell",
  "command": "docker exec -it strades-dev python3 /workspace/src/scanners/butterfly.py",
  "presentation": {
    "reveal": "always",
    "panel": "dedicated",
    "group": "trading"
  }
}
```

### Keybinding Architecture
- `Ctrl+Alt+1`: Launch trading layout
- `Ctrl+Alt+2-9`: Focus specific terminals
- `Ctrl+Alt+A`: Reset for agent session
- `Ctrl+Alt+T`: Create terminal as editor tab

### Agent Bridge Extension
- Extracts code from pasted agent responses
- Maintains conversation context files
- Handles code block language detection
- Auto-creates appropriate file types

### Webview Dashboards
- Real-time RTD price display
- Butterfly opportunity scanner
- Position risk monitor
- Market time countdown

## Layout Presets

### Trading Mode
```
┌─────────────────────────┬──────────────────────────┐
│ Dashboard (Preview)      │ Scanner Output           │
│ SPX Butterfly Monitor    │ 14:32:15 Found: 4870/4875│
│ [Live RTD Data]         │ Cost: $275 Max: $1,225  │
└─────────────────────────┴──────────────────────────┘
```

### Development Mode
```
┌────────────┬─────────────────┬──────────────────┐
│ Explorer   │ Code/Agent      │ Terminal/Output  │
│ - scanners │ butterfly.py    │ > Container bash │
│ - rtd      │                 │ > Test results   │
└────────────┴─────────────────┴──────────────────┘
```

## Cursor-Specific Enhancements
```json
{
  "cursor.customCommands": [
    {
      "name": "Analyze Butterfly",
      "prompt": "Analyze this butterfly spread setup for SPX with current RTD data: ${selectedText}"
    }
  ]
}
```

## Implementation Phases

### Phase 1: Core Task System
- Define all tasks in tasks.json
- Create keybindings
- Document workflow patterns

### Phase 2: Agent Bridge
- Build extraction extension
- Create context management
- Add clipboard monitoring

### Phase 3: Dashboard Integration
- Implement webview provider
- Connect RTD data stream
- Add alert system

## Acceptance Tests
1. Morning setup: One keystroke arranges all windows
2. Agent paste: Code automatically extracted and opened
3. Context switch: Layouts preserve state when switching
4. Alert response: Critical info visible without searching

## Related Context
- User manages both development and trading activities
- RTD data critical during market hours
- Multiple agent conversations happening in parallel
- Windows environment with WSL2 available

## Labels
`ide`, `viewport-management`, `developer-experience`, `automation`
